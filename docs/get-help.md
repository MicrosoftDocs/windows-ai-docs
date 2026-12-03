---
title: Get help with Windows ML
description: Find the right support channel for Windows ML runtime, execution provider, CLI, and legacy API issues, and prepare useful diagnostics.
author: GrantMeStrength
ms.author: jken
ms.date: 11/13/2026
ms.topic: article
keywords: windows 10, uwp, Windows machine learning, winml, windows ml
---

<a id="get-help-with-windows-machine-learning"></a>

# Get help with Windows ML

Choose a support channel for the implementation you're using. The current [Windows ML runtime](new-windows-ml/overview.md) uses ONNX Runtime and Windows App SDK. The [legacy Windows ML APIs](windows-ml/overview.md), including `Windows.AI.MachineLearning`, have separate samples and resources.

## Get help with the current Windows ML runtime

For runtime bugs and feature suggestions, search or create an issue in the [Windows App SDK repository](https://github.com/microsoft/WindowsAppSDK/issues).

For execution provider (EP) download or installation failures, first follow [Troubleshoot execution provider download issues](new-windows-ml/execution-provider-errors.md). Choose the tab for your Windows ML package version: the acquisition mechanism differs between versions, so older Windows Update advice doesn't apply to every version. If the problem persists, follow that article's [Feedback Hub reporting steps](new-windows-ml/execution-provider-errors.md#how-to-file-feedback).

### Prepare a Windows ML runtime report

Include enough information for someone else to reproduce the issue:

- Your Windows version and build, processor architecture, and relevant GPU or NPU hardware and driver versions.
- The Windows ML NuGet package name and version your app uses. For an EP-specific issue, also include the provider name and [installed EP package version](new-windows-ml/versioning.md). The EP package version is separate from the app's NuGet package version.
- The exact error code or message, steps to reproduce it, and a minimal code example when possible.
- For model loading, provider selection, or inference issues, [capture Windows ML logs](new-windows-ml/logs.md) when needed. That procedure requires administrator privileges.

Review code and diagnostic files before sharing them. Don't include credentials, private models, or other sensitive data in a public issue.

## Get help with Windows ML CLI

For model conversion, analysis, optimization, or compilation problems, start with [Windows ML CLI troubleshooting](new-windows-ml/command-line/troubleshooting.md). Report CLI implementation bugs in the [Windows ML CLI repository](https://github.com/microsoft/winml-cli/issues), rather than the legacy Windows ML samples repository.

## Get help with legacy Windows ML

If you're using the legacy Windows ML APIs or their samples, use these resources:

- Ask or answer technical questions with the **windows-machine-learning** tag on [Stack Overflow](https://stackoverflow.com/questions/tagged/windows-machine-learning).
- Report issues with the legacy samples and tools in the [Windows-Machine-Learning repository](https://github.com/Microsoft/Windows-Machine-Learning/issues).
- Submit feedback through [Windows Developer Feedback](https://aka.ms/WIPFeedbackHub).

## Get help with other Microsoft developer tools

* For information about Windows preview builds, see the [Windows Insider Program](https://insider.windows.com/).

* To ask questions about Visual Studio, please head over to [Get help with Visual Studio](https://visualstudio.microsoft.com/vs/support/).
