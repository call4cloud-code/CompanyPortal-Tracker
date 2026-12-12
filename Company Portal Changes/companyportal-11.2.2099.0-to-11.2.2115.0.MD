# company-portal-11.2.2099.0-to-11.2.2115.0

## Scope

This report compares Microsoft Intune Company Portal `11.2.2099.0` with `11.2.2115.0`. It uses the x64 APPX for the main comparison and checks the other three architectures, 21 language packages and four scale packages separately.

The 2099 bundle and all 73 files listed in the [2044 to 2099 comparison](https://github.com/call4cloud-code/CompanyPortal-Tracker/blob/main/Company%20Portal%20Changes/companyportal-11.2.2044.0-to-11.2.2099.0.MD) match the hashes recorded there.

## Executive summary

**11.2.2115.0 is a servicing release based on 2099.** It keeps the desktop onboarding experience, Software Compliance collection and the changes to the Intune Management Extension (IME) bridge introduced in 2099. The one functional change identified in the main DLL affects how Company Portal displays a failed compliance requirement.

The x64 package still contains 271 files. Of the 57 files with a different SHA 256 hash, 51 match after accounting for build and version information. Four others are packaging files. That leaves `CompanyPortal.dll` and `resources.pri` as the two files worth a closer look.

## Package level changes

| Property | 11.2.2099.0 | 11.2.2115.0 |
| --- | ---: | ---: |
| Main DLL PE timestamp in UTC | 2026-11-26 10:39:24 | 2026-12-11 00:58:25 |
| APPXBUNDLE size | 79,659,129 | 79,658,937 |
| x64 APPX size | 20,249,331 | 20,248,997 |
| x64 extracted size | 54,975,946 | 54,975,924 |
| x64 file count | 271 | 271 |
| Added files |  | 0 |
| Removed files |  | 0 |
| Files with changed SHA 256 |  | 57 |
| Files with identical SHA 256 |  | 214 |
| `CompanyPortal.dll` | 40,308,736 | 40,308,736 |
| `IntuneManagementExtensionBridge.exe` | 67,584 | 67,584 |
| `resources.pri` | 970,904 | 970,888 |
| `Core/Core.xr.xml` | 80,195 | 80,195 |
| `Navigation/Navigation.xr.xml` | 12,030 | 12,030 |
| Windows minimum version | `10.0.17763.0` | `10.0.17763.0` |
| Windows maximum version tested | `10.0.19041.0` | `10.0.19041.0` |

Sizes are in bytes. The bundle shrank by 192 bytes. The extracted x64 package shrank by just 22 bytes. `resources.pri` accounts for 16 bytes. The integrity catalog and signature account for three bytes each.

<details>
<summary>APPXBUNDLE, x64 APPX and CompanyPortal.dll hashes</summary>

| Build | Package or file | SHA 256 |
| --- | --- | --- |
| 2099 | APPXBUNDLE | `94bc6c6035c55dcfcc6390c9d6ca0ed33e4d401f8452688354a916350aa040ee` |
| 2099 | x64 APPX | `2398246abb74ae14ea7d2fcacf3c1bd9038b70b3b179898c58ba2b1d972dd840` |
| 2099 | x64 `CompanyPortal.dll` | `6f533a5e3d86105e99dbc2daee62c86f4f5d2cee869033a0d57113768bb1fcc1` |
| 2115 | APPXBUNDLE | `dd860d7de48335d61b486e9321c08f630a49e3c26332616ac869ff3498cca467` |
| 2115 | x64 APPX | `6a5cb795694c14ead24eb44f41ac979df7ab585a8354077efb4a25c5b4046a95` |
| 2115 | x64 `CompanyPortal.dll` | `1d9dbfc6be83ef3f4cf4fb88f66c4b00b3f8ff49e6756e71f009c8c7826c1b24` |

</details>

## What changes in this release

| Area | 2099 | 2115 |
| --- | --- | --- |
| Compliance details | A missing action label can interrupt the page | The control supplies an empty string when the label is missing. [See the fix](./companyportal-11.2.2115.0-compliance-fix.MD) |
| Desktop onboarding | Launch reporting, expandable sections and Continue to Home | All retained |
| Software Compliance | Collection request and status reporting | Same request and status identifiers |
| IME bridge | Connection validation introduced in 2099 | Same executable code |
| App installation status | Status3 and installation deadlines | Same status library |
| Protocol activation | Rate limit settings and messages | Same settings and messages found |
| App state retrieval | Local device and user checks | Same checks referenced |
| EAM and Recast | Common library `7.1.1.59` | Same library in all five folders |
| Configuration Manager and EPM | Existing bridge components | Same executable code |

## 1. CompanyPortal.dll and resources.pri

The main DLL has a different hash despite being exactly 40,308,736 bytes in both packages. After accounting for changes in code addresses, 85,976 of the 85,977 x64 code ranges compared had matching instructions. The remaining range belongs to the compliance details control.

The resource comparison points to the same control. Of the 179 compiled XAML records, 157 match byte for byte. Another 21 differ but retain their embedded XAML checksum. The only changed checksum belongs to `Core.RedesignControls.DeviceComplianceRuleDetails`.

All nine `.xr.xml` files match, including `Core/Core.xr.xml`, `Navigation/Navigation.xr.xml` and `CompanyPortal.xr.xml`. No new page, control type or translated text was identified.

## 2. Desktop onboarding stays in place

The 2099 release added separate reporting for receiving a launch request and presenting the onboarding page. Both timestamps remain in 2115, along with the controls for apps and compliance and the option to finish onboarding.

| Part of the experience | Found in both packages |
| --- | --- |
| Startup task | `CueOnboardingAutoLaunch` |
| Local launch status | `CueLaunchStatus.json`, `launchReceivedUtc`, `onboardingPresentedUtc` |
| Resume unfinished setup | `TryResumePersistedSidecarOnboardingAsync` |
| Expandable sections | `ApplicationsSectionToggle`, `ComplianceSectionToggle` |
| Continue to Home | `TryCompleteOnboardingByUser`, `NavigateToHomeFromOnboarding` |

The startup task still declares `Enabled="false"` by default. The manifest alone cannot tell you whether the task is enabled on a particular device.

## 3. Software Compliance and application status

Both builds contain the same Software Compliance request URI and collection status names.

```text
EnableSoftwareComplianceSync
intuneharvester://checkstatussoftwarecompliance
SoftwareComplianceCollectionRequested
SoftwareComplianceCollectionStatus
```

The separate `EnableCustomComplianceSync` setting also remains. The 2115 package adds no identifiable collection request or result type.

The app state and protocol checks introduced in 2099 are still present. These include `CanQueryIntuneApplicationStatesAsync`, `MaxProtocolActivationsPerMinute` and `ProtocolActivationRateLimitSettings`. No new threshold or change in service configuration can be established from the files.

## 4. Bridge components and dependencies

The five helper folders account for 46 of the 57 changed x64 paths. Several folders carry their own copies of the same DLLs. Those 46 paths represent 16 distinct assemblies.

| Executable | 2099 bytes | 2115 bytes | Changed files in folder |
| --- | ---: | ---: | ---: |
| `BridgeLauncher.exe` | 12,288 | 12,288 | 8 |
| `ConfigurationManagerBridge.exe` | 37,888 | 37,888 | 11 |
| `EpmBridge.exe` | 27,136 | 27,136 | 8 |
| `IntuneManagementExtensionBridge.exe` | 67,584 | 67,584 | 9 |
| `RecoveryMediaCreationTool.exe` | 22,528 | 22,528 | 10 |

The IME bridge differs at 51 byte positions. All differences fall within build identifiers, debug information and version fields. The managed code matches across all 16 assemblies.

Both packages include the same 28,536 byte IME StatusService library, version `1.106.52.0`. The existing `InstallDeadlineTime`, `DownloadedPendingInstallDeadline` and `NegotiatedSessionVersion` names remain in the main DLL.

All five copies of `Microsoft.Management.Services.SelfServicePortal.Common.Portable.dll` match version `7.1.1.59` from 2099 byte for byte. The `EamRecast`, `EamAutoUpdate` and `IncludeAllEAMApps` names remain present.

## 5. Manifest and other architectures

In all 29 APPX manifests, only the package identity version changed. The `companyportal:` protocol, four app services, five package dependencies, capabilities and Windows version requirements remain unchanged.

| Architecture | 2099 APPX bytes | 2115 APPX bytes | Files per build | Identical | Changed |
| --- | ---: | ---: | ---: | ---: | ---: |
| x64 | 20,249,331 | 20,248,997 | 271 | 214 | 57 |
| x86 | 18,401,410 | 18,401,232 | 271 | 214 | 57 |
| ARM64 | 19,791,328 | 19,791,907 | 271 | 214 | 57 |
| ARM | 19,377,774 | 19,377,470 | 271 | 213 | 58 |

ARM has one additional changed file. In `[Content_Types].xml`, the `config` and `exe` entries switched places. Both still declare the same types. The language and scale packages differ only in their manifests, block maps and signatures.

## Bottom line

2115 carries the 2099 features forward. The package comparison found one change to the compliance display, no new deployment requirement and no new IME bridge or status contract.

## Appendix A. Complete x64 changed file inventory

Each path counts once, including repeated DLLs. The hashes cover the original file bytes before any build metadata was excluded from the code comparison.

<details>
<summary>Show all 57 changed paths with sizes and SHA 256 hashes</summary>

| File | 2099 bytes | 2115 bytes | 2099 SHA 256 | 2115 SHA 256 |
| --- | ---: | ---: | --- | --- |
| `AppxBlockMap.xml` | 106,286 | 106,286 | `28a9ac100d636ec93d3a01bb41795c47bc08aacb8c670463a5da617a79555574` | `08e22eed3cdb6adeea0027db22adb273ddd179100935d7e7b2b83043b046442a` |
| `AppxManifest.xml` | 23,070 | 23,070 | `470ec9141d7e2712f61d0d9938310cea0c39ff2960549c14684d3046c72e91bd` | `33284e82a131a30b100b6fb03f8080d5402a1de25c5f3d3b6835e486ae01f7c5` |
| `AppxMetadata/CodeIntegrity.cat` | 29,732 | 29,729 | `5fa725a28c43065815bc9f9920ea3759c30c407d6fd706e6ed85649cde475deb` | `83e7cd6fa77545a829f46e7cf828b786bf376820e2f6abf72ece15f4e0dd596c` |
| `AppxSignature.p7x` | 12,258 | 12,255 | `b55444e22b055d8d02bda88e8238a6180c410174ff05cda9eab36dfc247d997d` | `88dab8afba7052c1e106126e159c001358e6a5a54fe261251247fef9b0a9f461` |
| `BridgeLauncher/AppServices.Desktop.dll` | 35,328 | 35,328 | `578f07ee5b6c4325c663ad7fff670899dff3cc1086055d01b17ed07931b5af2a` | `26ff91d28d151347c6f087b3a259d341a7f4b12e983215a0b19a97d38fcf462d` |
| `BridgeLauncher/AppServices.Portable.dll` | 23,040 | 23,040 | `26d922b28a62754e17a0e74599b8f723b0cc40535b4dd72e0cbbcd8de64e29a2` | `b3e0de071276e6ab68c8f11eb04fc0d66bd59f8f189599dcb4d90e16410c4eb2` |
| `BridgeLauncher/BridgeLauncher.exe` | 12,288 | 12,288 | `4c194c2f31150edeaa34afbdb9bde1b6b4661dad414422d8705f1ccab5c19fc5` | `6dc82633d58941410000aed7a754b4109fa6bcaaff3a1f05e92ae020b24311c9` |
| `BridgeLauncher/ClientLog.dll` | 24,576 | 24,576 | `5730c67341847bf0aff51fcd1cba02ccd68fb99a0943bd7f074c95b829ac9bd4` | `2c7f28cd2a7dcae3dbb764c8dd264b86f0bbee5f25446ed633be24e635d44e7f` |
| `BridgeLauncher/Common.Enums.dll` | 16,384 | 16,384 | `f34eefa0f1ba469e202b641b60cde832f8c7bd0d813247496bb72065a3c1d3d1` | `f3d0e30d634a7db49844c66628489c8a21114c20c7ec92f13e360e7ffd7019b0` |
| `BridgeLauncher/FileSystem.Desktop.dll` | 24,576 | 24,576 | `addd4ed9ab8224b29f11b0d6fd5ceddab4c457019f6420bcb0896a415e6dedeb` | `f52316198cd0900c293e1e4ae461b3e23441d5e44a172592141d06bad5834150` |
| `BridgeLauncher/IntuneManagementExtensionCommon.dll` | 9,728 | 9,728 | `79da69d870441efa7178bc3f8fac91d450f05fcebfa4a7a5e12b9125525933c1` | `6690bedcf1f2e39fa3076b452011839af47d8217cb445939d87fc66e6624adc7` |
| `BridgeLauncher/WindowsReflection.dll` | 11,776 | 11,776 | `8f3f205aca85bd91e680d916f92801ae8429c499e1d2c63fcd77b5c0de6cc121` | `69cbbebf292e798351b84df87c14299ec90e5007625183044c496140ecaffb60` |
| `CompanyPortal.dll` | 40,308,736 | 40,308,736 | `6f533a5e3d86105e99dbc2daee62c86f4f5d2cee869033a0d57113768bb1fcc1` | `1d9dbfc6be83ef3f4cf4fb88f66c4b00b3f8ff49e6756e71f009c8c7826c1b24` |
| `CompanyPortal.exe` | 28,672 | 28,672 | `040a16af806a24115f1aa1fc3c6caf7faa19a94e3adfbf1792806649ff60d8e0` | `e235e13e01019d9425200328b177a5f1ecb94f03b082fbd66aed8e6a74657a25` |
| `ConfigurationManagerBridge/AppServices.Desktop.dll` | 35,328 | 35,328 | `578f07ee5b6c4325c663ad7fff670899dff3cc1086055d01b17ed07931b5af2a` | `26ff91d28d151347c6f087b3a259d341a7f4b12e983215a0b19a97d38fcf462d` |
| `ConfigurationManagerBridge/AppServices.Portable.dll` | 23,040 | 23,040 | `26d922b28a62754e17a0e74599b8f723b0cc40535b4dd72e0cbbcd8de64e29a2` | `b3e0de071276e6ab68c8f11eb04fc0d66bd59f8f189599dcb4d90e16410c4eb2` |
| `ConfigurationManagerBridge/AppServicesConfigurationManager.Desktop.dll` | 9,216 | 9,216 | `6932400b553cc058b867ed35b682650b176d3bcd7e36aef8cc0f5910edee6169` | `b95c739d85bcae42029e67791c90127fbd82b38c70455a78ed4a0688af8e8802` |
| `ConfigurationManagerBridge/ClientLog.dll` | 24,576 | 24,576 | `5730c67341847bf0aff51fcd1cba02ccd68fb99a0943bd7f074c95b829ac9bd4` | `2c7f28cd2a7dcae3dbb764c8dd264b86f0bbee5f25446ed633be24e635d44e7f` |
| `ConfigurationManagerBridge/Common.Enums.dll` | 16,384 | 16,384 | `f34eefa0f1ba469e202b641b60cde832f8c7bd0d813247496bb72065a3c1d3d1` | `f3d0e30d634a7db49844c66628489c8a21114c20c7ec92f13e360e7ffd7019b0` |
| `ConfigurationManagerBridge/ConfigurationManagerBridge.exe` | 37,888 | 37,888 | `390a999fd1b2459dcce1b506d6bef58baf4857a3faf49b321658c50baa67c634` | `d0dce0869014a75f73cea29498f65e04254a4686bf5faae6a4337739dcf2e0fe` |
| `ConfigurationManagerBridge/ConfigurationManagerCommon.dll` | 20,992 | 20,992 | `2d31899cbe41b85fb252e480df846f14c4255c0c5c149b8f2814eed82e71ab86` | `97b5634bc3563198c99323fa31a958ad60d738eafbe767a3f8d4e9e333ddf371` |
| `ConfigurationManagerBridge/FileSystem.Desktop.dll` | 24,576 | 24,576 | `addd4ed9ab8224b29f11b0d6fd5ceddab4c457019f6420bcb0896a415e6dedeb` | `f52316198cd0900c293e1e4ae461b3e23441d5e44a172592141d06bad5834150` |
| `ConfigurationManagerBridge/IntuneManagementExtensionCommon.dll` | 9,728 | 9,728 | `79da69d870441efa7178bc3f8fac91d450f05fcebfa4a7a5e12b9125525933c1` | `6690bedcf1f2e39fa3076b452011839af47d8217cb445939d87fc66e6624adc7` |
| `ConfigurationManagerBridge/Settings.dll` | 32,768 | 32,768 | `96e378eef26527ba0c519cc176d3e527f33ebdf560286505d6f43a3be3acbefe` | `f96993c281f438ca6319c813589003a7b4affa01d5cfb74cea621e1f05f23aea` |
| `ConfigurationManagerBridge/WindowsReflection.dll` | 11,776 | 11,776 | `8f3f205aca85bd91e680d916f92801ae8429c499e1d2c63fcd77b5c0de6cc121` | `69cbbebf292e798351b84df87c14299ec90e5007625183044c496140ecaffb60` |
| `DesignCore.Light.dll` | 412,672 | 412,672 | `806c556d23bc9cefa3c9c8c9adc142fab97ef468295efb1bc4358266d962b23b` | `d51a7fad0943cabb0131feea8da6af8157bf739c656f50e1c760950375acbb17` |
| `EpmBridge/AppServices.Desktop.dll` | 35,328 | 35,328 | `578f07ee5b6c4325c663ad7fff670899dff3cc1086055d01b17ed07931b5af2a` | `26ff91d28d151347c6f087b3a259d341a7f4b12e983215a0b19a97d38fcf462d` |
| `EpmBridge/AppServices.Portable.dll` | 23,040 | 23,040 | `26d922b28a62754e17a0e74599b8f723b0cc40535b4dd72e0cbbcd8de64e29a2` | `b3e0de071276e6ab68c8f11eb04fc0d66bd59f8f189599dcb4d90e16410c4eb2` |
| `EpmBridge/ClientLog.dll` | 24,576 | 24,576 | `5730c67341847bf0aff51fcd1cba02ccd68fb99a0943bd7f074c95b829ac9bd4` | `2c7f28cd2a7dcae3dbb764c8dd264b86f0bbee5f25446ed633be24e635d44e7f` |
| `EpmBridge/Common.Enums.dll` | 16,384 | 16,384 | `f34eefa0f1ba469e202b641b60cde832f8c7bd0d813247496bb72065a3c1d3d1` | `f3d0e30d634a7db49844c66628489c8a21114c20c7ec92f13e360e7ffd7019b0` |
| `EpmBridge/EpmBridge.exe` | 27,136 | 27,136 | `e7a27f5bc1911a4001bb0692b414df334db0214c1a6569eba85b550e2f8e7890` | `dab8e5cbdb548847429656af8803a90f7c9061b94698495015756e6373c5624a` |
| `EpmBridge/FileSystem.Desktop.dll` | 24,576 | 24,576 | `addd4ed9ab8224b29f11b0d6fd5ceddab4c457019f6420bcb0896a415e6dedeb` | `f52316198cd0900c293e1e4ae461b3e23441d5e44a172592141d06bad5834150` |
| `EpmBridge/IntuneManagementExtensionCommon.dll` | 9,728 | 9,728 | `79da69d870441efa7178bc3f8fac91d450f05fcebfa4a7a5e12b9125525933c1` | `6690bedcf1f2e39fa3076b452011839af47d8217cb445939d87fc66e6624adc7` |
| `EpmBridge/WindowsReflection.dll` | 11,776 | 11,776 | `8f3f205aca85bd91e680d916f92801ae8429c499e1d2c63fcd77b5c0de6cc121` | `69cbbebf292e798351b84df87c14299ec90e5007625183044c496140ecaffb60` |
| `IntuneManagementExtensionBridge/AppServices.Desktop.dll` | 35,328 | 35,328 | `578f07ee5b6c4325c663ad7fff670899dff3cc1086055d01b17ed07931b5af2a` | `26ff91d28d151347c6f087b3a259d341a7f4b12e983215a0b19a97d38fcf462d` |
| `IntuneManagementExtensionBridge/AppServices.Portable.dll` | 23,040 | 23,040 | `26d922b28a62754e17a0e74599b8f723b0cc40535b4dd72e0cbbcd8de64e29a2` | `b3e0de071276e6ab68c8f11eb04fc0d66bd59f8f189599dcb4d90e16410c4eb2` |
| `IntuneManagementExtensionBridge/ClientLog.dll` | 24,576 | 24,576 | `5730c67341847bf0aff51fcd1cba02ccd68fb99a0943bd7f074c95b829ac9bd4` | `2c7f28cd2a7dcae3dbb764c8dd264b86f0bbee5f25446ed633be24e635d44e7f` |
| `IntuneManagementExtensionBridge/Common.Enums.dll` | 16,384 | 16,384 | `f34eefa0f1ba469e202b641b60cde832f8c7bd0d813247496bb72065a3c1d3d1` | `f3d0e30d634a7db49844c66628489c8a21114c20c7ec92f13e360e7ffd7019b0` |
| `IntuneManagementExtensionBridge/FileSystem.Desktop.dll` | 24,576 | 24,576 | `addd4ed9ab8224b29f11b0d6fd5ceddab4c457019f6420bcb0896a415e6dedeb` | `f52316198cd0900c293e1e4ae461b3e23441d5e44a172592141d06bad5834150` |
| `IntuneManagementExtensionBridge/IntuneManagementExtensionBridge.exe` | 67,584 | 67,584 | `7c4e5a72be2b791b8343d38090c7167e78540a0e872699cf5d4a11f036d355f8` | `6917c99aa661ef9dca267c4184ec86a16a69455f20fb27cf70ba9d7679b07727` |
| `IntuneManagementExtensionBridge/IntuneManagementExtensionCommon.dll` | 9,728 | 9,728 | `79da69d870441efa7178bc3f8fac91d450f05fcebfa4a7a5e12b9125525933c1` | `6690bedcf1f2e39fa3076b452011839af47d8217cb445939d87fc66e6624adc7` |
| `IntuneManagementExtensionBridge/Settings.dll` | 32,768 | 32,768 | `96e378eef26527ba0c519cc176d3e527f33ebdf560286505d6f43a3be3acbefe` | `f96993c281f438ca6319c813589003a7b4affa01d5cfb74cea621e1f05f23aea` |
| `IntuneManagementExtensionBridge/WindowsReflection.dll` | 11,776 | 11,776 | `8f3f205aca85bd91e680d916f92801ae8429c499e1d2c63fcd77b5c0de6cc121` | `69cbbebf292e798351b84df87c14299ec90e5007625183044c496140ecaffb60` |
| `Microsoft.Applications.Telemetry.Windows.dll` | 2,391,552 | 2,391,552 | `ad6a9e235431282c78a7ef12aed30e059702c3cbb553e6bd2f9e4fc05a8617d6` | `3af063e14093a49cd6267595f406377cdfe07fa626f70bc62c5c3be18a2511d1` |
| `Microsoft.Applications.Telemetry.Windows.winmd` | 25,600 | 25,600 | `c5690b868128cc98ba6c891679c30bbb242effef29989c018a49fd13e60f706d` | `ee4ac587f72a8ac5513b0fdc33f260ebc2bd1b91340c6836039c522a8d060d4a` |
| `Microsoft.DesignCore.winmd` | 14,848 | 14,848 | `ef5a09535628f8875ca82cfc87b61abcdb8482fb8a308b9e1c7c154fe7c4e00c` | `55c3153e4188ecd4f24a191931cae74b1b1854d6802d4ca8731d7bb4e3f9b533` |
| `RecoveryMediaCreationTool/AppServices.Desktop.dll` | 35,328 | 35,328 | `578f07ee5b6c4325c663ad7fff670899dff3cc1086055d01b17ed07931b5af2a` | `26ff91d28d151347c6f087b3a259d341a7f4b12e983215a0b19a97d38fcf462d` |
| `RecoveryMediaCreationTool/AppServices.Portable.dll` | 23,040 | 23,040 | `26d922b28a62754e17a0e74599b8f723b0cc40535b4dd72e0cbbcd8de64e29a2` | `b3e0de071276e6ab68c8f11eb04fc0d66bd59f8f189599dcb4d90e16410c4eb2` |
| `RecoveryMediaCreationTool/ClientLog.dll` | 24,576 | 24,576 | `5730c67341847bf0aff51fcd1cba02ccd68fb99a0943bd7f074c95b829ac9bd4` | `2c7f28cd2a7dcae3dbb764c8dd264b86f0bbee5f25446ed633be24e635d44e7f` |
| `RecoveryMediaCreationTool/Common.Enums.dll` | 16,384 | 16,384 | `f34eefa0f1ba469e202b641b60cde832f8c7bd0d813247496bb72065a3c1d3d1` | `f3d0e30d634a7db49844c66628489c8a21114c20c7ec92f13e360e7ffd7019b0` |
| `RecoveryMediaCreationTool/FileSystem.Desktop.dll` | 24,576 | 24,576 | `addd4ed9ab8224b29f11b0d6fd5ceddab4c457019f6420bcb0896a415e6dedeb` | `f52316198cd0900c293e1e4ae461b3e23441d5e44a172592141d06bad5834150` |
| `RecoveryMediaCreationTool/IntuneManagementExtensionCommon.dll` | 9,728 | 9,728 | `79da69d870441efa7178bc3f8fac91d450f05fcebfa4a7a5e12b9125525933c1` | `6690bedcf1f2e39fa3076b452011839af47d8217cb445939d87fc66e6624adc7` |
| `RecoveryMediaCreationTool/RecoveryMediaCreationCore.dll` | 86,016 | 86,016 | `f6a8ce1667227c44ca31fd6d763dae1c7e0e0b671591b26d2a97b2271393b49d` | `f3342258ff373faebc2c5b7baecaf888400ebfa8d530d51710d1045f5b0fad3e` |
| `RecoveryMediaCreationTool/RecoveryMediaCreationTool.exe` | 22,528 | 22,528 | `30702f1211976791e782cd88bf4b65b218387270d2ba4e15dffdc0cc4f6e56da` | `4911bf6e1d301eba00afdaa8ba09f320f2adb107fdf1e06b9f8de620334450bf` |
| `RecoveryMediaCreationTool/Settings.dll` | 32,768 | 32,768 | `96e378eef26527ba0c519cc176d3e527f33ebdf560286505d6f43a3be3acbefe` | `f96993c281f438ca6319c813589003a7b4affa01d5cfb74cea621e1f05f23aea` |
| `RecoveryMediaCreationTool/WindowsReflection.dll` | 11,776 | 11,776 | `8f3f205aca85bd91e680d916f92801ae8429c499e1d2c63fcd77b5c0de6cc121` | `69cbbebf292e798351b84df87c14299ec90e5007625183044c496140ecaffb60` |
| `resources.pri` | 970,904 | 970,888 | `fd36f97e7584b3c610512d2a3855664c61f4c5ff7825fec30dbb5aa9d804ff5e` | `702d879a9edb69a710c2c13cc330e82713041cf4e6c21a3701a13bbe6303b4e0` |

</details>

## Evidence and limitations

The comparison used the original APPXBUNDLE files. Each x64 file was hashed before comparing build metadata. The 46 helper files and five main executable, design and telemetry files match after excluding timestamps, checksums, module and debug identifiers, and version fields.

The main DLL uses .NET Native. The instruction comparison covers the ranges listed in its x64 exception table. It can miss changes confined to a call destination, data reference or code outside those ranges. The 20,257 managed strings identified in the x64 data section match in both builds.

No installation, live tenant configuration or Store rollout was tested.
