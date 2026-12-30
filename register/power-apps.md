# Power Apps

Last updated: 2026-12-30

## Current features

### AI row summaries in the modern Data Grid control
- **Status:** Preview
- **Last change:** 2026-11-10, public preview announced in the October/November feature update
- **More info:** [Data Grid modern control in canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/modern-controls/modern-control-data-grid#ai-row-summaries)

Makers set the ShowAIRowSummary property on a canvas app Data Grid so users can open a short AI summary of a Dataverse row without leaving the grid. The grid reuses the row summary configured on the Dataverse table. An admin must allow "Summary in canvas data grid" for the environment in the Copilot settings of the Power Platform admin center. It is off by default.

### Attachments modern control in canvas apps
- **Status:** GA
- **Last change:** 2026-12-15, documented as generally available on Microsoft Learn; Microsoft 365 Roadmap item 580453 lists general availability for December 2026
- **More info:** [Attachments modern control in canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/modern-controls/modern-control-attachments)

Makers add a modern Attachments control to a canvas app so users can add, download and remove files on a record, with a file picker and drag-and-drop on the web. Unlike the classic control it works outside a form, and its output can go straight to Patch for SharePoint or Dataverse attachments or a Dataverse file column. Makers set limits for file count, file size and file types. Modern controls and themes must be turned on in the app.

### Authoring agent in canvas studio
- **Status:** Preview
- **Last change:** 2026-11-10, public preview announced in the October/November feature update
- **More info:** [Build canvas apps with the authoring agent in Power Apps canvas studio (preview)](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/canvas-authoring-agent)

An agent pane in Power Apps Studio builds or edits a canvas app from a plain-language description. The agent shows a plan for approval, then creates screens, controls and Power Fx formulas in the open app. Makers sign in with a GitHub account, and GitHub bills that account for usage. A tenant admin must turn on "Agentic Coauthoring in Power Apps using GitHub". The preview is limited to the United States and English.

### Breadcrumb modern control in canvas apps
- **Status:** Rolling out
- **Last change:** 2026-12-24, generally available from Power Apps version 3.26122, worldwide rollout listed for January 11 (the control page still says preview)
- **More info:** [Breadcrumb modern control in canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/modern-controls/modern-control-breadcrumb)

Shows a navigation trail in a canvas app so users see where they are and can go back to a higher level. Makers supply the trail as a table in the Items property and add the navigation with Power Fx in OnSelect. The control does not build the trail by itself.

### Build model-driven apps with Copilot Cowork
- **Status:** Preview
- **Last change:** 2026-11-25, added to the Microsoft 365 Roadmap: preview November 2026, general availability January 2027
- **More info:** [Microsoft 365 Roadmap item 579979](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579979)

Makers and information workers describe a business scenario to Copilot Cowork, which uses the model-app-builder skill to draft an app specification and build plan for review, then creates the model-driven app with its Power Apps and Dataverse components. Makers keep refining in Cowork or open the app in Power Apps to customize it.

### Calendar and card view layouts in model-driven apps
- **Status:** Roadmap
- **Last change:** 2026-11-14, added to the Microsoft 365 Roadmap, preview planned for December 2026 and GA for February 2027
- **More info:** [Microsoft 365 Roadmap item 575294](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=575294)

Makers can show a view as a calendar or as a stack of cards instead of the default grid. They set the layout in the model-driven app designer, and users get a different way to see and work with the records.

### Canvas authoring agent plugin
- **Status:** GA
- **Last change:** 2026-09-01, generally available
- **More info:** [Canvas authoring agent plugin now generally available](https://www.microsoft.com/en-us/power-platform/blog/power-apps/turbocharge-your-canvas-development-with-the-canvas-authoring-agent-plugin-now-generally-available/)

Lets makers and coding agents such as GitHub Copilot or Claude Code coauthor the same canvas app. Agents use an MCP server to create screens, add controls, write Power Fx formulas and validate changes. Power Apps Studio must be open with coauthoring enabled.

### Card gallery, Persona, Avatar group and Metrics card controls
- **Status:** Rolling out
- **Last change:** 2026-12-24, Metrics card generally available from Power Apps version 3.26122, worldwide rollout listed for January 11; 2026-11-25, general availability added to the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 580456](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=580456)

New modern controls for canvas apps: a card gallery for responsive record cards, Persona and Avatar group for people and presence, and a Metrics card for key figures. Makers supply data, presence and calculations through properties and Power Fx.

### Cross-environment comment import and export
- **Status:** Retiring
- **Last change:** 2026-12-24, removal date moved from 2026-12-31 to 2027-01-11; 2026-11-02, dedicated action removed after 2026-12-31
- **More info:** [Important changes (deprecations) coming in Power Platform](https://learn.microsoft.com/en-us/power-platform/important-changes-coming)

After 11 January 2027 makers can no longer use the dedicated action to import and export comments between environments in the Power Platform component designers, including the model-driven app designer. Comments inside an environment keep working and existing comments are not removed. Microsoft suggests keeping collaboration notes in source-controlled documentation or ALM pipelines.

### Data Grid pagination in canvas apps
- **Status:** Rolling out
- **Last change:** 2026-11-10, announced in the October/November feature update
- **More info:** [Data Grid modern control in canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/modern-controls/modern-control-data-grid#pagination)

The modern Data Grid control can load more records as users scroll or show numbered pages with an adjustable page size. Makers set the Pagination and PageSize properties. Pagination is off by default, so existing apps keep their behavior, and it does not bypass delegation limits.

### Dataverse.Unmask function
- **Status:** Preview
- **Last change:** 2026-11-10, preview listed in the October/November feature update
- **More info:** [Dataverse.Unmask function](https://learn.microsoft.com/en-us/power-platform/power-fx/reference/function-dataverse-unmask)

A Power Fx function that requests the unmasked value of one masked (secured) Dataverse column for a single record, on demand. Makers use it in canvas apps so sensitive values stay masked until a user needs them. Dataverse column security and permissions still decide whether the value is returned.

### Display density in model-driven apps
- **Status:** Preview
- **Last change:** 2026-12-12, general availability planned for January 2027 (Microsoft 365 Roadmap item 572682); 2026-11-16, public preview announced in the October/November 2026 Power Platform feature update
- **More info:** [Appearance settings for model-driven apps (preview)](https://learn.microsoft.com/en-us/power-apps/user/appearance-settings)

Users pick Comfortable, Cozy or Compact spacing in the Appearance tab of Personal settings, so data-heavy work fits more information on screen. Admins can set an environment default and makers an app default, or turn the option off for an app. Requires the header and navigation refresh (wave 2) on the app.

### Generative pages: AI models through GitHub
- **Status:** Preview
- **Last change:** 2026-12-30, added to this register; general availability planned for February 2027 (Microsoft 365 Roadmap item 576285)
- **More info:** [Generate a page using natural language](https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/generative-pages#connect-a-github-account-to-use-additional-ai-models-preview)

Makers connect their GitHub account in the generative page designer to choose from additional AI models when they create or refine a page in a model-driven app. Use is billed in GitHub AI Credits to that account, and prompts and app context are sent to GitHub under its terms. According to the roadmap, the connection also makes the designer available in regions without dedicated Power Apps GPU capacity.

### Generative pages: custom APIs and Application Insights telemetry
- **Status:** Preview
- **Last change:** 2026-12-12, general availability planned for January 2027 (Microsoft 365 Roadmap items 576284 and 576282); 2026-11-10, both capabilities in public preview
- **More info:** [Generate a page using natural language with model-driven apps in Power Apps](https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/generative-pages)

Generative pages in model-driven apps can call Dataverse custom APIs to run server-side business logic, such as approvals or price calculations, as the signed-in user. When an admin sets up Application Insights data export for the environment, page load performance, errors, data operations and navigation telemetry are exported automatically. Used by makers and admins.

### Generative pages: Power Platform connectors
- **Status:** Preview
- **Last change:** 2026-12-12, on the Microsoft 365 Roadmap (item 576283) with preview from September 2026 and general availability planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 576283](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=576283)

Makers can use data from Power Platform connectors in generative pages in model-driven apps. After creating a connection and adding a connection reference to the environment, they pick the connector data and describe how the page should use it, in the generative page designer or through the generative pages AI plugin.

### Header and navigation refresh in model-driven apps
- **Status:** GA
- **Last change:** 2026-12-20, Microsoft 365 Roadmap item 576781 marked as launched; generally available from build 2609.1 and still opt-in
- **More info:** [Modern, refreshed look for model-driven apps](https://learn.microsoft.com/en-us/power-apps/user/modern-fluent-design)

The second wave of the model-driven app redesign brings a modern app header, a simpler sitemap and more working space on forms, where only the command bar stays fixed and a condensed sticky header keeps the record visible. Makers turn it on per app in the app designer under Settings, Features, Header and navigation refresh; apps generated by the Plan designer get it automatically. It requires the New Look (wave 1).

### Microsoft Copilot in canvas apps
- **Status:** Rolling out
- **Last change:** 2026-11-21, general availability announced for November 2026 (documentation still says preview)
- **More info:** [Add Microsoft Copilot Chat for app users in canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/microsoft-365-copilot-canvas-app)

App users open Copilot in a canvas app and ask questions in plain language about the app's Dataverse or SharePoint list data. Admins turn it on per environment in the Power Platform admin center, and makers enable it per app in Settings. Answers are read-only unless a maker customizes Copilot with an agent. Users need a Microsoft 365 Copilot license, and the feature uses Dataverse Search. Replaces Copilot control in canvas apps.

### Modernized Personal settings in model-driven apps
- **Status:** Roadmap
- **Last change:** 2026-11-14, added to the Microsoft 365 Roadmap, planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 579899](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579899)

The Personal settings page in model-driven apps gets clearer organization, updated navigation and a more consistent design. It is on by default, and users can switch back to the classic page with a button.

### Responsive SharePoint list form template
- **Status:** Rolling out
- **Last change:** 2026-11-10, announced in the October/November feature update
- **More info:** [Understand SharePoint forms integration](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/sharepoint-form-integration)

When a maker customizes a SharePoint list form with Power Apps, the new template uses a flexible canvas with layout containers and a multi-column form that adapts to the available width. The old template used a phone-sized single-column form. Existing customized forms keep their layout.

### Row summaries in US Government clouds
- **Status:** Roadmap
- **Last change:** 2026-12-12, added to the Microsoft 365 Roadmap (item 576279), planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 576279](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=576279)

AI-generated row summaries in model-driven apps come to supported US Government cloud environments, within their compliance and data boundary requirements. Admins and makers turn on and configure the summaries, and users see a short overview of a record at a glance.

### Updated template for apps created from SharePoint lists
- **Status:** Rolling out
- **Last change:** 2026-11-10, announced in the October/November feature update
- **More info:** [Create a canvas app with data from a SharePoint list](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/app-from-sharepoint)

Apps that makers generate from a SharePoint list get a responsive records screen with grid and list views built on the modern Data Grid and modern forms, plus separate screens to create and edit items. The template that is used depends on the environment.

## Retired / replaced

| Feature | Date | Successor | More info |
|---|---|---|---|
| Copilot control in canvas apps | 2026-02-02 | Microsoft Copilot in canvas apps | [Add a Copilot control to a canvas app](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/add-ai-copilot) |
| Power Apps Ideas and formula generation in canvas apps | 2026-12-11 | Writing Power Fx in the formula bar; Explain this formula stays | [Important changes (deprecations) coming in Power Platform](https://learn.microsoft.com/en-us/power-platform/important-changes-coming) |
| AI-generated descriptions for canvas apps | 2026-11-30 | Writing descriptions by hand | [Important changes (deprecations) coming in Power Platform](https://learn.microsoft.com/en-us/power-platform/important-changes-coming) |
| AI-generated descriptions for model-driven apps | 2026-11-30 | Writing descriptions by hand, or the model app-builder skill | [Important changes (deprecations) coming in Power Platform](https://learn.microsoft.com/en-us/power-platform/important-changes-coming) |
| Copresence in Power Apps plans | 2026-11-30 | None | [Important changes (deprecations) coming in Power Platform](https://learn.microsoft.com/en-us/power-platform/important-changes-coming) |
| Record-level copresence in model-driven apps | 2026-11-30 | None; record sharing stays | [Important changes (deprecations) coming in Power Platform](https://learn.microsoft.com/en-us/power-platform/important-changes-coming) |
| Rename controls with Copilot | 2026-12-11 | Renaming controls by hand in Tree view | [Important changes (deprecations) coming in Power Platform](https://learn.microsoft.com/en-us/power-platform/important-changes-coming) |
