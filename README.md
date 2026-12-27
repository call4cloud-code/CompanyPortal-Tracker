# Intune Company Portal Change Tracker

What actually changes when Microsoft releases a new version of the Intune Company Portal?

This repository tracks changes between different versions of the Windows Company Portal app to provide insight into what Microsoft has added, changed, improved or removed.

New functionality can already be present in the Company Portal package before Microsoft makes it available through feature flighting. This makes comparing versions particularly interesting.

## What is being tracked?

Each version comparison can include:

* Application package and manifest changes
* New features and client functionality
* Feature flags and ECS flighting
* Application installation and reporting behaviour
* Desktop onboarding improvements
* Compliance and device management functionality
* Application extensions and startup tasks
* Performance improvements
* Added, modified and removed files
* Technical flows explaining how components work together

The goal is not just to identify what changed, but also to explain why it might matter.

## Version history

| Version comparison | Release notes |
| --- | --- |
| 11.2.2099.0 → 11.2.2115.0 | [View changes](Company%20Portal%20Changes/companyportal-11.2.2099.0-to-11.2.2115.0.MD) |
| 11.2.2044.0 → 11.2.2099.0 | [View changes](Company%20Portal%20Changes/companyportal-11.2.2044.0-to-11.2.2099.0.MD) |
| 11.2.2037.0 → 11.2.2044.0 | [View changes](Company%20Portal%20Changes/companyportal-11.2.2037.0-to-11.2.2044.0.MD) |
| 11.2.1952.0 → 11.2.2044.0 | [View changes](Company%20Portal%20Changes/companyportal-11.2.1952.0-to-11.2.2044.0.MD) |
| 11.2.2035.0 → 11.2.2037.0 | [View changes](Company%20Portal%20Changes/companyportal-11.2.2035.0-to-11.2.2037.0.MD) |
| 11.2.2021.0 → 11.2.2035.0 | [View changes](Company%20Portal%20Changes/companyportal-11.2.2021.0-to-11.2.2035.0.MD) |
| 11.2.1952.0 → 11.2.2021.0 | [View changes](Company%20Portal%20Changes/companyportal-11.2.1952.0-to-11.2.2021.0.MD) |
| 11.2.1926.0 → 11.2.1952.0 | [View changes](Company%20Portal%20Changes/companyportal-11.2.1926.0-to-11.2.1952.0.MD) |
| 11.2.1899.0 → 11.2.1926.0 | [View changes](Company%20Portal%20Changes/companyportal-11.2.1899.0-to-11.2.1926.0.MD) |
| 11.2.1787.0 → 11.2.1899.0 | [View changes](Company%20Portal%20Changes/companyportal-11.2.1787.0-to-11.2.1899.0.MD) |

## How versions are compared

Unlike the Intune Management Extension, Company Portal uses 
.NET Native compilation. This requires a different approach 
when comparing application versions.

The analysis focuses on package contents, application 
manifests, file hashes, resources, compiled XAML metadata 
and observable changes across versions.

The presence of new functionality in a package does not 
automatically confirm that the functionality is active.

## About this project

This is an independent community project maintained by Rudy Ooms, Microsoft MVP.

The findings are based on comparisons of Windows Company Portal application packages. Observed changes are separated from interpretation wherever possible.

These are not official Microsoft release notes.

## Related projects

* [Intune Management Extension Change Tracker](https://github.com/call4cloud-code/IME-Change-Tracker)
* [Endpoint Privilege Management Change Tracker](https://github.com/call4cloud-code/epm-change-tracker)
* [Device Inventory Change Tracker](https://github.com/call4cloud-code/deviceinventory-change-tracker)
* [Call4Cloud](https://call4cloud.nl)
* [Is Intune Down?](https://isintunedown.com)

## License

This project is licensed under the [MIT License](LICENSE).
