# company-portal-11.2.2044.0-to-11.2.2099.0

## Scope

This report compares Company Portal `11.2.2044.0` with `11.2.2099.0` using the original APPXBUNDLE packages and the extracted x64 APPX payloads supplied for this comparison.

The comparison covers package inventory, SHA 256 hashes, APPX manifest, compiled XAML runtime metadata, `resources.pri`, printable ASCII and UTF-16LE strings, managed bridge assembly metadata and diagnostic messages. It follows the structure of the earlier `2037 -> 2044` report.

`CompanyPortal.dll` is .NET Native. The current comparison establishes binary, metadata and string differences; it does not reconstruct all native control flow. Where the earlier 2099 compliance crash investigation established a more specific code path, that is identified separately. The original log and disassembly were not supplied again for this comparison.

Presence of a feature or configuration name does not prove that the feature is enabled on a particular device or tenant. No packages were installed, executed or modified during this comparison.

## Executive summary

`11.2.2099.0` is a feature build on top of `2044`, not just a version change.

The desktop onboarding experience receives significant UI and state handling changes. Company Portal adds local launch and presentation reporting, explicitly handles the user's decision to finish onboarding, and updates how applications and compliance are displayed during setup.

The other major additions are Software Compliance evidence collection, protocol activation rate limiting, additional validation in the IME bridge, local device eligibility checks before retrieving application states, and changes to application action and authentication diagnostics.

The existing IME StatusService library, EAM/Recast service library, CUE startup task and Configuration Manager feature markers remain present. The x64 package has exactly the same files, but 73 files have different SHA 256 hashes.

The earlier crash investigation also identified a regression in the compliance rule details binding. The new accessibility naming call could receive a null remediation label before the old null normalization was reached. That investigation is discussed separately from the new software compliance functionality.

## Package level changes

| Property | 11.2.2044.0 | 11.2.2099.0 |
| --- | ---: | ---: |
| APPXBUNDLE size | `79,041,353` | `79,659,129` |
| x64 APPX size | `20,086,256` | `20,249,331` |
| x64 extracted size | `54,619,391` | `54,975,946` |
| x64 file count | `271` | `271` |
| Added files | `0` | `0` |
| Removed files | `0` | `0` |
| Files with changed SHA 256 | | `73` |
| Files with identical SHA 256 | | `198` |
| `CompanyPortal.dll` | `40,012,288` | `40,308,736` |
| `IntuneManagementExtensionBridge.exe` | `57,344` | `67,584` |
| `resources.pri` | `970,728` | `970,904` |
| `Core/Core.xr.xml` | `79,565` | `80,195` |
| `Navigation/Navigation.xr.xml` | `12,030` | `12,030` |
| Windows minimum version | `10.0.17763.0` | `10.0.17763.0` |

The bundle grows by `617,776` bytes, while the extracted x64 payload grows by `356,555` bytes. `CompanyPortal.dll` alone grows by `296,448` bytes. The IME bridge grows by `10,240` bytes.

APPXBUNDLE SHA 256:

`11.2.2044.0`: `49aa1d4eba1e8287f9b98a93fc7ae49232aad112581c0935ef164a0699817bd9`

`11.2.2099.0`: `94bc6c6035c55dcfcc6390c9d6ca0ed33e4d401f8452688354a916350aa040ee`

`CompanyPortal.dll` SHA 256:

`11.2.2044.0`: `8a7fe1277955359f3fd5694ce90a6d1a14a1f3bd9b1e5098ed0f56bf80b7de32`

`11.2.2099.0`: `6f533a5e3d86105e99dbc2daee62c86f4f5d2cee869033a0d57113768bb1fcc1`

The 2044 bundle and DLL hashes match the earlier `2037 -> 2044` comparison, confirming the same baseline package is being used.

## What changes in this release

| Area | 2044 | 2099 |
| --- | --- | --- |
| CUE startup task | Present | Unchanged manifest declaration |
| Sidecar onboarding admission and reconciliation | Present | Existing feature markers retained |
| Local CUE launch status | Not identified | New launch and presentation reporting |
| Continue to Home | Existing onboarding flow | Explicit exit and persistence handling added |
| Onboarding applications and compliance UI | Existing layout | Expandable sections and status headers |
| Software Compliance evidence collection | Not identified | New collection and sync path |
| Custom Compliance sync | Present | Retained |
| Compliance remediation label | Earlier binding | Accessibility naming change; earlier investigation identified null handling regression |
| IME local communication | Existing bridge | Expanded connection validation |
| IME Status3 and install deadlines | Present | Status library byte identical |
| Protocol activation rate limiting | New markers not identified | New limit settings, diagnostics and error resources |
| Application state retrieval | Existing path | Additional local device and user eligibility checks |
| Application action and authentication diagnostics | Existing telemetry | Expanded scenario and lifecycle markers |
| EAM/Recast | Present | Common service library byte identical |
| ConfigMgr certificate trust | Present | Existing feature markers retained |
| Windows minimum | `17763` | `17763` |

## 1. Desktop onboarding continues from 2044

The base CUE startup task is already present in both packages:

```xml
<desktop:StartupTask TaskId="CueOnboardingAutoLaunch" Enabled="false" DisplayName="ms-resource://Microsoft.CompanyPortal/AppConstants/ApplicationName" />
```

The x64 manifest changes only the package identity version. There is no new startup task, protocol handler, capability or bridge app service declaration.

The following Sidecar admission and reconciliation names are found in both `CompanyPortal.dll` versions:

```text
SidecarOnboardingAdmitted
SidecarOnboardingAdmissionOwnerV1
TryAdmitSidecarOnboardingAsync
TryResumePersistedSidecarOnboardingAsync
RefreshDeviceAndValidatePersistedSidecarOnboardingAsync
RevalidateSidecarOnboardingAdmissionWithEcsAsync
WaitForAuthenticatedConfigAsync
ShouldKeepCurrentPageForCueLaunch
OnboardingReconcileOutcome
```

2099 therefore builds on the architecture already restored in 2044. It does not introduce the entire desktop onboarding architecture from scratch. Retained names do not prove that the underlying implementations are identical.

### New local launch and presentation reporting

The following names and file strings appear in 2099 but not in 2044:

```text
CueLaunchStatus.json
CueLaunchStatus.json.tmp
launchReceivedUtc
onboardingPresentedUtc
RecordOnboardingPresentedAsync
Unable to update the best-effort CUE launch status.
```

These additions distinguish between receiving a launch request and presenting the onboarding experience. The earlier device investigation also observed a launch receipt with no presentation timestamp.

A received request alone is therefore not evidence that the onboarding page finished rendering. The exact timing of every write and the location of the status file have not been independently rechecked here.

```mermaid
flowchart TD
    A[Existing desktop onboarding launch] --> B[Company Portal receives launch request]
    B --> C[Record launch receipt]
    B --> D[Navigate to onboarding]
    D --> E[Present onboarding experience]
    E --> F[Record presentation]
```

This is a conceptual view of the two reporting milestones, not a reconstruction of every launch branch.

## 2. Continue to Home gains explicit completion handling

2099 adds the following identifiers:

```text
IsExplicitOnboardingExit
TryCompleteOnboardingByUser
NavigateToHomeFromOnboarding
```

New diagnostics include:

```text
[Onboarding] Continue to Home explicitly ended onboarding.
[Onboarding] Continue to Home is proceeding despite a completion persistence failure; onboarding may resume after a restart.
[Onboarding] Continue to Home navigation failed; the explicit exit remains pending and the user can retry navigation.
[Onboarding] Home page load failed after Continue to Home; staying on Home because onboarding has ended and its page was removed from history.
[Onboarding] User explicitly ended onboarding with Continue to Home. Persisted terminal state=Complete; later launches will not resume onboarding.
```

There is an important distinction between onboarding state in memory and state persisted for a later launch. The diagnostics explicitly acknowledge that a persistence failure can allow onboarding to resume after a restart, even though the user ended it in the current process.

They also show that Company Portal now has specific handling for failed navigation to Home and for failed loading of the Home page after leaving onboarding.

### Conceptual exit flow

```mermaid
flowchart TD
    A[User selects Continue to Home] --> B[Explicit onboarding completion]
    B --> C{Completion persisted}
    C -->|Yes| D[Later launches do not resume onboarding]
    C -->|No| E[Onboarding may resume after restart]
    B --> F[Navigate to Home]
    F --> G{Navigation succeeds}
    G -->|Yes| H[Home]
    G -->|No| I[Allow navigation retry]
```

The paths above summarize the shipped diagnostics. They are not a claim about exact execution order or every possible failure branch.

## 3. Desktop onboarding gets a revised UI

`Core/Core.xr.xml` grows by `630` bytes. Its most substantial structural change is the expansion of the existing `ExpandableContentControl` metadata.

New properties and event in that control:

```text
HeaderTextStyle
UseWrappingHeader
HeaderAutomationId
ToggleAutomationId
IsExpanded
HeaderStatus
HeaderStatusForeground
ShowHeaderStatus
UserToggled
```

The ToggleButton metadata also gains `HorizontalContentAlignment` and a `Click` event. Navigation metadata inside `Core/Core.xr.xml` gains `CollapsePaneOnNavigate` and `PreservePaneStateOnNavigate` getter/setter methods. `Navigation/Navigation.xr.xml` itself remains byte identical.

New resource identifiers include:

```text
ApplicationsSectionToggle
ComplianceSectionToggle
HeaderStatusText
OnboardingSectionHeaderTextBlockStyle
Onboarding_StatusPage_NonCompliantInGracePeriod_Title
```

New user-facing English strings include:

```text
Finishing device setup
Device is ready for use but some configuration is still being applied. Use this view to track progress. Configuration will continue applying in the background, even if you close it.
Setup completed but requires additional action
You can use your device but it doesn't meet your organization's compliance and security policies.
Take action before {0} to avoid losing access to your organization's resources.
```

The old instruction is no longer found as an extracted string in the x64 `resources.pri`:

```text
Keep this app open and check back here for updates.
```

The old combined grace period sentence also disappears from the printable resource comparison; the new version has separate status and deadline text.

The UI is moving toward a progress view that can be used after the desktop is available, with separate expandable application and compliance sections, status in the headers, better wrapping and automation identifiers. The new copy explicitly says configuration continues even when Company Portal is closed.

`IsApplicationsExpanded` and `IsComplianceExpanded` are also new markers in the main binary.

## 4. Software Compliance evidence collection is added

This is a distinct addition to the compliance sync architecture. The following strings are absent from 2044 and present in 2099:

```text
SoftwareComplianceManager
ISoftwareComplianceManager
EnableSoftwareComplianceSync
SoftwareComplianceCollectionRequested
SoftwareComplianceCollectionStatus
HarvesterNotAvailable
InventoryCompliance
intuneharvester://checkstatussoftwarecompliance
```

New diagnostic messages:

```text
Failed to record the Software Compliance evidence collection request.
Failed to request Software Compliance evidence collection.
Failed to request Software Compliance evidence collection. {0}
```

The prior investigation followed executable code that constructs the collection request, waits for its result, records collection status and handles failures. The new package comparison independently confirms the presence of the above identifiers and diagnostics, but does not independently reconstruct that full call flow.

At a high level the feature adds a path for Company Portal to request Software Compliance evidence collection as part of its broader sync work.

```mermaid
flowchart TD
    A[Company Portal sync] --> B[Software Compliance collection path]
    B --> C[Request local evidence collection]
    C --> D[Collection result and status]
    D --> E[Continue normal sync work]
```

This diagram summarizes the previous code investigation. Feature enablement, collection timing, timeout behavior, policy schema and cloud processing were not verified in the current comparison.

The older `EnableCustomComplianceSync` marker remains present in both packages. Software Compliance is therefore an additional path, not a rename of Custom Compliance sync. No new Defender minimum version or Windows minimum version evaluator was established.

## 5. The compliance remediation label regression

The previous 2099 investigation found that opening compliance details could fail when the device did not meet a Defender antimalware minimum version requirement. Changing to a compliant requirement stopped the failure. A failing minimum Windows version requirement did not reproduce the same crash. The 2044 client handled the observed Defender case.

The captured Company Portal exception in that investigation was:

```text
ArgumentNullException
Null strings may not be marshaled in Windows Runtime arguments.
Parameter name: sourceString
```

The previous investigation associated the exception with `Update_RuleDetails_RemediationLabel` inside the generated `DeviceComplianceRuleDetails` binding. That binding name is present in both supplied binaries.

The previously inspected control flow differed in the order of the operations: 2099 added an accessibility naming call before the existing null normalization. A missing remediation label could therefore fail while being converted to a Windows Runtime string. 2044 normalized the missing value before its existing UI update.

```mermaid
flowchart TD
    A[Compliance rule has no remediation label] --> B[2044 normalizes the missing label]
    B --> C[UI update succeeds in the observed case]
    A --> D[2099 accessibility name update]
    D --> E[Null string exception in the observed case]
```

The earlier investigation also reported the same 32-entry remediation mapping in both versions, with the minimum OS rule represented and the Defender version rule absent. That mapping and the native call sequence were not independently re-extracted in this comparison. The earlier article and test results are the source for those findings.

The important distinction is that this is a display and null handling regression, not evidence that compliance evaluation or Conditional Access stopped working. It is also separate from the Software Compliance evidence collection work described above.

The earlier investigation cites Service Health advisory `IT1587173` and reports a rollback to 2044. The advisory itself was not independently retrieved or checked for its current status during this package comparison.

## 6. IME bridge connection validation expands

The largest individual bridge change is `IntuneManagementExtensionBridge.exe`, which grows from `57,344` to `67,584` bytes.

Its new managed identifiers and diagnostics show additional checks on the active local communication channel and handling of channel faults and cleanup. The change concerns the local Company Portal to IME connection, rather than a new cloud transport.

The shared `AppServices.Portable.dll` also grows from `22,528` to `23,040` bytes, and now contains `ManagementExtensionConnectionOptions`. The earlier `ExtendSideCarBridgeTimeout` marker is no longer present in the inspected Company Portal and bridge binaries. The new shared options model includes an extended timeout option.

The fact that the status library is unchanged does not mean the bridge itself is unchanged. 2099 expands the local transport implementation while retaining the existing status contract. No live security validation or connection failure tests were performed in this comparison.

## 7. IME Status3 and installation deadlines remain

The bundled status library remains byte identical:

```text
Microsoft.Management.Clients.IntuneManagementExtension.StatusServiceLibrary.dll
Size: 28,536 bytes
Version string: 1.106.52.0
SHA256: c96603fc9c8313c83f9cb8cb2ad9545830bd427a2ce156e16a153ecafc02ed6c
```

The restored status contract from 2044 therefore continues. `InstallDeadlineTime`, `DownloadedPendingInstallDeadline` and `NegotiatedSessionVersion` also remain in the main Company Portal binary.

There is no new StatusService contract generation established by this release comparison. In particular, the new onboarding and local connection changes do not require a replacement of the shipped StatusService library.

## 8. Protocol activation rate limiting

2099 introduces the following markers in `CompanyPortal.dll`:

```text
MaxProtocolActivationsPerMinute
ProtocolActivationRateLimitSettings
ShowProtocolRateLimitErrorAsync
ProtocolActivation_RateLimit_Title
ProtocolActivation_RateLimit_Message
```

New diagnostic strings refer to accepted and rejected protocol activations, reading the activation limit and using a default when it cannot be read.

New English resource strings:

```text
Too many requests
Company Portal has received too many requests. Wait a minute, then try again.
```

The manifest does not introduce a new protocol declaration. The change is in how Company Portal handles incoming activations through its existing architecture. The configured threshold, scope and enforcement details are not established by this comparison.

This is distinct from the HTTP throttling and backoff introduced in earlier Company Portal releases. The new evidence specifically refers to protocol activation.

## 9. Additional checks before retrieving Intune application states

2099 adds the `CanQueryIntuneApplicationStatesAsync` marker and the following diagnostic messages:

```text
Skipping Intune application states retrieval because the local device has no valid Intune device ID.
Skipping Intune application states retrieval because the local device is associated with another user.
Skipping Intune application states retrieval because the local device is not identified.
```

These show explicit handling of local device identity and user association before retrieving Intune application states.

They do not establish that the overall app catalog or application assignment logic has changed. They also do not show what is returned by every possible app state query.

## 10. Application action and authentication diagnostics

`Common.Enums.dll` grows from `15,872` to `16,384` bytes and gains an `IwsScenarioCategory` name and additional scenario/action members. Among the new strings in this assembly are:

```text
Account
ApplicationAction
Enrollment
Notification
TenantCustomization
CancelApprovalRequest
OpenInBrowser
Reinstall
RequestApproval
RetryInstall
RetrySync
RetryUninstall
ViewInMicrosoftStore
```

Several of these actions already existed elsewhere in Company Portal. Their addition to this enum assembly should not be read as the introduction of the corresponding end user features.

`IwsScenario` and `IwsScenarioContext` are newly identified in the main binary. The application lifecycle diagnostic changes from an install-specific message to a more general application request message:

2044:

```text
App lifecycle: Install request completed for ApplicationId: {0}. ResultStatus: {1}, ResolvedStatus: {2}, IsBulk: {3}.
```

2099:

```text
App lifecycle: Application request returned. ResultStatus: {0}, ResolvedStatus: {1}, IsBulk: {2}. {3}
```

Other new messages refer to authentication session telemetry, terminal reauthentication failures and changes to the title bar profile session.

The evidence suggests expanded classification and diagnostics around application actions and authentication sessions. The event schemas, destination, privacy configuration and exact trigger conditions were not independently reconstructed.

The bundled `Microsoft.Applications.Telemetry.Windows.dll` also changes from `2,368,000` to `2,391,552` bytes. Both copies contain version string `3.7.5.1`, but their hashes differ. A version string alone therefore does not identify an identical binary.

## 11. EAM/Recast continues unchanged at the service library level

The shared service library carrying the `EamRecast` marker remains byte identical in all five bridge/tool directories:

```text
Microsoft.Management.Services.SelfServicePortal.Common.Portable.dll
Size: 646,008 bytes
Version string: 7.1.1.59
SHA256: cef2100fbab4f39fb7bcd765a2d273e121bfb0d2c59e9ee7916825680fe47f67
```

The `EamStatic`, `EamAutoUpdate`, `EamRecast` and `IncludeAllEAMApps` markers remain present in `CompanyPortal.dll`. There is no new EAM/Recast service library in this release, although the changed main binary may still contain implementation changes not visible in the string comparison.

## 12. Configuration Manager security and certificate trust

The existing Configuration Manager HTTPS and certificate trust feature markers are retained, including the default Windows chain trust work introduced in the previous release.

`ConfigurationManagerBridge.exe` remains `37,888` bytes, but its SHA 256 changes. `ConfigurationManagerCommon.dll` also changes hash without changing size.

There is no evidence from this comparison alone that a further ConfigMgr certificate trust feature line has been introduced or that all the prior implementation is byte identical. The existence of existing markers is evidence of retention, not proof of unchanged behavior.

## 13. Bridge and dependency changes

`BridgeLauncher.exe` remains `12,288` bytes and retains the `.NET Framework 4.7.2` target framework marker in both packages. Its full file hash changes:

`11.2.2044.0`: `950309be1806fa168ffb917cd121f507d856b124661bbcc7b1cfe65cc95618d7`

`11.2.2099.0`: `4c194c2f31150edeaa34afbdb9bde1b6b4661dad414422d8705f1ccab5c19fc5`

Unlike the earlier separate BridgeLauncher report, no method-level IL identity analysis was performed for this comparison. No functional change or ASR outcome can be concluded from the hash change alone.

Three Windows Runtime interoperability assemblies also change in size and hash across the five bridge/tool directories:

| Assembly | 2044 bytes | 2099 bytes |
| --- | ---: | ---: |
| `System.Runtime.InteropServices.WindowsRuntime.dll` | 24,392 | 25,536 |
| `System.Runtime.WindowsRuntime.UI.Xaml.dll` | 67,400 | 68,560 |
| `System.Runtime.WindowsRuntime.dll` | 155,464 | 157,136 |

These are shared dependency changes, not additional files. The same changed dependency can be counted multiple times in the x64 inventory because each bridge directory carries its own copy. The comparison does not connect these dependency updates to the compliance label exception.

## 14. What stays unchanged

The package keeps the same 271 x64 files, the same startup task and app service declarations, and the same Windows minimum version of `10.0.17763.0`.

The following remain byte identical:

* `Navigation/Navigation.xr.xml`
* `CompanyPortal.xr.xml`
* The IME StatusService library
* The shared EAM/Recast service library
* The shared AzureAD Common and SelfServicePortal Plugins libraries

In total, 198 of the 271 x64 files have identical SHA 256 hashes.

## Bottom line

`11.2.2099.0` takes the onboarding architecture already present in 2044 and adds more of the desktop experience around it: local launch reporting, explicit completion handling, expandable applications and compliance sections, and revised setup status messages.

At the same time, Microsoft adds Software Compliance evidence collection, protocol activation rate limiting, more local IME connection validation and application state eligibility checks, along with expanded diagnostics.

The earlier compliance crash investigation identified a separate regression in the remediation label UI binding. None of the evidence establishes that the new Software Compliance feature caused that failure.

The main finding is that 2099 contains several independently identifiable feature lines within the existing Company Portal package, while retaining the Status3 and EAM/Recast service libraries from 2044.

## Appendix A. Bundle application package sizes

All sizes are in bytes. These are the four architecture packages; language and scale resource packages are not analyzed internally in this report.

| Architecture | 2044 | 2099 | Difference |
| --- | ---: | ---: | ---: |
| ARM | 19,218,366 | 19,377,774 | +159,408 |
| ARM64 | 19,644,891 | 19,791,328 | +146,437 |
| x64 | 20,086,256 | 20,249,331 | +163,075 |
| x86 | 18,255,748 | 18,401,410 | +145,662 |

## Appendix B. Complete x64 changed file inventory

All 73 changed files are listed below. Hashes are shown in full to allow independent verification. Repeated dependencies are counted once per package path. A changed hash does not by itself establish a functional change.

| File | 2044 bytes | 2099 bytes | 2044 SHA 256 | 2099 SHA 256 |
| --- | ---: | ---: | --- | --- |
| `AppxBlockMap.xml` | 105,783 | 106,286 | `199762e2dd66d394c112f6ae8edddd5845e7bccf0d4615109e0e92172d9bf116` | `28a9ac100d636ec93d3a01bb41795c47bc08aacb8c670463a5da617a79555574` |
| `AppxManifest.xml` | 23,070 | 23,070 | `0ce63d5276e0765217aabaa36393cde2cf2dcef83858156947434547e202a159` | `470ec9141d7e2712f61d0d9938310cea0c39ff2960549c14684d3046c72e91bd` |
| `AppxMetadata/CodeIntegrity.cat` | 29,729 | 29,732 | `b5ec3b08e1ec3074699c653def317df12e724cf52a54c4b17e336feb0a688a56` | `5fa725a28c43065815bc9f9920ea3759c30c407d6fd706e6ed85649cde475deb` |
| `AppxSignature.p7x` | 12,255 | 12,258 | `c7bb119103feead727537b484e9bbc133d377c1d61829f83603f5cf6d6cbd823` | `b55444e22b055d8d02bda88e8238a6180c410174ff05cda9eab36dfc247d997d` |
| `BridgeLauncher/AppServices.Desktop.dll` | 35,328 | 35,328 | `743c1a90db3b2118bbc58281203dbad13a245683b216c22f696b2ec8a5e989cc` | `578f07ee5b6c4325c663ad7fff670899dff3cc1086055d01b17ed07931b5af2a` |
| `BridgeLauncher/AppServices.Portable.dll` | 22,528 | 23,040 | `1ec70940011f51f3e4dfbd2a46b781d97124c9c3574966f3301811d2d6bcd728` | `26d922b28a62754e17a0e74599b8f723b0cc40535b4dd72e0cbbcd8de64e29a2` |
| `BridgeLauncher/BridgeLauncher.exe` | 12,288 | 12,288 | `950309be1806fa168ffb917cd121f507d856b124661bbcc7b1cfe65cc95618d7` | `4c194c2f31150edeaa34afbdb9bde1b6b4661dad414422d8705f1ccab5c19fc5` |
| `BridgeLauncher/ClientLog.dll` | 24,576 | 24,576 | `3d6c5abe11e1e2ff3f9e2d9e9951f4403e0b5f59d00c6d739b7559cf66c3cf21` | `5730c67341847bf0aff51fcd1cba02ccd68fb99a0943bd7f074c95b829ac9bd4` |
| `BridgeLauncher/Common.Enums.dll` | 15,872 | 16,384 | `89534a30ba8a50513c6413b0398f9a61ab79e7c59e263d56265d5e33d5ca02cb` | `f34eefa0f1ba469e202b641b60cde832f8c7bd0d813247496bb72065a3c1d3d1` |
| `BridgeLauncher/FileSystem.Desktop.dll` | 24,576 | 24,576 | `035c9b3cdcb65141fa8fae2fb85a57576ec277b1f81f6620efc10a3f3f4f1537` | `addd4ed9ab8224b29f11b0d6fd5ceddab4c457019f6420bcb0896a415e6dedeb` |
| `BridgeLauncher/IntuneManagementExtensionCommon.dll` | 9,728 | 9,728 | `a99237c1222da2910e3f94a7dceb313ba4762566231fc6f399b4403657c7129e` | `79da69d870441efa7178bc3f8fac91d450f05fcebfa4a7a5e12b9125525933c1` |
| `BridgeLauncher/System.Runtime.InteropServices.WindowsRuntime.dll` | 24,392 | 25,536 | `dda1680a9fa0fd1fffec4c9f94e6a7f4feeb1c733099cd8df96e8805a7588151` | `93ecbfdb6f547a090e405c6f6108f0fe454f0ece6f97f943f2c508db7e5ec160` |
| `BridgeLauncher/System.Runtime.WindowsRuntime.UI.Xaml.dll` | 67,400 | 68,560 | `bed62b3b1c5c8397294395d720cb442b30f57cc5fab5160652b9260379f9a70d` | `e5c1f8192027b3dbc283054bd3dbcb155ef96fd906256cc3c234cf2c20e7ad9e` |
| `BridgeLauncher/System.Runtime.WindowsRuntime.dll` | 155,464 | 157,136 | `ffc8083e692e0fd6a4f105269702b7db9bd0b963f6226aefbc83faa4c6f34ff3` | `4bcb3763ec42dcdb8b01a530b99c6e8de5700c1b50fa31ebb18a8378bf6fc8f7` |
| `BridgeLauncher/WindowsReflection.dll` | 11,776 | 11,776 | `8d6fcec108ddfb009bb72cc6bf429a221b4282df414a299d02b1044270495374` | `8f3f205aca85bd91e680d916f92801ae8429c499e1d2c63fcd77b5c0de6cc121` |
| `CompanyPortal.dll` | 40,012,288 | 40,308,736 | `8a7fe1277955359f3fd5694ce90a6d1a14a1f3bd9b1e5098ed0f56bf80b7de32` | `6f533a5e3d86105e99dbc2daee62c86f4f5d2cee869033a0d57113768bb1fcc1` |
| `CompanyPortal.exe` | 28,672 | 28,672 | `43f058aba08e756186390aec17ce6e738e527419fcd412ea63691db601efce89` | `040a16af806a24115f1aa1fc3c6caf7faa19a94e3adfbf1792806649ff60d8e0` |
| `ConfigurationManagerBridge/AppServices.Desktop.dll` | 35,328 | 35,328 | `743c1a90db3b2118bbc58281203dbad13a245683b216c22f696b2ec8a5e989cc` | `578f07ee5b6c4325c663ad7fff670899dff3cc1086055d01b17ed07931b5af2a` |
| `ConfigurationManagerBridge/AppServices.Portable.dll` | 22,528 | 23,040 | `1ec70940011f51f3e4dfbd2a46b781d97124c9c3574966f3301811d2d6bcd728` | `26d922b28a62754e17a0e74599b8f723b0cc40535b4dd72e0cbbcd8de64e29a2` |
| `ConfigurationManagerBridge/AppServicesConfigurationManager.Desktop.dll` | 9,216 | 9,216 | `bc45579ee708af6f51923325f9de1b7911f2e4e37ea83a877ac2df8091bc0c61` | `6932400b553cc058b867ed35b682650b176d3bcd7e36aef8cc0f5910edee6169` |
| `ConfigurationManagerBridge/ClientLog.dll` | 24,576 | 24,576 | `3d6c5abe11e1e2ff3f9e2d9e9951f4403e0b5f59d00c6d739b7559cf66c3cf21` | `5730c67341847bf0aff51fcd1cba02ccd68fb99a0943bd7f074c95b829ac9bd4` |
| `ConfigurationManagerBridge/Common.Enums.dll` | 15,872 | 16,384 | `89534a30ba8a50513c6413b0398f9a61ab79e7c59e263d56265d5e33d5ca02cb` | `f34eefa0f1ba469e202b641b60cde832f8c7bd0d813247496bb72065a3c1d3d1` |
| `ConfigurationManagerBridge/ConfigurationManagerBridge.exe` | 37,888 | 37,888 | `167cf46d1e2e2b672d30f54440e33371b82ecc4d56574e0edf8abeabb02e2512` | `390a999fd1b2459dcce1b506d6bef58baf4857a3faf49b321658c50baa67c634` |
| `ConfigurationManagerBridge/ConfigurationManagerCommon.dll` | 20,992 | 20,992 | `0aa7930e07e29056950c968e6d3b2fdc975b90836b9df5e5afab7734ca4ab0ae` | `2d31899cbe41b85fb252e480df846f14c4255c0c5c149b8f2814eed82e71ab86` |
| `ConfigurationManagerBridge/FileSystem.Desktop.dll` | 24,576 | 24,576 | `035c9b3cdcb65141fa8fae2fb85a57576ec277b1f81f6620efc10a3f3f4f1537` | `addd4ed9ab8224b29f11b0d6fd5ceddab4c457019f6420bcb0896a415e6dedeb` |
| `ConfigurationManagerBridge/IntuneManagementExtensionCommon.dll` | 9,728 | 9,728 | `a99237c1222da2910e3f94a7dceb313ba4762566231fc6f399b4403657c7129e` | `79da69d870441efa7178bc3f8fac91d450f05fcebfa4a7a5e12b9125525933c1` |
| `ConfigurationManagerBridge/Settings.dll` | 32,768 | 32,768 | `a5a4d02b31f0bbfceabc30068066b2aec23430b660f3a2aea745873f88b4e0b3` | `96e378eef26527ba0c519cc176d3e527f33ebdf560286505d6f43a3be3acbefe` |
| `ConfigurationManagerBridge/System.Runtime.InteropServices.WindowsRuntime.dll` | 24,392 | 25,536 | `dda1680a9fa0fd1fffec4c9f94e6a7f4feeb1c733099cd8df96e8805a7588151` | `93ecbfdb6f547a090e405c6f6108f0fe454f0ece6f97f943f2c508db7e5ec160` |
| `ConfigurationManagerBridge/System.Runtime.WindowsRuntime.UI.Xaml.dll` | 67,400 | 68,560 | `bed62b3b1c5c8397294395d720cb442b30f57cc5fab5160652b9260379f9a70d` | `e5c1f8192027b3dbc283054bd3dbcb155ef96fd906256cc3c234cf2c20e7ad9e` |
| `ConfigurationManagerBridge/System.Runtime.WindowsRuntime.dll` | 155,464 | 157,136 | `ffc8083e692e0fd6a4f105269702b7db9bd0b963f6226aefbc83faa4c6f34ff3` | `4bcb3763ec42dcdb8b01a530b99c6e8de5700c1b50fa31ebb18a8378bf6fc8f7` |
| `ConfigurationManagerBridge/WindowsReflection.dll` | 11,776 | 11,776 | `8d6fcec108ddfb009bb72cc6bf429a221b4282df414a299d02b1044270495374` | `8f3f205aca85bd91e680d916f92801ae8429c499e1d2c63fcd77b5c0de6cc121` |
| `Core/Core.xr.xml` | 79,565 | 80,195 | `a46506fddc9dcd5b5d108afe9bcb9cf8dbefb631aad1511a5fd2a96712bbe1e3` | `35af2a6e5e1438df4877c4615816649eb80697fc5a839649afbab7615643406d` |
| `DesignCore.Light.dll` | 412,672 | 412,672 | `ee0c09cd91aa4e95d0f7379678b7aad60301e969be96d87df4288116c0656f12` | `806c556d23bc9cefa3c9c8c9adc142fab97ef468295efb1bc4358266d962b23b` |
| `EpmBridge/AppServices.Desktop.dll` | 35,328 | 35,328 | `743c1a90db3b2118bbc58281203dbad13a245683b216c22f696b2ec8a5e989cc` | `578f07ee5b6c4325c663ad7fff670899dff3cc1086055d01b17ed07931b5af2a` |
| `EpmBridge/AppServices.Portable.dll` | 22,528 | 23,040 | `1ec70940011f51f3e4dfbd2a46b781d97124c9c3574966f3301811d2d6bcd728` | `26d922b28a62754e17a0e74599b8f723b0cc40535b4dd72e0cbbcd8de64e29a2` |
| `EpmBridge/ClientLog.dll` | 24,576 | 24,576 | `3d6c5abe11e1e2ff3f9e2d9e9951f4403e0b5f59d00c6d739b7559cf66c3cf21` | `5730c67341847bf0aff51fcd1cba02ccd68fb99a0943bd7f074c95b829ac9bd4` |
| `EpmBridge/Common.Enums.dll` | 15,872 | 16,384 | `89534a30ba8a50513c6413b0398f9a61ab79e7c59e263d56265d5e33d5ca02cb` | `f34eefa0f1ba469e202b641b60cde832f8c7bd0d813247496bb72065a3c1d3d1` |
| `EpmBridge/EpmBridge.exe` | 27,136 | 27,136 | `ba7c1cf78e35cad65c2e4ded930a62caaa8bb4fad0917a8436da13e58543910d` | `e7a27f5bc1911a4001bb0692b414df334db0214c1a6569eba85b550e2f8e7890` |
| `EpmBridge/FileSystem.Desktop.dll` | 24,576 | 24,576 | `035c9b3cdcb65141fa8fae2fb85a57576ec277b1f81f6620efc10a3f3f4f1537` | `addd4ed9ab8224b29f11b0d6fd5ceddab4c457019f6420bcb0896a415e6dedeb` |
| `EpmBridge/IntuneManagementExtensionCommon.dll` | 9,728 | 9,728 | `a99237c1222da2910e3f94a7dceb313ba4762566231fc6f399b4403657c7129e` | `79da69d870441efa7178bc3f8fac91d450f05fcebfa4a7a5e12b9125525933c1` |
| `EpmBridge/System.Runtime.InteropServices.WindowsRuntime.dll` | 24,392 | 25,536 | `dda1680a9fa0fd1fffec4c9f94e6a7f4feeb1c733099cd8df96e8805a7588151` | `93ecbfdb6f547a090e405c6f6108f0fe454f0ece6f97f943f2c508db7e5ec160` |
| `EpmBridge/System.Runtime.WindowsRuntime.UI.Xaml.dll` | 67,400 | 68,560 | `bed62b3b1c5c8397294395d720cb442b30f57cc5fab5160652b9260379f9a70d` | `e5c1f8192027b3dbc283054bd3dbcb155ef96fd906256cc3c234cf2c20e7ad9e` |
| `EpmBridge/System.Runtime.WindowsRuntime.dll` | 155,464 | 157,136 | `ffc8083e692e0fd6a4f105269702b7db9bd0b963f6226aefbc83faa4c6f34ff3` | `4bcb3763ec42dcdb8b01a530b99c6e8de5700c1b50fa31ebb18a8378bf6fc8f7` |
| `EpmBridge/WindowsReflection.dll` | 11,776 | 11,776 | `8d6fcec108ddfb009bb72cc6bf429a221b4282df414a299d02b1044270495374` | `8f3f205aca85bd91e680d916f92801ae8429c499e1d2c63fcd77b5c0de6cc121` |
| `IntuneManagementExtensionBridge/AppServices.Desktop.dll` | 35,328 | 35,328 | `743c1a90db3b2118bbc58281203dbad13a245683b216c22f696b2ec8a5e989cc` | `578f07ee5b6c4325c663ad7fff670899dff3cc1086055d01b17ed07931b5af2a` |
| `IntuneManagementExtensionBridge/AppServices.Portable.dll` | 22,528 | 23,040 | `1ec70940011f51f3e4dfbd2a46b781d97124c9c3574966f3301811d2d6bcd728` | `26d922b28a62754e17a0e74599b8f723b0cc40535b4dd72e0cbbcd8de64e29a2` |
| `IntuneManagementExtensionBridge/ClientLog.dll` | 24,576 | 24,576 | `3d6c5abe11e1e2ff3f9e2d9e9951f4403e0b5f59d00c6d739b7559cf66c3cf21` | `5730c67341847bf0aff51fcd1cba02ccd68fb99a0943bd7f074c95b829ac9bd4` |
| `IntuneManagementExtensionBridge/Common.Enums.dll` | 15,872 | 16,384 | `89534a30ba8a50513c6413b0398f9a61ab79e7c59e263d56265d5e33d5ca02cb` | `f34eefa0f1ba469e202b641b60cde832f8c7bd0d813247496bb72065a3c1d3d1` |
| `IntuneManagementExtensionBridge/FileSystem.Desktop.dll` | 24,576 | 24,576 | `035c9b3cdcb65141fa8fae2fb85a57576ec277b1f81f6620efc10a3f3f4f1537` | `addd4ed9ab8224b29f11b0d6fd5ceddab4c457019f6420bcb0896a415e6dedeb` |
| `IntuneManagementExtensionBridge/IntuneManagementExtensionBridge.exe` | 57,344 | 67,584 | `14f36c9fd078377917290ff75078fa428229827fa64459e0252982c27261d3d5` | `7c4e5a72be2b791b8343d38090c7167e78540a0e872699cf5d4a11f036d355f8` |
| `IntuneManagementExtensionBridge/IntuneManagementExtensionCommon.dll` | 9,728 | 9,728 | `a99237c1222da2910e3f94a7dceb313ba4762566231fc6f399b4403657c7129e` | `79da69d870441efa7178bc3f8fac91d450f05fcebfa4a7a5e12b9125525933c1` |
| `IntuneManagementExtensionBridge/Settings.dll` | 32,768 | 32,768 | `a5a4d02b31f0bbfceabc30068066b2aec23430b660f3a2aea745873f88b4e0b3` | `96e378eef26527ba0c519cc176d3e527f33ebdf560286505d6f43a3be3acbefe` |
| `IntuneManagementExtensionBridge/System.Runtime.InteropServices.WindowsRuntime.dll` | 24,392 | 25,536 | `dda1680a9fa0fd1fffec4c9f94e6a7f4feeb1c733099cd8df96e8805a7588151` | `93ecbfdb6f547a090e405c6f6108f0fe454f0ece6f97f943f2c508db7e5ec160` |
| `IntuneManagementExtensionBridge/System.Runtime.WindowsRuntime.UI.Xaml.dll` | 67,400 | 68,560 | `bed62b3b1c5c8397294395d720cb442b30f57cc5fab5160652b9260379f9a70d` | `e5c1f8192027b3dbc283054bd3dbcb155ef96fd906256cc3c234cf2c20e7ad9e` |
| `IntuneManagementExtensionBridge/System.Runtime.WindowsRuntime.dll` | 155,464 | 157,136 | `ffc8083e692e0fd6a4f105269702b7db9bd0b963f6226aefbc83faa4c6f34ff3` | `4bcb3763ec42dcdb8b01a530b99c6e8de5700c1b50fa31ebb18a8378bf6fc8f7` |
| `IntuneManagementExtensionBridge/WindowsReflection.dll` | 11,776 | 11,776 | `8d6fcec108ddfb009bb72cc6bf429a221b4282df414a299d02b1044270495374` | `8f3f205aca85bd91e680d916f92801ae8429c499e1d2c63fcd77b5c0de6cc121` |
| `Microsoft.Applications.Telemetry.Windows.dll` | 2,368,000 | 2,391,552 | `7e9400b31a25261b9acf1f4f5396c45415f905eccbce04aaaba2f571e9f913ad` | `ad6a9e235431282c78a7ef12aed30e059702c3cbb553e6bd2f9e4fc05a8617d6` |
| `Microsoft.Applications.Telemetry.Windows.winmd` | 25,600 | 25,600 | `8840d450b2bfdf469b3254c51825cf6a8d0181aa3c6421fb1da6acd9c75f78f1` | `c5690b868128cc98ba6c891679c30bbb242effef29989c018a49fd13e60f706d` |
| `Microsoft.DesignCore.winmd` | 14,848 | 14,848 | `4fff068bed48b7d8085a1a13edc24dfb11e4bb49b5c1e81746fed46519427aee` | `ef5a09535628f8875ca82cfc87b61abcdb8482fb8a308b9e1c7c154fe7c4e00c` |
| `RecoveryMediaCreationTool/AppServices.Desktop.dll` | 35,328 | 35,328 | `743c1a90db3b2118bbc58281203dbad13a245683b216c22f696b2ec8a5e989cc` | `578f07ee5b6c4325c663ad7fff670899dff3cc1086055d01b17ed07931b5af2a` |
| `RecoveryMediaCreationTool/AppServices.Portable.dll` | 22,528 | 23,040 | `1ec70940011f51f3e4dfbd2a46b781d97124c9c3574966f3301811d2d6bcd728` | `26d922b28a62754e17a0e74599b8f723b0cc40535b4dd72e0cbbcd8de64e29a2` |
| `RecoveryMediaCreationTool/ClientLog.dll` | 24,576 | 24,576 | `3d6c5abe11e1e2ff3f9e2d9e9951f4403e0b5f59d00c6d739b7559cf66c3cf21` | `5730c67341847bf0aff51fcd1cba02ccd68fb99a0943bd7f074c95b829ac9bd4` |
| `RecoveryMediaCreationTool/Common.Enums.dll` | 15,872 | 16,384 | `89534a30ba8a50513c6413b0398f9a61ab79e7c59e263d56265d5e33d5ca02cb` | `f34eefa0f1ba469e202b641b60cde832f8c7bd0d813247496bb72065a3c1d3d1` |
| `RecoveryMediaCreationTool/FileSystem.Desktop.dll` | 24,576 | 24,576 | `035c9b3cdcb65141fa8fae2fb85a57576ec277b1f81f6620efc10a3f3f4f1537` | `addd4ed9ab8224b29f11b0d6fd5ceddab4c457019f6420bcb0896a415e6dedeb` |
| `RecoveryMediaCreationTool/IntuneManagementExtensionCommon.dll` | 9,728 | 9,728 | `a99237c1222da2910e3f94a7dceb313ba4762566231fc6f399b4403657c7129e` | `79da69d870441efa7178bc3f8fac91d450f05fcebfa4a7a5e12b9125525933c1` |
| `RecoveryMediaCreationTool/RecoveryMediaCreationCore.dll` | 86,016 | 86,016 | `c2d8ec6a82183cd17a1070d8e7e8a6f745c7d3c0c3bc299a33c22d1c58389e49` | `f6a8ce1667227c44ca31fd6d763dae1c7e0e0b671591b26d2a97b2271393b49d` |
| `RecoveryMediaCreationTool/RecoveryMediaCreationTool.exe` | 22,528 | 22,528 | `5ee10a3099220d3c144b7ea77f2b95b4d4214bd41aa3a07a019907f693adf874` | `30702f1211976791e782cd88bf4b65b218387270d2ba4e15dffdc0cc4f6e56da` |
| `RecoveryMediaCreationTool/Settings.dll` | 32,768 | 32,768 | `a5a4d02b31f0bbfceabc30068066b2aec23430b660f3a2aea745873f88b4e0b3` | `96e378eef26527ba0c519cc176d3e527f33ebdf560286505d6f43a3be3acbefe` |
| `RecoveryMediaCreationTool/System.Runtime.InteropServices.WindowsRuntime.dll` | 24,392 | 25,536 | `dda1680a9fa0fd1fffec4c9f94e6a7f4feeb1c733099cd8df96e8805a7588151` | `93ecbfdb6f547a090e405c6f6108f0fe454f0ece6f97f943f2c508db7e5ec160` |
| `RecoveryMediaCreationTool/System.Runtime.WindowsRuntime.UI.Xaml.dll` | 67,400 | 68,560 | `bed62b3b1c5c8397294395d720cb442b30f57cc5fab5160652b9260379f9a70d` | `e5c1f8192027b3dbc283054bd3dbcb155ef96fd906256cc3c234cf2c20e7ad9e` |
| `RecoveryMediaCreationTool/System.Runtime.WindowsRuntime.dll` | 155,464 | 157,136 | `ffc8083e692e0fd6a4f105269702b7db9bd0b963f6226aefbc83faa4c6f34ff3` | `4bcb3763ec42dcdb8b01a530b99c6e8de5700c1b50fa31ebb18a8378bf6fc8f7` |
| `RecoveryMediaCreationTool/WindowsReflection.dll` | 11,776 | 11,776 | `8d6fcec108ddfb009bb72cc6bf429a221b4282df414a299d02b1044270495374` | `8f3f205aca85bd91e680d916f92801ae8429c499e1d2c63fcd77b5c0de6cc121` |
| `resources.pri` | 970,728 | 970,904 | `a574c1188bd14439bd06e355223f0e81bb61be23dfc0daa133f3c0d6d1f2a267` | `fd36f97e7584b3c610512d2a3855664c61f4c5ff7825fec30dbb5aa9d804ff5e` |

## Evidence and limitations

* Direct package measurements: supplied `Microsoft.CompanyPortal_11.2.2044.0_neutral(4).appxbundle` and `Microsoft.CompanyPortal_11.2.2099.0_neutral(1).appxbundle`.
* Report structure and baseline cross-check: supplied `companyportal-11.2.2037.0-to-11.2.2044.0 (1).MD`.
* Prior crash and Software Compliance flow findings: `Company_Portal_2099_Blog_Reference_Style.docx`, dated 11 December 2026, from the earlier investigation. The cited crash behavior and advisory are historical observations from that document rather than new runtime results.
* Package and file hashes are freshly computed. Printable strings and XAML metadata are static evidence. No live activation, signature trust verification, native disassembly or comprehensive managed IL comparison was performed in this pass.
* Architecture-specific behavioral conclusions are limited to the inspected x64 package.
