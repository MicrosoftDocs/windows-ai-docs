---
title: Distribute models with optional MSIX packages
description: Learn how to package an ONNX model in an optional MSIX package, sign it, install it from your app, and load the model files at run time.
author: andrewleader
ms.author: aleader
ms.topic: how-to
ms.date: 12/14/2026
---

# Distribute models with optional MSIX packages

You can distribute your own AI models separately from your app by putting them in an optional MSIX package. The optional package is content-only: it contains your model files and no app code. Your app acquires the package, installs it by using the Windows package manager, and then loads the model from the package's install location.

This approach keeps the model out of your main package, and Windows handles package validation, installation, and removal. For a comparison with other distribution approaches, see [Distribute models for Windows ML](./model-distribution.md).

## Prerequisites

- Windows 10 version 1809 (build 17763) or later. The sample targets x64 and was tested on Windows 11.
- A main app that runs with package identity, packaged as an MSIX. The sample uses a full-trust desktop app; AppContainer apps need the restricted `packageManagement` capability to use the deployment APIs shown here.
- The Windows SDK, which includes `MakeAppx.exe` and `SignTool.exe`. The sample uses Windows SDK 10.0.26100.0.
- A code-signing certificate whose subject matches the `Publisher` value in both package manifests.

The optional package must have the same publisher as the main package, and the installed main package must be present before you install the optional package.

## How the packages relate

The sample builds two packages.

```text
Main.msix
  AppxManifest.xml
  Your app executable and dependencies
  Assets\ (logos)
Optional.msix
  AppxManifest.xml
  Assets\StoreLogo.png
  Models\demo.onnx
```

The optional package declares a dependency on the main package, and it can't run code. Your app is the only component that runs, and it reads the model files that the optional package installs.

## Create the optional package manifest

In the optional package's `AppxManifest.xml`, set `uap6:AllowExecution` to `false` so the package is content-only, and add a `uap3:MainPackageDependency` element that names your main package.

```xml
<Package xmlns="http://schemas.microsoft.com/appx/manifest/foundation/windows10"
         xmlns:uap3="http://schemas.microsoft.com/appx/manifest/uap/windows10/3"
         xmlns:uap6="http://schemas.microsoft.com/appx/manifest/uap/windows10/6"
         IgnorableNamespaces="uap3 uap6">
  <Identity Name="Contoso.MyApp.Model" Publisher="CN=Contoso"
            Version="1.0.0.0" ProcessorArchitecture="neutral" />
  <Properties>
    <DisplayName>Contoso model content</DisplayName>
    <PublisherDisplayName>Contoso</PublisherDisplayName>
    <Logo>Assets\StoreLogo.png</Logo>
    <uap6:AllowExecution>false</uap6:AllowExecution>
  </Properties>
  <Resources><Resource Language="en-us" /></Resources>
  <Dependencies>
    <TargetDeviceFamily Name="Windows.Desktop" MinVersion="10.0.17763.0" MaxVersionTested="10.0.22621.0" />
    <uap3:MainPackageDependency Name="Contoso.MyApp" />
  </Dependencies>
</Package>
```

Keep these requirements in mind:

- **`Publisher`** must exactly match the publisher of your main package and your signing certificate subject.
- **`MainPackageDependency`** `Name` must match the `Identity` `Name` of your main package.
- **`Logo`** is required even though the package has no app. Include the logo file in the optional package.
- **`ProcessorArchitecture`** can be `neutral` for model-only content.

## Produce the MSIX packages

Stage each package's files in its own folder, with the manifest at the root. Put the model files in a subfolder such as `Models`, then use `MakeAppx.exe` to pack each folder.

```powershell
$sdk = "${env:ProgramFiles(x86)}\Windows Kits\10\bin\10.0.26100.0\x64"

# Pack the optional package that contains the model files.
& "$sdk\makeappx.exe" pack /d .\stage\Optional /p .\artifacts\unsigned\Optional.msix /o

# Pack the main app package.
& "$sdk\makeappx.exe" pack /d .\stage\Main /p .\artifacts\unsigned\Main.msix /o
```

The sample's `Build.ps1` script automates this: it publishes the app, stages both folders, writes the model into `Models\demo.onnx`, copies the logo into both packages, and runs `MakeAppx.exe`.

## Sign the packages

Windows installs only signed MSIX packages. Sign both packages with a certificate whose subject matches the `Publisher` in the manifests.

See [Sign your MSIX package: end-to-end guide](/windows/msix/package/sign-msix-package-guide) to learn how to sign MSIX packages, including how to sign production packages that are distributed outside of the Microsoft Store by using Azure Artifact Signing.

## Install the packages

In a shipping app, your app acquires and installs the optional package at run time. The sample downloads the signed `Optional.msix` and verifies it before deployment:

1. Require HTTPS, don't follow redirects automatically, and limit the number of redirects and the package size.
2. Download the file to a temporary location.
3. Compute the SHA-256 hash and compare it to the expected hash that you publish with the model.
4. Install the verified file by using `PackageManager.AddPackageAsync`.

```csharp
using System.Security.Cryptography;
using Windows.Management.Deployment;

// path is the downloaded Optional.msix; expectedSha256 comes from your model metadata.
using var file = new FileStream(path, FileMode.Open, FileAccess.Read, FileShare.Read);
string hash = Convert.ToHexString(await SHA256.HashDataAsync(file));
if (!string.Equals(hash, expectedSha256, StringComparison.OrdinalIgnoreCase))
{
    throw new InvalidDataException("The downloaded MSIX SHA-256 doesn't match the expected hash.");
}

// Keep the verified file open and read-locked while Windows validates and installs it.
await new PackageManager().AddPackageAsync(new Uri(path), null, DeploymentOptions.None);
```

> [!NOTE]
> Package deployment can close your running app. Design your app to check the package status again when it restarts.

## Get the model files from the package

After installation, find the optional package, confirm it's healthy, and build the model path from the package's install location. Don't hard-code the path, because the install location is managed by Windows.

```csharp
using Windows.ApplicationModel;
using Windows.Management.Deployment;

Package? optional = new PackageManager()
    .FindPackagesForUserWithPackageTypes("", PackageTypes.Optional)
    .SingleOrDefault(p => p.Id.Name == "Contoso.MyApp.Model" &&
                          p.Id.Publisher == "CN=Contoso");

if (optional is null || !optional.Status.VerifyIsOK())
{
    throw new InvalidOperationException("The optional model package isn't installed or isn't healthy.");
}

string modelPath = Path.GetFullPath(
    Path.Combine(optional.InstalledLocation.Path, "Models", "demo.onnx"));

if (!File.Exists(modelPath))
{
    throw new FileNotFoundException("The optional package doesn't contain the model file.", modelPath);
}

// Pass modelPath to Windows ML or ONNX Runtime to create your inference session.
```

Match the package by both name and publisher so that your app doesn't load a model from an unrelated package. If you version your models, also check `optional.Id.Version` before you load the file. The install location is read-only, so don't write files there.

## Remove the optional package

When the model is no longer needed, remove only the optional package. The main app stays installed.

```csharp
await new PackageManager().RemovePackageAsync(optional.Id.FullName);
```

Removing the optional package disables features that depend on the model, so update your app's status and UI accordingly. Users can also see the optional package under **Apps** > **Installed apps** > your app > **Advanced options** > **App add-ons & downloadable content** in Windows Settings.

## Test with the sample

To try the full workflow, build the [OptionalMsixMinimal sample](https://github.com/microsoft/WindowsML/tree/main/Samples/OptionalMsixMinimal). It builds the two packages, creates and trusts a development certificate, signs and installs the packages, and runs a demo ONNX model from the installed optional package. The sample's `Cleanup.ps1` script removes the packages, and `Certificate.ps1 -Action RemoveTrust` removes the certificate trust that the sample added.

## Next steps

- [Distribute models for Windows ML](./model-distribution.md)
- [Share models across apps](./model-catalog/overview.md)
- [Compile models for execution providers](./model-compilation.md)
