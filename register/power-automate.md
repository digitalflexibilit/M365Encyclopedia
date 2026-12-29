# Power Automate

Last updated: 2026-12-29

## Current features

### AI assisted authoring for desktop flows
- **Status:** Roadmap
- **Last change:** 2026-12-01, added to the Microsoft 365 Roadmap: preview January 2027, general availability April 2027
- **More info:** [Microsoft 365 Roadmap item 581787](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581787)

An assistant in the desktop flow designer points out errors, design problems and rule violations in plain language and guides makers to fix them. Makers can also ask questions about a flow, get summaries and add or change steps by describing them. Every change is reviewed before it is applied.

### AI assisted testing for desktop flows
- **Status:** Roadmap
- **Last change:** 2026-12-01, added to the Microsoft 365 Roadmap: preview January 2027, general availability May 2027
- **More info:** [Microsoft 365 Roadmap item 581788](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581788)

Power Automate for desktop creates test cases for desktop flows automatically and updates them when the flow changes. Makers review the proposed tests before they are applied. Initially for environments in the United States region.

### Auto-recovery of desktop flows
- **Status:** Roadmap
- **Last change:** 2026-12-24, added to the Microsoft 365 Roadmap (item 580473), general availability planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 580473](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=580473)

Power Automate will automatically recover desktop flows after an unexpected failure, so makers lose fewer unsaved changes. Makers can continue their work without redoing the changes they made before the failure.

### Bring your own connection in cloud-triggered desktop flow runs
- **Status:** Roadmap
- **Last change:** 2026-11-25, added to the Microsoft 365 Roadmap, planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 579907](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579907)

Shared desktop flows that use connector actions can run attended or unattended from the cloud with the caller's own connections, instead of needing embedded connection references.

### Built-in credential vault for desktop flows
- **Status:** Roadmap
- **Last change:** 2026-12-16, added to the Microsoft 365 Roadmap, general availability planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 579908](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579908)

A first-party credential store in Power Automate where makers can save and use credentials for desktop flows without setting up an external vault. Existing integrations such as Azure Key Vault and CyberArk keep working.

### Compare desktop flow versions
- **Status:** GA
- **Last change:** 2026-05-13, feature listed
- **More info:** [Compare flow versions](https://learn.microsoft.com/en-us/power-platform/release-plan/2026wave1/power-automate/compare-versions)

Makers compare two versions of a desktop flow side by side, with color-coded added, changed and removed steps, variables and properties. Uses version snapshots stored in Dataverse.

### Computer vision for UI elements in desktop flows
- **Status:** Roadmap
- **Last change:** 2026-12-01, added to the Microsoft 365 Roadmap: preview January 2027, general availability March 2027
- **More info:** [Microsoft 365 Roadmap item 581789](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581789)

Desktop flows can find buttons, fields and other screen elements by how they look, not only by the app's internal structure. Makers can automate screens that were hard to reach, such as remote desktop, virtual desktop, Citrix sessions and custom-drawn interfaces, in the usual desktop flow designer.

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

### External logging links for desktop flow runs
- **Status:** Roadmap
- **Last change:** 2026-12-29, added to the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 582583](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582583)

Organizations that keep desktop flow execution logs in their own logging system can open those logs directly from the run history in Power Automate. Admins set the external logging URL once per environment in the Power Platform admin center. Planned for worldwide and US government clouds.

### Flowchart mode for desktop flows
- **Status:** Preview
- **Last change:** 2026-11-10, public preview announced in the October/November feature update
- **More info:** [Use flowchart mode in Power Automate for desktop (preview)](https://learn.microsoft.com/en-us/power-automate/desktop-flows/flowchart-flow-designer)

A visual canvas with nodes and connections for building and debugging desktop flows in Power Automate for desktop. During debugging the active step is highlighted and makers can jump to errors. Used by makers who prefer a visual view over the action list.

### Invoke computer use in desktop flows
- **Status:** Roadmap
- **Last change:** 2026-12-11, added to the Microsoft 365 Roadmap, preview January 2027, general availability April 2027
- **More info:** [Microsoft 365 Roadmap item 582056](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582056)

A new Power Automate for desktop action lets makers describe a UI task in natural language and have a computer use model perform the clicks and typing. Makers bring their own model through Microsoft Foundry or an OpenAI-compatible endpoint, in the cloud, on premises or on the device, and choose a pure vision mode or a mode that uses the Power Automate UI automation framework. It helps with dynamic interfaces where selector-based automation breaks.

### Invoke LLM in desktop flows
- **Status:** Roadmap
- **Last change:** 2026-12-02, expanded action added to the Microsoft 365 Roadmap: preview January 2027, general availability March 2027
- **More info:** [Microsoft 365 Roadmap item 582057](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582057)

The Invoke LLM action in Power Automate for desktop lets makers send prompts and files to their own model through Microsoft Foundry or an OpenAI-compatible endpoint, hosted in the cloud, on-premises or locally, and use the answer in later steps. With Foundry, the model can also call MCP servers available in Power Platform, such as Work IQ. Prompts and files go to the configured endpoint, so organizations must check it meets their data handling rules.

### Power Automate for desktop MCP server
- **Status:** Roadmap
- **Last change:** 2026-12-29, added to the Microsoft 365 Roadmap: preview February 2027, general availability March 2027
- **More info:** [Microsoft 365 Roadmap item 582581](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582581)

Makers will build, troubleshoot and maintain desktop flows with an AI coding assistant such as GitHub Copilot CLI, Claude Code, Codex, Cursor or OpenCode, connected through the Model Context Protocol. The assistant can also be used in a terminal inside the flow designer. It creates regular desktop flow actions, so the AI model is not needed to repeat the same steps when the flow runs.

### Power Automate plugin for GitHub Copilot CLI and Claude Code
- **Status:** GA
- **Last change:** 2026-11-16, announced in the October/November 2026 Power Platform feature update
- **More info:** [Get started with the Power Automate plugin for GitHub Copilot CLI and Claude Code](https://learn.microsoft.com/en-us/power-automate/power-automate-plugin-external-tools)

Makers create, edit, run, debug and manage cloud flows from a terminal coding agent by describing the task in natural language. The plugin also lists and runs desktop flows and checks environment routing. It is installed from the Power Platform Skills marketplace and acts with the signed-in user's permissions, licenses and data policies.

### Remote monitoring and control of unattended runs
- **Status:** Roadmap
- **Last change:** 2026-12-16, added to the Microsoft 365 Roadmap, preview January 2027, general availability March 2027
- **More info:** [Microsoft 365 Roadmap item 579909](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579909)

Users will be able to watch an unattended desktop flow run live from Power Automate and take control of the machine remotely when needed. It helps troubleshoot unattended automations without direct access to the machine.

### Replay desktop flow runs in the designer
- **Status:** Roadmap
- **Last change:** 2026-12-29, added to the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 582582](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582582)

Makers open an earlier desktop flow run from the Power Automate portal and step through it in the designer, with the actions, logs and variable values shown together. For unattended runs with video logging, the recording plays alongside. The replay is read-only and does not run the flow again.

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
