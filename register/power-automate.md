# Power Automate

Last updated: 2026-11-30

## Current features

### Bring your own connection in cloud-triggered desktop flow runs
- **Status:** Roadmap
- **Last change:** 2026-11-25, added to the Microsoft 365 Roadmap, planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 579907](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579907)

Shared desktop flows that use connector actions can run attended or unattended from the cloud with the caller's own connections, instead of needing embedded connection references.

### Compare desktop flow versions
- **Status:** GA
- **Last change:** 2026-05-13, feature listed
- **More info:** [Compare flow versions](https://learn.microsoft.com/en-us/power-platform/release-plan/2026wave1/power-automate/compare-versions)

Makers compare two versions of a desktop flow side by side, with color-coded added, changed and removed steps, variables and properties. Uses version snapshots stored in Dataverse.

### Delinea Secret Server credentials for desktop flows
- **Status:** Roadmap
- **Last change:** 2026-11-12, added to roadmap, planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 579974](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579974)

Power Automate will support Delinea Secret Server as an external credential provider for desktop flows. Organizations can use credentials kept in Delinea for machine sign-in and credential retrieval in attended and unattended runs.

### Desktop flow libraries
- **Status:** Roadmap
- **Last change:** 2026-11-25, added to the Microsoft 365 Roadmap: preview January 2027, general availability March 2027
- **More info:** [Microsoft 365 Roadmap item 579910](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579910)

Makers publish libraries of reusable subflows, such as error handling or logging, and use them in many desktop flows. This reduces duplicated logic and keeps automation consistent.

### Desktop flow templates
- **Status:** GA
- **Last change:** 2026-11-10, highlighted in the October/November feature update
- **More info:** [Create desktop flow templates in Power Automate](https://learn.microsoft.com/en-us/power-automate/desktop-flows/create-desktop-flow-templates)

Makers save a desktop flow as a template, for example with standard error handling and logging, publish it and share it from the Power Automate portal. Others create new desktop flows from it in Power Automate for desktop 2.72 or later. A flow created from a template is an independent copy and does not receive later template changes.

### Direct triggers for desktop flows
- **Status:** Roadmap
- **Last change:** 2026-11-14, added to the Microsoft 365 Roadmap, preview planned for January 2027 and GA for March 2027
- **More info:** [Microsoft 365 Roadmap item 579975](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579975)

Desktop flows will start directly when a supported event happens, without an intermediate cloud flow. This simplifies connecting desktop automation to business processes.

### Flowchart mode for desktop flows
- **Status:** Preview
- **Last change:** 2026-11-10, public preview announced in the October/November feature update
- **More info:** [Use flowchart mode in Power Automate for desktop (preview)](https://learn.microsoft.com/en-us/power-automate/desktop-flows/flowchart-flow-designer)

A visual canvas with nodes and connections for building and debugging desktop flows in Power Automate for desktop. During debugging the active step is highlighted and makers can jump to errors. Used by makers who prefer a visual view over the action list.

### Power Automate plugin for GitHub Copilot CLI and Claude Code
- **Status:** GA
- **Last change:** 2026-11-16, announced in the October/November 2026 Power Platform feature update
- **More info:** [Get started with the Power Automate plugin for GitHub Copilot CLI and Claude Code](https://learn.microsoft.com/en-us/power-automate/power-automate-plugin-external-tools)

Makers create, edit, run, debug and manage cloud flows from a terminal coding agent by describing the task in natural language. The plugin also lists and runs desktop flows and checks environment routing. It is installed from the Power Platform Skills marketplace and acts with the signed-in user's permissions, licenses and data policies.

### Scheduled triggers for desktop flows
- **Status:** Preview
- **Last change:** 2026-11-10, public preview rolling out by region
- **More info:** [Schedule desktop flows with Scheduled triggers (preview)](https://learn.microsoft.com/en-us/power-automate/schedule-desktop-flows)

Makers run a desktop flow on a recurring schedule from the Automation center, without building a separate cloud flow to start it. Rollout is gradual by region.

### Self-healing for desktop flows
- **Status:** Preview
- **Last change:** 2026-11-25, general availability added to the Microsoft 365 Roadmap, planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 579906](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579906)

When a UI or web selector in a desktop flow no longer finds its element, Power Automate for desktop uses AI to find the element and create an alternative selector. In preview, makers opt in per action to recover automatically. At general availability a flow-level option will only log the working alternative selector without applying it at runtime.

## Retired / replaced

| Feature | Date | Successor | More info |
|---|---|---|---|
| Copilot in the designer for cloud and agent flows | 2026-11-30 | Power Automate plugin in an approved AI assistant such as GitHub Copilot | [Important changes (deprecations) coming in Power Platform](https://learn.microsoft.com/en-us/power-platform/important-changes-coming) |
| Describe it to design it | 2026-11-30 | Power Automate plugin in an approved AI assistant such as GitHub Copilot | [Important changes (deprecations) coming in Power Platform](https://learn.microsoft.com/en-us/power-platform/important-changes-coming) |
