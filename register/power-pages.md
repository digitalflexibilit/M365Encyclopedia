# Power Pages

Last updated: 2026-12-31

## Current features

### Authentication governance controls
- **Status:** Preview
- **Last change:** 2026-11-09, public preview announced
- **More info:** [Use governance controls to manage site authentication](https://learn.microsoft.com/en-us/power-pages/security/external-auth-control)

Admins with the Power Platform Administrator or Dynamics 365 Administrator role can allow or block sign-in options for Power Pages sites in the Power Platform admin center: protocols (OpenID Connect, SAML 2.0, WS-Federation, OAuth 2.0), the Google, Microsoft and Facebook providers, and local authentication. Restrictions can apply to selected sites. Makers then see blocked options greyed out in design studio, and site owners get an email when a control changes.

### Client API
- **Status:** GA
- **Last change:** 2026-12-31, general availability blog post of December 30; the ready function Microsoft.Dynamic365.Portal.onPagesClientApiReady is deprecated in favor of Microsoft.PowerPages.onPagesClientApiReady; 2026-11-16, announced in the October/November 2026 Power Platform feature update
- **More info:** [Power Pages Client APIs overview](https://learn.microsoft.com/en-us/power-pages/configure/client-api/)

A JavaScript API ($pages) for pro developers to work with forms, controls, modern lists, user authentication, languages and Dataverse records, files and images on a site. It can call server logic and cloud flows, and send messages or events to Copilot Studio agents with $pages.agent.SendActivity.

### Git integration for Power Pages
- **Status:** GA
- **Last change:** 2026-12-23, general availability announced on 2026-12-18
- **More info:** [Use Git integration with Power Pages](https://learn.microsoft.com/en-us/power-platform/alm/power-pages/power-pages-source-control)

Makers and developers connect a Power Pages development environment to an Azure DevOps Git repository and commit and pull site changes from the Source control page of a solution. Teams can review changes in pull requests and work in separate environments on separate branches. It supports sites on the enhanced data model and single-page application (SPA) code sites, not the standard data model. It needs Managed Environments and the System Administrator role; GitHub is not supported yet. Test and production deployments still use managed solutions or pipelines.

### MCP server for Power Pages
- **Status:** Preview
- **Last change:** 2026-01-30 public preview, GA planned December 2026
- **More info:** [MCP Server for Power Pages overview](https://learn.microsoft.com/en-us/power-pages/configure/mcp-overview)

Lets AI agents such as Microsoft 365 Copilot create, read, update and delete Dataverse records through a Power Pages site while respecting web roles and table permissions. Used by makers.

### Near-real-time server-side cache invalidation
- **Status:** GA
- **Last change:** 2026-12-17, announced as available
- **More info:** [How server-side caching works in Power Pages](https://learn.microsoft.com/power-pages/admin/clear-server-side-cache)

When Dataverse records used by a site are created, changed or deleted outside the site, for example by Power Apps, Power Automate flows or integrations, the site cache is cleared typically within 15 to 20 seconds instead of after up to 15 minutes. Makers and admins only need Dataverse change tracking on the tables involved. Caching itself stays in place, and open browser pages do not refresh automatically. Not available in GCC, GCC High or DoD.

### Non-SPA sites with agentic coding tools
- **Status:** Preview
- **Last change:** 2026-12-12, general availability planned for January 2027 (Microsoft 365 Roadmap item 577900); 2026-11-06, preview announced
- **More info:** [Create and edit non-SPA Power Pages sites with Agentic Coding tools](https://www.microsoft.com/en-us/power-platform/blog/power-pages/create-and-edit-non-spa-power-pages-sites-with-agentic-coding-tools/)

The Power Pages plugin (version 3.0.0 or later) for GitHub Copilot CLI or Claude Code can now create and edit traditional Power Pages sites built with web templates and Liquid, not only single-page app sites. Makers can add pages and navigation, edit content snippets, web templates, multilingual content and styling, and review a plan before deploying with PAC CLI. The site must use the enhanced data model.

### Power Pages sites in Monitor
- **Status:** Roadmap
- **Last change:** 2026-12-02, added to the Microsoft 365 Roadmap: preview December 2026, general availability January 2027
- **More info:** [Microsoft 365 Roadmap item 581786](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581786)

Admins see Power Pages sites in Monitor in the Power Platform admin center, next to apps, flows and agents. Each site shows daily session count, average session duration and page load time with 30 days of history. Only tenant-level analytics must be turned on; alerts for sites come later.

### Power Pages sites in Power Platform inventory
- **Status:** Preview
- **Last change:** 2026-11-19, public preview announced, rolling out gradually across regions
- **More info:** [Power Pages sites in Power Platform inventory (preview)](https://learn.microsoft.com/en-us/power-pages/admin/power-pages-inventory)

Power Pages sites now appear in the tenant-wide inventory in the Power Platform admin center (Manage > Inventory), next to apps, flows, agents and environments. Admins with the Global, Power Platform or Dynamics 365 administrator role can find sites, check owners, and review sites that allow anonymous access or public developer sites. Site data can also be queried through Azure Resource Graph, the Power Platform API or the Power Platform for Admins V2 connector.

### Server diagnostics with Application Insights
- **Status:** Preview
- **Last change:** 2026-12-14, public preview announced
- **More info:** [Monitor Power Pages server diagnostics with Application Insights (preview)](https://learn.microsoft.com/en-us/power-pages/go-live/monitor-server-diagnostics-application-insights)

Makers and admins export a Power Pages site's server telemetry (requests, Dataverse and other dependency calls, exceptions, custom logs from server logic and Liquid, and sign-in and sign-out events) to their own Azure Application Insights resource. They turn it on with two site settings: the connection string and the telemetry categories. It helps find slow or failed requests; Application Insights ingestion and retention can incur Azure charges.

### Transfer site ownership
- **Status:** GA
- **Last change:** 2026-11-16, announced in the October/November 2026 Power Platform feature update
- **More info:** [Transfer ownership of a Power Pages site](https://learn.microsoft.com/en-us/power-pages/admin/transfer-ownership)

Admins move the primary owner of a Power Pages site to another member user in the Power Platform admin center, under Manage, Power Pages, site details, Edit. The previous owner can lose access, and the transfer can only be reversed by transferring back. Transfers are logged in Microsoft Purview.

## Retired / replaced

| Feature | Date | Successor | More info |
|---|---|---|---|
