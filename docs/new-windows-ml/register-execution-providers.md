---
title: Register Windows ML execution providers
description: Register installed Windows ML execution providers with ONNX Runtime, distinguish catalog discovery from registration, and avoid downloads.
author: GrantMeStrength
ms.author: jken
ms.date: 11/10/2026
ms.topic: how-to
---

# Register Windows ML execution providers

After Windows ML execution providers are [installed on the device](./initialize-execution-providers.md), you need to register them before they can be used with ONNX Runtime. This page covers the registration APIs and patterns.

If you already called `EnsureAndRegisterCertifiedAsync()` for this initialization, that method combines installation and registration. You can proceed to [selecting EPs for a session](./select-execution-providers.md) rather than repeating registration.

## Check registered EPs

By default, only the [included execution providers](./supported-execution-providers.md#included-execution-providers) are present in ONNX Runtime. You can see what EP devices are available in ONNX Runtime by calling ONNX Runtime's `GetEpDevices()` API.

Don't confuse this list with [`ExecutionProviderCatalog.FindAllProviders()`](./initialize-execution-providers.md#find-all-compatible-eps), which discovers compatible providers, including ones that aren't installed. A catalog entry doesn't mean ONNX Runtime can use the provider yet. Likewise, an entry returned by `GetEpDevices()` doesn't prove that a particular inference session uses it; configure the session as described in [Select execution providers](./select-execution-providers.md).

### [C#](#tab/csharp)

```csharp
// Get all ONNX Runtime EP devices
IReadOnlyList<OrtEpDevice> ortEpDevices = OrtEnv.Instance().GetEpDevices();

foreach (var ortEpDevice in ortEpDevices)
{
    Console.WriteLine($"{ortEpDevice.EpName} (DeviceType: {ortEpDevice.HardwareDevice.Type})");
}
```

### [C++/WinRT](#tab/cppwinrt)

```cppwinrt
// Get all ONNX Runtime EP devices
Ort::Env env;
auto ortEpDevices = env.GetEpDevices();

for (const auto& ortEpDevice : ortEpDevices)
{
    std::wcout << ortEpDevice.EpName() << L" (DeviceType: " << ortEpDevice.HardwareDevice().Type() << L")" << std::endl;
}
```

### [C/C++](#tab/c)

```cpp
#include <onnxruntime_cxx_api.h>
#include <format>
#include <iostream>

// Get all ONNX Runtime EP devices
Ort::Env env(ORT_LOGGING_LEVEL_ERROR, "MyApp");
auto ortEpDevices = env.GetEpDevices();

for (const auto& ortEpDevice : ortEpDevices)
{
    const char* epName = ortEpDevice.EpName();
    if (epName)
    {
        std::cout << std::format("  - {}\n", epName);
    }
}
```

### [Python](#tab/python)

```python
import onnxruntime as ort

# Get all ONNX Runtime EP devices
ort_ep_devices = ort.get_ep_devices()

for ort_ep_device in ort_ep_devices:
    print(f"{ort_ep_device.ep_name} (DeviceType: {ort_ep_device.hardware_device.type})")
```

---

Before registering any of the Windows ML execution providers, this code will output the following:

```output
CPUExecutionProvider (DeviceType: CPU)
DmlExecutionProvider (DeviceType: GPU)
```

## Register all installed EPs

To register compatible certified Windows ML execution providers that are already installed on the machine, use the [`RegisterCertifiedAsync()` API](/windows/windows-app-sdk/api/winrt/microsoft.windows.ai.machinelearning.executionprovidercatalog.registercertifiedasync). Unlike `EnsureAndRegisterCertifiedAsync()`, this method doesn't download missing providers. To allow downloads instead, use the [installation workflow](./initialize-execution-providers.md#choose-an-initialization-path).

### [C#](#tab/csharp)

```csharp
var catalog = ExecutionProviderCatalog.GetDefault();

// Register providers already present on the machine
await catalog.RegisterCertifiedAsync();
```

### [C++/WinRT](#tab/cppwinrt)

```cppwinrt
auto catalog = winrt::Microsoft::Windows::AI::MachineLearning::ExecutionProviderCatalog::GetDefault();

// Register providers already present on the machine
catalog.RegisterCertifiedAsync().get();
```

### [C/C++](#tab/c)

The C APIs do not support a single `RegisterCertifiedAsync()` call. Instead, enumerate providers, skip uncertified or `NotPresent` providers, and register the remaining providers individually using `Ort::Env::RegisterExecutionProviderLibrary()`. Check `NotPresent` before calling `WinMLEpEnsureReady` so that this register-only path doesn't download missing providers.

```cpp
#include <WinMLEpCatalog.h>
#include <onnxruntime_cxx_api.h>
#include <filesystem>
#include <string>

struct RegisterContext
{
    Ort::Env* env;
};

BOOL CALLBACK RegisterInstalledCallback(
    WinMLEpHandle ep,
    const WinMLEpInfo* info,
    void* context)
{
    auto* ctx = static_cast<RegisterContext*>(context);

    if (!info || !info->name)
        return TRUE;

    if (info->certification != WinMLEpCertification_Certified)
        return TRUE;

    if (info->readyState == WinMLEpReadyState_NotPresent)
        return TRUE;

    if (FAILED(WinMLEpEnsureReady(ep)))
        return TRUE;

    size_t pathSize = 0;
    if (FAILED(WinMLEpGetLibraryPathSize(ep, &pathSize)) || pathSize == 0)
        return TRUE;

    std::string libraryPathUtf8(pathSize, '\0');
    if (FAILED(WinMLEpGetLibraryPath(ep, pathSize, libraryPathUtf8.data(), nullptr)))
        return TRUE;

    std::filesystem::path libraryPath(libraryPathUtf8);
    ctx->env->RegisterExecutionProviderLibrary(info->name, libraryPath.wstring());

    return TRUE;
}

// Register all installed certified providers
WinMLEpCatalogHandle catalog = nullptr;
HRESULT hr = WinMLEpCatalogCreate(&catalog);
if (FAILED(hr)) return;

RegisterContext ctx = { &env };
WinMLEpCatalogEnumProviders(catalog, RegisterInstalledCallback, &ctx);
WinMLEpCatalogRelease(catalog);
```

### [Python](#tab/python)

Don't use `RegisterCertifiedAsync()` to initialize Python's ONNX Runtime environment: it doesn't register EPs with that environment. Instead, use the Python examples in [Get all installed EPs](#get-all-installed-eps) and [Register an installed provider](#register-an-installed-provider).

---

After running `RegisterCertifiedAsync()` on a compatible Qualcomm device that already has the QNN execution provider installed, ONNX Runtime's `GetEpDevices()` will now include two additional EP devices, and the earlier code will output the following...

```output
CPUExecutionProvider (DeviceType: CPU)
DmlExecutionProvider (DeviceType: GPU)
QNNExecutionProvider (DeviceType: NPU)
QNNExecutionProvider (DeviceType: GPU)
```

## Get all installed EPs

To discover which execution providers are currently installed on the user's device, you can check that the **ReadyState** of the execution provider is not `NotPresent`.

### [C#](#tab/csharp)

```csharp
// Get all installed execution providers
IEnumerable<ExecutionProvider> installedProviders = ExecutionProviderCatalog
    .GetDefault()
    .FindAllProviders()
    .Where(i => i.ReadyState != ExecutionProviderReadyState.NotPresent);
```

### [C++/WinRT](#tab/cppwinrt)

```cppwinrt
auto catalog = ExecutionProviderCatalog::GetDefault();

// Get all installed execution providers
auto allProviders = catalog.FindAllProviders();
std::vector<ExecutionProvider> installedProviders;
for (auto const& p : allProviders)
{
    if (p.ReadyState() != ExecutionProviderReadyState::NotPresent)
    {
        installedProviders.push_back(p);
    }
}
```

### [C/C++](#tab/c)

```cpp
#include <WinMLEpCatalog.h>
#include <vector>
#include <string>

struct InstalledProvider
{
    std::string name;
    WinMLEpHandle handle;
};

struct CollectContext
{
    std::vector<InstalledProvider> installedProviders;
};

BOOL CALLBACK CollectInstalledCallback(
    WinMLEpHandle ep,
    const WinMLEpInfo* info,
    void* context)
{
    auto* ctx = static_cast<CollectContext*>(context);
    if (info && info->name && info->readyState != WinMLEpReadyState_NotPresent)
    {
        ctx->installedProviders.push_back({ info->name, ep });
    }
    return TRUE;
}

// Get all installed execution providers
WinMLEpCatalogHandle catalog = nullptr;
HRESULT hr = WinMLEpCatalogCreate(&catalog);
if (FAILED(hr)) return;

CollectContext ctx;
WinMLEpCatalogEnumProviders(catalog, CollectInstalledCallback, &ctx);
// ctx.installedProviders now contains all installed providers

WinMLEpCatalogRelease(catalog);
```

### [Python](#tab/python)

```python
import winui3.microsoft.windows.ai.machinelearning as winml

catalog = winml.ExecutionProviderCatalog.get_default()

# Get all installed execution providers
installed_providers = [
    p for p in catalog.find_all_providers()
    if p.ready_state != winml.ExecutionProviderReadyState.NOT_PRESENT
]
```

---

[!INCLUDE [Explanation of EP ReadyState values](./includes/ep-ready-states.md)]

## Register an installed provider

If there is a specific execution provider your app wants to use, you can register just that provider without registering all present EPs. You first must call `EnsureReadyAsync()` to add the provider to your app's dependency graph. Then, use `TryRegister()` to register the EP with ONNX Runtime.

### [C#](#tab/csharp)

```csharp
// Add the provider to the app's dependency graph if needed
var result = await installedProvider.EnsureReadyAsync();

// If adding to the app's dependency graph succeeded
if (result.Status == ExecutionProviderReadyResultState.Success)
{
    // Register it with ONNX Runtime
    bool registered = installedProvider.TryRegister();
}
```

### [C++/WinRT](#tab/cppwinrt)

```cppwinrt
// Add the provider to the app's dependency graph if needed
auto result = installedProvider.EnsureReadyAsync().get();

// If adding to the app's dependency graph succeeded
if (result.Status() == ExecutionProviderReadyResultState::Success)
{
    // Register it with ONNX Runtime
    bool registered = installedProvider.TryRegister();
}
```

### [C/C++](#tab/c)

With the C API, you call `WinMLEpEnsureReady` to prepare the provider, then retrieve its library path and register it with `Ort::Env::RegisterExecutionProviderLibrary`.

```cpp
#include <WinMLEpCatalog.h>
#include <onnxruntime_cxx_api.h>
#include <filesystem>
#include <string>

// Assumes an Ort::Env has already been created
// Ort::Env env(ORT_LOGGING_LEVEL_ERROR, "MyApp");

// Prepare the provider (download if necessary)
HRESULT hr = WinMLEpEnsureReady(ep);
if (SUCCEEDED(hr))
{
    // Get the library path
    size_t pathSize = 0;
    WinMLEpGetLibraryPathSize(ep, &pathSize);
    std::string libraryPathUtf8(pathSize, '\0');
    WinMLEpGetLibraryPath(ep, pathSize, libraryPathUtf8.data(), nullptr);

    // Register it with ONNX Runtime
    std::filesystem::path libraryPath(libraryPathUtf8);
    env.RegisterExecutionProviderLibrary(providerName, libraryPath.wstring());
}
```

### [Python](#tab/python)

```python
# Add the provider to the app's dependency graph if needed
result = installed_provider.ensure_ready_async().get()

# If adding to the app's dependency graph succeeded
if result.status == winml.ExecutionProviderReadyResultState.SUCCESS:
    # Register it with ONNX Runtime
    ort.register_execution_provider_library(installed_provider.name, installed_provider.library_path)
```

---

## Next steps

Now that you've registered execution providers for use with ONNX Runtime, see [Select execution providers in ONNX Runtime](./select-execution-providers.md) to learn how to use those execution providers in ONNX Runtime.

## See also

* [Install Windows ML EPs](./initialize-execution-providers.md)
* [Select execution providers in ONNX Runtime](./select-execution-providers.md)
* [Windows ML EPs and release history](./supported-execution-providers.md)
* [Update Windows ML EPs](./update-execution-providers.md)
* [Check Windows ML EP versions](./versioning.md)
* [Common execution provider download issues](./execution-provider-errors.md)
