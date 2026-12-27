# Intune Company Portal Release Note Tracker

The Intune Company Portal Release Note Tracker is a community driven project that tracks visible changes between Microsoft Intune Company Portal releases for Windows.

The goal is simple: make Company Portal changes easier to understand.

Microsoft updates the Company Portal app regularly, but not every change is easy to spot from the outside. Sometimes a new version only contains small packaging or signing changes. Other versions introduce new application components, startup tasks, feature flags or changes to existing functionality.

This repository collects those findings in one place.

## Why this matters

Company Portal is an important part of the end user experience on Intune managed Windows devices.

It allows users to install available applications, check device compliance, synchronize their devices and interact with several Intune management workflows.

With the introduction of new onboarding experiences and improvements to application delivery, Company Portal continues to play an important role in the Windows management experience.

Tracking those changes helps with:

* Understanding what changed between Company Portal releases
* Identifying new functionality and application components
* Understanding changes to application installation behaviour
* Investigating changes to the user experience
* Identifying potential performance and reliability improvements
* Understanding changes to desktop onboarding
* Building better troubleshooting context before issues appear

Knowing that nothing major changed can be just as helpful as finding a new code path.

## What you will find here

Each release note focuses on what changed, why it may matter and which components were affected.

The release notes may include:

* A summary of the version comparison
* Application package and manifest changes
* Added, modified and removed payload files
* Changes to application capabilities and extensions
* Changes to startup tasks
* Feature flags and ECS flighting
* Changes to application installation and reporting
* Desktop onboarding improvements
* Compliance and device management functionality
* Changes to application resources and user interface components
* Function and flow explanations when evidence supports them
* Mermaid diagrams explaining changed flows
* Potential impact on existing Intune environments
* Components and functionality that did not change
* Uncertainty and recommended validation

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

## Comparing Company Portal versions

Company Portal is different from the Intune Management Extension.

The Windows Company Portal application uses .NET Native compilation. This requires a different approach when investigating changes between application versions.

The analysis focuses on:

* Application package contents
* Application manifest differences
* File hashes and binary changes
* Compiled XAML type information
* Application resources
* Observable string and identifier changes
* Feature flags and application configuration

The x64 application package is the primary source for version comparisons.

A larger binary or a different file hash does not automatically mean that Microsoft introduced new functionality. Recompilation and signing changes can also produce significant differences between packages.

## Feature flighting

Not every change in Company Portal requires a new application version.

Microsoft can introduce functionality in one version of Company Portal and enable it later through ECS feature flighting.

This means that two devices running the same Company Portal version may provide a different experience depending on their feature configuration.

Finding new functionality in a Company Portal package does not necessarily mean that Microsoft has made that functionality available to users.

## How to read the release notes

Each release note should be read as a technical investigation.

The findings are based on observable package differences and technical analysis. Where possible, observed changes are connected to existing Company Portal functionality to explain how they might affect managed devices.

An important distinction is made between:

* Observed changes
* Interpretation of those changes
* Confirmed behaviour through runtime testing

A new resource, application extension or feature flag does not automatically mean that the corresponding functionality is active.

Additional testing may be needed before drawing conclusions.

## Who is this repository for?

This repository is intended for anyone who wants to better understand what happens inside the Windows Company Portal application.

This includes:

* Intune administrators
* Endpoint and workplace engineers
* Support engineers
* Consultants
* MVPs and community researchers
* Anyone troubleshooting Company Portal related behaviour

## Community purpose

The purpose of this repository is to make Company Portal changes more visible, easier to understand and easier to discuss.

If a release introduces something interesting, the community can use these findings as a starting point for further investigation, validation and testing.

This is an independent community project maintained by Rudy Ooms, Microsoft MVP.

## Related projects

Company Portal is not the only component Microsoft updates regularly.

The following repositories track changes in other Intune agents and applications:

* [Intune Management Extension Change Tracker](https://github.com/call4cloud-code/IME-Change-Tracker)
* [Endpoint Privilege Management Change Tracker](https://github.com/call4cloud-code/epm-change-tracker)
* [Device Inventory Change Tracker](https://github.com/call4cloud-code/deviceinventory-change-tracker)

More technical investigations can be found on [Call4Cloud](https://call4cloud.nl).

## Important note

This repository is not official Microsoft documentation and is not intended to replace it.

The investigations are based on observable package differences. They do not expose secrets, customer data, tenant data or private Microsoft source code.

Not every internal change has a confirmed customer impact, and the presence of new functionality does not necessarily mean that Microsoft has enabled it in your tenant.

Use these notes as investigation material, not as final proof of product behaviour.

## License

This project is licensed under the [MIT License](LICENSE).
