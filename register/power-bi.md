# Power BI

Last updated: 2026-12-28

## Current features

### App-scoped Copilot
- **Status:** Retiring
- **Last change:** 2026-12-05, retirement set for January 15, 2027; 2026-11-19, removal scheduled for January 2027 (November 2026 update)
- **More info:** [Microsoft Copilot in Power BI and Microsoft Fabric (preview)](https://learn.microsoft.com/en-us/fabric/iq/connectors/copilot-power-bi-fabric)

App-scoped Copilot in Power BI workspace apps, and its app setting, will be removed in January 2027. App content, audiences and permissions do not change, and Copilot inside eligible reports stays available.

### Artifact info header for Power BI tabs in Teams
- **Status:** GA
- **Last change:** 2026-11-06, included in the October 2026 Power BI update
- **More info:** [Embed Power BI content in Microsoft Teams](https://learn.microsoft.com/en-us/power-bi/collaborate-share/office-integration/service-embed-report-microsoft-teams)

Power BI tabs in Teams show a header with the content name, most recent data refresh time and sensitivity label. It covers reports, dashboards, scorecards, apps and org apps, and helps viewers judge how current the data is.

### Auto-expand hierarchy axis with field parameters
- **Status:** GA
- **Last change:** 2026-11-08, included in the October 2026 Power BI update
- **More info:** [Customize x-axis and y-axis properties](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-customize-x-axis-and-y-axis)

Bar, column and line charts expand hierarchy axes automatically when several columns are selected, including columns supplied by field parameters. Report viewers can switch axis fields through a slicer or Personalize this visual.

### Card visual trend charts
- **Status:** Preview
- **Last change:** 2026-11-19, Trend axis for cards added in the November 2026 update
- **More info:** [See What's New in the November 2026 Power BI Update](https://learn.microsoft.com/en-us/power-bi/fundamentals/whats-new)

Report creators use the Trend axis to add a trend chart to a card visual, with formatting for labels, markers, axes, legends and tooltips. It shows how a value developed over time next to the headline number.

### Chart plot area background color
- **Status:** GA
- **Last change:** 2026-11-08, included in the October 2026 Power BI update
- **More info:** [Format report visualizations](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualizations-format-visual)

Report creators can set a solid fill for the plot area of bar, column, line, area, combo, ribbon, waterfall and scatter charts. The fill can also follow conditional formatting based on a measure or field value.

### Continuous capacity usage reporting for surge protection
- **Status:** GA
- **Last change:** 2026-11-08, included in the October 2026 Power BI update
- **More info:** [Surge protection](https://learn.microsoft.com/en-us/fabric/enterprise/surge-protection)

Semantic models now report capacity unit usage continuously during long-running background operations instead of mostly at completion. Surge protection can then reject or delay work earlier. No settings change is needed. Used by capacity admins.

### Copilot access setting for semantic models
- **Status:** GA
- **Last change:** 2026-12-22, setting can also be managed through the Power BI REST API with allowCopilotForReaders; setting introduced in the September 2026 update
- **More info:** [Use Copilot with semantic models](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-semantic-models)

People with write permission on a semantic model decide whether read-only users can use Copilot and Microsoft MCP tools on that model and its reports. The setting is on by default and is not inherited by models built on top of it. When it is off, the model is also left out of Copilot search results for everyone. Admins and developers can read and change it in bulk with the Get Dataset and Update Dataset REST APIs.

### Data freshness and sensitivity labels in Teams link preview cards
- **Status:** GA
- **Last change:** 2026-11-23, listed in What's new in Power BI collaboration and integration for November 2026
- **More info:** [What's new in Power BI collaboration and integration](https://learn.microsoft.com/en-us/power-bi/collaborate-share/office-integration/whats-new#november-2026)

When someone pastes a link to a Power BI report, app, dashboard or workspace in a Teams chat or channel, the preview card now also shows when the data was last updated and the item's sensitivity label, when available. Chat participants can judge how current and how sensitive the content is before opening it. No setup is needed.

### Embed workspace apps in SharePoint Online
- **Status:** GA
- **Last change:** 2026-11-19, added in the November 2026 update
- **More info:** [See What's New in the November 2026 Power BI Update](https://learn.microsoft.com/en-us/power-bi/fundamentals/whats-new)

Report creators can embed a whole Power BI workspace app, including its navigation, sections and content, in a SharePoint page by using the app URL or a workspace picker. Existing Power BI permissions and audiences still apply.

### Fabric apps in Power BI mobile
- **Status:** GA
- **Last change:** 2026-12-21, added in the December 2026 Power BI mobile update
- **More info:** [View and navigate Fabric apps in Power BI mobile](https://learn.microsoft.com/en-us/power-bi/explore-reports/mobile/mobile-apps-fabric-apps)

Fabric apps open directly in the Power BI mobile apps for iOS and Android instead of in the device browser. Users find them on the Apps and Workspaces pages, in org app navigation, in search, recent items and favorites, and can use full-screen view, sharing, deep links, launch item and Siri on iOS.

### Fabric IQ connectors for ChatGPT and Claude
- **Status:** Preview
- **Last change:** 2026-11-17, announced at Ignite 2026, preview
- **More info:** [Introducing the new Microsoft IQ: putting your organization's intelligence to work in every agent](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent)

Connectors let users query Power BI semantic models from ChatGPT and Claude through Fabric IQ. Answers are grounded in the organization's governed models instead of exported data.

### Filter action button for tables and matrices
- **Status:** Preview
- **Last change:** 2026-11-17, preview in the November 2026 Power BI update
- **More info:** [Add action buttons to Power BI visuals](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualizations-action-buttons)

Report creators turn on Action buttons in the Format visual pane of a table or matrix visual. Report readers then select Filter on the visual to change its visual-level filters in an overlay, with the same filter cards as the Filters pane, even when the Filters pane is hidden. Page and report filters stay in the Filters pane, and locked or hidden filters can't be changed.

### Gantt chart visual
- **Status:** Preview
- **Last change:** 2026-11-04, a new core visual for task durations, progress and milestones (October 2026 update)
- **More info:** [Gantt visual in Power BI](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-gantt)

The Gantt chart shows task durations, progress and milestones on a time axis. Report creators can set axis ranges, category colors, extra task columns and a zoom axis. Enable it under Preview features in Power BI Desktop and restart Desktop.

### List slicer dropdown mode
- **Status:** GA
- **Last change:** 2026-11-19, generally available with formatted dropdowns, selection pills and multi-line selection display (November 2026 update); 2026-11-04, preview of dropdown mode and Show selected first (October 2026 update)
- **More info:** [Create and use a list slicer](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-list-slicer)

List slicers can show as a dropdown with dismissible selection pills, configurable drawer size and search formatting. Show selected first pins active selections to the top of list and button slicers. Report creators use it to save space on a page.

### Microsoft Copilot in Power BI and Fabric
- **Status:** Preview
- **Last change:** 2026-12-28, Power BI blog gives December 18, 2026 as the date the tenant setting switches to on by default (Learn page still shows December 8), existing admin choices are kept
- **More info:** [Microsoft Copilot in Power BI and Microsoft Fabric (preview)](https://learn.microsoft.com/en-us/fabric/iq/connectors/copilot-power-bi-fabric)

A Microsoft Copilot entry point in the Power BI and Fabric navigation that answers questions over Power BI reports, semantic models and other Fabric items through Fabric IQ. Copilot Chat (basic) licenses are supported in this entry point and no Fabric capacity is needed, but users need access to the content. Fabric admins control it with the tenant setting "Users can access Microsoft Copilot available in Power BI and Fabric". It replaces standalone Power BI Copilot.

### Mobile page indicator
- **Status:** GA
- **Last change:** 2026-11-08, included in the October 2026 Power BI update
- **More info:** [Identify report pages that have a mobile layout](https://learn.microsoft.com/en-us/power-bi/explore-reports/mobile/mobile-whats-new-in-the-mobile-apps)

Report page tabs in the report footer show an icon when a page has a mobile layout. Report creators can see which pages are mobile-ready and which still need a layout.

### Personal bookmarks preserve column widths
- **Status:** GA
- **Last change:** 2026-11-08, included in the October 2026 Power BI update
- **More info:** [Personal bookmarks in Power BI](https://learn.microsoft.com/en-us/power-bi/explore-reports/end-user-bookmarks)

Personal bookmarks keep resized and reordered columns in tables and matrices, so applying a bookmark restores the saved layout. Used by report viewers.

### Power BI Desktop for Apps
- **Status:** Preview
- **Last change:** 2026-12-23, public preview available since 2026-12-15, with publishing to Pro and Fabric capacity workspaces; 2026-11-19, announced as an upcoming preview in the November 2026 update
- **More info:** [What is Power BI Desktop for Apps (preview)?](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-for-apps/overview)

A separate desktop application to build interactive Fabric apps on semantic models hosted in the Power BI service. Report creators describe the app in chat, refine it with prompts or manual edits, and publish it to a workspace. It is turned on under Preview features in Power BI Desktop and needs Windows 11, a GitHub account with a GitHub Copilot license and Build permission on each model. The tenant setting is on by default, and Fabric admins can restrict it.

### Power BI integration with OneDrive and SharePoint
- **Status:** GA
- **Last change:** 2026-11-19, generally available in the November 2026 update
- **More info:** [See What's New in the November 2026 Power BI Update](https://learn.microsoft.com/en-us/power-bi/fundamentals/whats-new)

Users can view PBIX files in the browser from OneDrive and SharePoint, and open, save and share them from Power BI Desktop with OneDrive and SharePoint. It lets report creators keep Power BI files next to other team files.

### Power BI Q&A
- **Status:** Retiring
- **Last change:** 2026-11-01, retirement now stated as February 2027 (earlier documentation said December 2026)
- **More info:** [Introduction: Use natural language to explore data with Power BI Q&A](https://learn.microsoft.com/en-us/power-bi/natural-language/q-and-a-intro)

Q&A is the legacy natural language tool that answers questions about a semantic model as charts, on dashboards and in Q&A visuals. It is used by business users and report designers. Microsoft recommends Copilot for Power BI instead.

### Power BI Report skill: custom visuals
- **Status:** GA
- **Last change:** 2026-11-04, can add and format custom visuals (October 2026 update)
- **More info:** [Power BI Report skill](https://learn.microsoft.com/en-us/power-bi/developer/agentic/power-bi-report-skill-overview)

The Power BI Report skill in Skills for Fabric can add supported custom visuals to a report, bind them to report data, apply formatting and validate the result. It can use visuals already imported or help find an AppSource visual. Report creators use it through an AI agent.

### Power BI semantic models in Copilot via Fabric IQ
- **Status:** GA
- **Last change:** 2026-09-25, feature listed
- **More info:** [Introducing the new Copilot with Home, Code and Autopilot](https://blogs.microsoft.com/blog/2026/09/25/introducing-the-new-copilot-with-home-code-and-autopilot/)

Fabric IQ brings governed Power BI semantic models into Copilot Chat and Cowork, so users get answers grounded in existing reports and models.

### R and Python visuals
- **Status:** Retiring
- **Last change:** 2026-11-09, retirement in May 2027 announced
- **More info:** [What are script visuals in Power BI?](https://learn.microsoft.com/en-us/power-bi/create-reports/script-visuals-overview#retirement-of-r-and-python-visuals)

R and Python visuals, including R-powered custom visuals, retire in May 2027. After that they stop working in published reports in the Power BI service, and new Power BI Desktop versions no longer offer them. Report creators should replace them with built-in or custom visuals or move the analysis to a Fabric notebook. Python and R scripts in Power Query are not affected.

### Refreshed design for Power BI on iOS
- **Status:** GA
- **Last change:** 2026-12-21, added in the December 2026 Power BI mobile update
- **More info:** [What's new in the mobile apps for Power BI](https://learn.microsoft.com/en-us/power-bi/explore-reports/mobile/mobile-whats-new-in-the-mobile-apps)

The Power BI app for iPhone and iPad uses Apple's Liquid Glass design. Features stay the same; only the look of the app changes for end users.

### Semantic views
- **Status:** Preview
- **Last change:** 2026-11-19, added in the November 2026 update
- **More info:** [See What's New in the November 2026 Power BI Update](https://learn.microsoft.com/en-us/power-bi/fundamentals/whats-new)

Data modelers define tables, relationships and shared business metrics in a semantic view. Publishing the view creates a managed, read-only Direct Lake on OneLake semantic model, while the view stays the source of truth.

### Standalone Power BI Copilot
- **Status:** Retiring
- **Last change:** 2026-12-28, Power BI blog gives December 18, 2026 as the date the tenant setting switches to off by default (Learn page still shows December 8); 2026-12-05, retirement set for January 15, 2027; 2026-11-19, support planned to end by the end of January 2027 (November 2026 update)
- **More info:** [Microsoft Copilot in Power BI and Microsoft Fabric (preview)](https://learn.microsoft.com/en-us/fabric/iq/connectors/copilot-power-bi-fabric)

The standalone Copilot experience in Power BI on the web, in Teams and in Power BI mobile retires on January 15, 2027. On December 18, 2026 its tenant setting switches to off by default unless an admin already configured it, and admins can turn it back on until retirement. Copilot inside reports remains supported. Microsoft Copilot in Power BI and Fabric is the replacement.

### Visual style presets
- **Status:** GA
- **Last change:** 2026-11-19, generally available in the November 2026 update
- **More info:** [See What's New in the November 2026 Power BI Update](https://learn.microsoft.com/en-us/power-bi/fundamentals/whats-new)

Report creators save visual formatting as reusable style presets, make a preset the default and distribute presets through report themes. Manual style overrides can be reset without removing conditional formatting or actions.

### Workspace outbound access protection for semantic models and reports
- **Status:** GA
- **Last change:** 2026-11-24, generally available for semantic models and interactive reports
- **More info:** [Workspace outbound access protection for semantic models](https://learn.microsoft.com/en-us/fabric/security/workspace-outbound-access-protection-semantic-models)

Workspace admins can turn on outbound access protection so semantic models only connect to data sources allowed by data connection rules. Interactive reports can query semantic models in other workspaces only when the report workspace has an exception for that workspace. Paginated reports, dashboards and scorecards cannot be used in protected workspaces. Requires a Fabric capacity (F SKU).

## Retired / replaced

| Feature | Date | Successor | More info |
|---|---|---|---|
