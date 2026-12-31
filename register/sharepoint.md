# SharePoint

Last updated: 2026-12-31

## Current features

### Agent access heatmap
- **Status:** GA
- **Last change:** 2026-12-02, Microsoft 365 Roadmap item 565027 marked as launched for worldwide, GCC, GCC High and DoD; 2026-11-17, announced at Ignite 2026, GA expected in December 2026
- **More info:** [Microsoft 365 Roadmap item 565027](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=565027)

A heatmap for SharePoint admins that shows where agents access SharePoint and OneDrive content, broken down by sensitivity label, department and agent platform. It helps admins spot risky agent access before it becomes oversharing.

### Agent access insights report
- **Status:** GA
- **Last change:** 2026-11-21, highlighted at Ignite 2026 together with a file-level Everyone except external users report
- **More info:** [Monitor agent access to SharePoint and OneDrive](https://learn.microsoft.com/en-us/sharepoint/insights-on-agent-access)

Shows SharePoint admins how agents, such as SharePoint agents, declarative agents and custom agents, read and search content across SharePoint and OneDrive, based on audit logs. Admins see the sites with the most agents and the top agents per site, and can apply Restricted access control or Restricted content discovery from the report. Found in the SharePoint admin center under Reports, Agent insights, or through PowerShell. Without SharePoint Advanced Management, admins must first enable data collection.

### AI in SharePoint for government clouds
- **Status:** Roadmap
- **Last change:** 2026-12-15, DoD added for February 2027 (item 583088); 2026-12-11, added to the Microsoft 365 Roadmap: GCC January 2027 (item 583086), GCC High February 2027 (item 583087)
- **More info:** [Microsoft 365 Roadmap item 583086](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=583086)

Brings AI in SharePoint to GCC, GCC High and DoD tenants. Users describe what they need in natural language and Copilot helps create, configure and use sites, pages, lists and libraries in a multi-turn conversation.

### AI input widget and content preview in Copilot
- **Status:** GA
- **Last change:** 2026-12-11, Microsoft 365 Roadmap status Launched (November 2026); 2026-12-01, rolled out in November 2026
- **More info:** [Microsoft 365 Roadmap item 574106](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=574106)

Users of Copilot in SharePoint see saved and unsaved preview content beside the chat, and can fill in HTML forms that Copilot creates and send their answers back to the chat. It helps review and refine what Copilot builds before saving it.

### AI-powered workflows
- **Status:** Roadmap
- **Last change:** 2026-12-28, rollout planned from early to late January 2027 (MC1603746); 2026-12-23, added to the Microsoft 365 Roadmap
- **More info:** [Microsoft 365 Roadmap item 583886](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=583886)

Users describe a business process in plain language to create a SharePoint workflow, and can add AI steps next to the existing workflow actions. AI steps analyze SharePoint content, for example to review a newly uploaded document against business requirements and notify the right people. Workflows run on triggers or schedules. AI steps run on Copilot Studio and consume Copilot Credits, so admins need to set up billing for them.

### App Intelligence for SharePoint and OneDrive
- **Status:** Roadmap
- **Last change:** 2026-11-17, announced at Ignite 2026, GA expected in December 2026
- **More info:** [Microsoft 365 Copilot and AI Agent readiness and resiliency with SharePoint Content Governance](https://techcommunity.microsoft.com/blog/spblog/microsoft-365-copilot-and-ai-agent-readiness-and-resiliency-with-sharepoint-cont/4573034)

Helps admins find third-party apps with high-privilege access to SharePoint and OneDrive and restrict that access. Intended to reduce the risk of apps reading more content than they need.

### App-only permission for tenant App Catalog writes
- **Status:** Rolling out
- **Last change:** 2026-11-25, announced: from 2027-01-31 Sites.ReadWrite.All alone no longer authorizes app-only App Catalog writes
- **More info:** [Configure app-only permissions for tenant App Catalog operations](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/tenant-app-catalog-app-only-permissions)

From 31 January 2027, apps that use app-only authentication to add or update packages or Tenant-Wide Extensions in the SharePoint tenant App Catalog need the SharePointTenantSettings.ReadWrite.All application permission on the Office 365 SharePoint Online resource. This mostly affects unattended automation such as CI/CD pipelines and deployment scripts. Admins add the permission in the Entra app registration, grant admin consent and retest; actions in the App Catalog UI, delegated workflows, reads and deletes are not affected.

### Application Restrictions for apps and agents
- **Status:** Rolling out
- **Last change:** 2026-11-17, announced as GA at Ignite 2026, cmdlets rolling out
- **More info:** [Restrict SharePoint site access for applications and agents with Application Restrictions](https://learn.microsoft.com/en-us/sharepoint/restrict-application-agent-access)

Lets SharePoint admins decide which third-party apps and agents can reach a site, even when the app has Entra consent and SharePoint permissions. Each site gets an allow list or a deny list, and a tenant deny list blocks an app everywhere; an agent blueprint ID covers all agents built from it. Configured only with SharePoint Online PowerShell. Microsoft first-party apps and OneDrive are not in scope.

### Audience-targeted news notifications
- **Status:** Roadmap
- **Last change:** 2026-12-18, added to the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 583626](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=583626)

Authors of news posts in organizational news sites, including home sites, can choose to notify only the intended audience instead of relying on SharePoint's automatic notifications. Readers in that audience are notified without having to follow the site. Planned for worldwide and US government clouds.

### Catalog management
- **Status:** GA
- **Last change:** 2026-11-21, highlighted at Ignite 2026 for governance at scale
- **More info:** [Catalog management in SharePoint Advanced Management](https://learn.microsoft.com/en-us/sharepoint/catalog-management)

Groups SharePoint sites into categories and groups from existing metadata, such as department, region, custom site properties or Entra ID extension attributes. Admins use the groups to understand where content sits and to apply Restricted content discovery to up to 20,000 sites at once. Part of SharePoint Advanced Management, found under Reports in the SharePoint admin center.

### Choose the AI model and reasoning effort in Copilot in SharePoint and OneDrive
- **Status:** Roadmap
- **Last change:** 2026-12-15, added to the Microsoft 365 Roadmap (item 582729), general availability planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 582729](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582729)

Users in organizations that have turned on Copilot Credits pick the AI model that Copilot in SharePoint and OneDrive uses and set the reasoning effort from Light to Max. Auto stays the default and is included with the Microsoft 365 Copilot license, while choosing a specific model uses Copilot Credits for that chat. Admins control which model providers are available.

### Classic pages in the SharePoint admin center
- **Status:** Retiring
- **Last change:** 2026-12-27, rollout from late December 2026 to late February 2027 (Message Center post MC1605702)
- **More info:** [Prepare for transitioning classic pages in SharePoint admin center](https://learn.microsoft.com/en-us/sharepoint/spo-tenant-admin-readonly)

Classic pages in the tenant admin site of the SharePoint admin center become read-only or are retired, so SharePoint admins can no longer save changes there. A banner on each page shows which of the two applies. Examples are the pages for the term store, search configuration and site settings. Admins should use the modern admin experience for edits and update their runbooks.

### Classic publishing sites and classic pages
- **Status:** Retiring
- **Last change:** 2026-11-25, follow-up notice: from March 1, 2027 classic publishing sites cannot be created; classic user-created pages become read-only from October 1, 2028
- **More info:** [Upcoming changes to classic publishing sites, classic pages, and custom scripting in SharePoint Online](https://learn.microsoft.com/sharepoint/classic-user-created-page-deprecation)

From March 1, 2027 no tenant can create classic publishing sites or turn on the publishing feature, and AllowClassicPublishingSiteCreation is locked to False. Tenants created from that date cannot create classic pages or add custom scripts. From October 1, 2028 classic wiki, Web Part, blog, publishing and custom ASPX pages become read-only in all tenants. Admins should inventory classic pages and move to modern pages.

### Copilot in SharePoint PDF, version history and Advanced Autofill
- **Status:** Rolling out
- **Last change:** 2026-12-04, create a PDF from content or a blank layout and convert Office documents to PDF from the Copilot conversation (December 2026 update); 2026-10, PDF page and section tools, version history restore, Advanced Autofill
- **More info:** [What’s new in Copilot in SharePoint: October 2026](https://techcommunity.microsoft.com/blog/spblog/what%E2%80%99s-new-in-copilot-in-sharepoint-october-2026/4535423)

Copilot can work with PDFs at page and section level, such as extracting sections, reordering pages and splitting a file, create a new PDF and convert Office documents such as Word reports to PDF. It can read a file’s version history, explain what changed and restore an earlier version. Autofill fills library columns from a description, and Advanced Autofill needs Copilot Credits. End users need a Microsoft 365 Copilot license.

### Copilot metadata understanding for libraries and folders
- **Status:** Rolling out
- **Last change:** 2026-07, column metadata used in Copilot queries scoped to a library or folder
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes)

When a SharePoint document library or folder is attached to Microsoft 365 Copilot, or its URL is given, Copilot now uses the column metadata of that library. This makes answers about the documents more accurate. End users use it in Copilot on the web with a Microsoft 365 Copilot license.

### Copilot UX components (SharePoint Framework)
- **Status:** GA
- **Last change:** 2026-11-24, components can now be packaged as plugins for Copilot Cowork and standard Copilot chat; mobile support (iOS, Android, Teams mobile) rolling out
- **More info:** [Overview of Copilot UX components](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/copilot/overview-copilot-apps)

Developers use SharePoint Framework (SPFx) 1.24 or later to build interactive UI components that render inside Microsoft 365 Copilot, packaged with a declarative agent in a .sppkg file and hosted from the tenant's SharePoint App Catalog. Since 24 November 2026 components can also be packaged manually with skills as a plugin, so Copilot shows the right component based on the user's intent without opening a specific agent; admins deploy or block plugins under Agents > Tools in the Microsoft 365 admin center. Users need a Microsoft 365 Copilot license, and there are no consumption-based charges for the components themselves.

### Create Word, Excel and PowerPoint files with Copilot
- **Status:** GA
- **Last change:** 2026-12-08, Microsoft 365 Roadmap item 560337 marked as launched, December 2026
- **More info:** [Get started with Copilot in SharePoint](https://learn.microsoft.com/en-us/sharepoint/copilot-in-sharepoint-get-started)

Users ask Copilot in SharePoint to create a Word document, Excel workbook or PowerPoint presentation from information they gathered in SharePoint. Creating individual files is included with the Microsoft 365 Copilot license; creating files at scale is advanced work that uses Copilot Credits.

### Enterprise store plugins in Copilot in SharePoint
- **Status:** GA
- **Last change:** 2026-12-11, Microsoft 365 Roadmap status Launched (December 2026)
- **More info:** [Microsoft 365 Roadmap item 567669](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=567669)

Copilot in SharePoint can use plugins from the organization's enterprise store. A plugin can bundle skills, MCP servers and other capabilities, and works the same in Copilot in SharePoint as in other agentic products, whether an admin installed it for the tenant or a user added it. Plugins are governed in the Microsoft 365 admin center.

### Everyone except external users permissions report
- **Status:** GA
- **Last change:** 2026-10-06, released on web
- **More info:** [Release Notes for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes)

Gives SharePoint Advanced Management admins an item-level report of content shared with the Everyone and Everyone except external users groups. Admins use it to find oversharing, for example before rolling out Copilot.

### FAQ web part authoring changes
- **Status:** GA
- **Last change:** 2026-11-27, listed as launched on the Microsoft 365 Roadmap
- **More info:** [Microsoft 365 Roadmap item 570647](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570647)

The FAQ web part now offers a standard, non-AI experience for creating, editing and managing FAQs by hand. AI-assisted FAQ creation and import moves to Copilot in SharePoint authoring, where authors prompt Copilot with chosen grounding sources and the result is saved to the FAQ web part. Existing FAQ web parts keep working without migration.

### File archive policies
- **Status:** Preview
- **Last change:** 2026-11-17, file-level archive announced as GA and inactive file policies in public preview at Ignite 2026
- **More info:** [New-SPOFileArchivePolicy](https://learn.microsoft.com/powershell/module/microsoft.online.sharepoint.powershell/new-spofilearchivepolicy?view=sharepoint-ps)

Admins can archive individual inactive files instead of whole sites. A policy sets how many months without access count as inactive, which file types are included and which SharePoint sites or OneDrive accounts are in scope, and a what-if mode reports what would be archived first. Policies are created with New-SPOFileArchivePolicy or through the SharePoint Admin Agent.

### Home site management in the SharePoint admin center
- **Status:** Rolling out
- **Last change:** 2026-12-20, rolling out (Microsoft 365 Roadmap item 567887)
- **More info:** [Set up Viva Connections](https://learn.microsoft.com/en-us/sharepoint/homesites/set-up-admin-center)

SharePoint admins add home sites, set audiences, change the priority order and remove home sites under Settings, Home sites in the SharePoint admin center, instead of in the Viva Connections settings of the Microsoft 365 admin center. Existing experiences, audiences and order move over automatically. Two or more home sites need a Viva Suite or Viva Communications and Communities license for every user. The Viva Connections management pages in the Microsoft 365 admin center stay available during the transition and will then be retired.

### HTML list views with Copilot
- **Status:** Rolling out
- **Last change:** 2026-12-04, announced in What's New in Copilot in SharePoint: December 2026
- **More info:** [What's New in Copilot in SharePoint: December 2026](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424)

Copilot in SharePoint turns a list or library into a live dashboard or report that is saved as a view and updates as items change. Generated pages can use built-in charts, diagrams, maps, 3D scenes and animations, and users can edit the HTML by hand and preview it before publishing. Included with a Microsoft 365 Copilot license.

### HTML pages with Copilot
- **Status:** GA
- **Last change:** 2026-12-20, Microsoft 365 Roadmap item 569208 marked as launched (general availability); 2026-10-31, public preview from early October
- **More info:** [Create, edit and publish HTML pages in SharePoint](https://support.microsoft.com/en-us/sharepoint/create-edit-publish-html-pages)

Authors create an HTML page with Copilot or upload their own HTML to the Site Pages library, then edit, publish and share it alongside ASPX pages. Creating or editing with Copilot needs a Microsoft 365 Copilot license; uploading, editing directly, publishing and viewing do not. Site owners control it per site with the Allow HTML files setting, and tenant admins cannot turn it off for the whole tenant.

### Interactive forms with Copilot
- **Status:** Rolling out
- **Last change:** 2026-12-04, announced in What's New in Copilot in SharePoint: December 2026
- **More info:** [What's New in Copilot in SharePoint: December 2026](https://techcommunity.microsoft.com/blog/spblog/whats-new-in-copilot-in-sharepoint-december-2026/4535424)

Copilot in SharePoint builds a guided form over a list or library that writes the answers back to SharePoint on submit, and the form can be saved as a skill or a list button. It can also turn an approved document template into a fill-in form and set up collection forms that gather documents into a library. Included with a Microsoft 365 Copilot license.

### Microsoft Entra B2B for external sharing
- **Status:** Rolling out
- **Last change:** 2026-12-22, Microsoft 365 Roadmap item 557682 updated on 2026-12-17, still rolling out; retirement of SharePoint one-time passcode started in October 2026 for commercial tenants
- **More info:** [SharePoint and OneDrive integration with Microsoft Entra B2B](https://learn.microsoft.com/en-us/sharepoint/sharepoint-azureb2b-integration)

SharePoint and OneDrive use Microsoft Entra B2B guest accounts to invite and authenticate external people, and commercial tenants cannot opt out. External users without a matching guest account lose access to earlier "Specific people" links until an admin creates the account or someone shares an item with them again. Anyone links are not affected, and the email one-time passcode in Microsoft Entra B2B stays available. Replaces SharePoint one-time passcode (SPO OTP) authentication.

### Modernized site settings pages
- **Status:** Roadmap
- **Last change:** 2026-12-08, added to the Microsoft 365 Roadmap, planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 581730](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581730)

Classic SharePoint site settings pages get the modern SharePoint visual style. The Site Settings page uses a two-level menu by category instead of a list of links, so site owners find settings more easily. The settings and their data do not change.

### Multi-Geo default geo move
- **Status:** Preview
- **Last change:** 2026-11-17, public preview announced at Ignite 2026
- **More info:** [Microsoft 365 Copilot and AI Agent readiness and resiliency with SharePoint Content Governance](https://techcommunity.microsoft.com/blog/spblog/microsoft-365-copilot-and-ai-agent-readiness-and-resiliency-with-sharepoint-cont/4573034)

Customers with Multi-Geo can move their default SharePoint and OneDrive geo location to a more specific region, such as Germany or Korea. This helps meet data residency requirements for the central location.

### Organization-wide page templates
- **Status:** Rolling out
- **Last change:** 2026-12-15, rolling out to Targeted Release; worldwide rollout planned from early January to early February 2027
- **More info:** [Introducing organization-wide page templates in SharePoint](https://techcommunity.microsoft.com/blog/spblog/introducing-organization-wide-page-templates-in-sharepoint-create-once-reuse-acr/4580471)

Organizations can publish approved page templates that authors can use on any site in the tenant. Brand Center site editors save a page as an organization page template in the SharePoint site linked to Brand Center and publish it; authors then find it under "From your organization" in the templates gallery. Updating a template does not change pages already created from it.

### Permission report for a group
- **Status:** Rolling out
- **Last change:** 2026-11-12, roadmap status changed to rolling out, date moved from June to November 2026
- **More info:** [Microsoft 365 Roadmap item 561039](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=561039)

A new data access governance report in the SharePoint admin center shows every site a given group can access and the level of that access. Admins use it to find broad or vendor groups that expose sensitive content.

### Polished HTML reports by default
- **Status:** Roadmap
- **Last change:** 2026-12-10, on the Microsoft 365 Roadmap: general availability January 2027
- **More info:** [Microsoft 365 Roadmap item 583106](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=583106)

When a user asks Copilot in SharePoint to create an HTML report or dashboard from a document library or list, Copilot applies a built-in design skill for clean layouts, status colors, accessible charts and formatted numbers. If the organization or site has its own design skill or instructions, Copilot uses those instead. No admin action is needed.

### Prompt Gallery in Copilot in SharePoint
- **Status:** Roadmap
- **Last change:** 2026-12-16, added to the Microsoft 365 Roadmap (item 583101), planned for January
- **More info:** [Microsoft 365 Roadmap item 583101](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=583101)

A gallery of ready-made prompts for common SharePoint tasks, grouped into Create, Edit, Organize, Automate, Find and Analyze. Users open it from the Copilot button in SharePoint or the + button in the Copilot pane and can adapt the prompts to their needs.

### Recipient groups in eSignature
- **Status:** GA
- **Last change:** 2026-12-10, launched (Microsoft 365 Roadmap status)
- **More info:** [Microsoft 365 Roadmap item 560822](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=560822)

In eSignature for Microsoft 365, a signer slot can be assigned to a group of people, and any one of them can sign on behalf of the group. It helps senders who do not know in advance which person on a team will sign.

### Refreshed Lists experience
- **Status:** Roadmap
- **Last change:** 2026-11-25, added to the Microsoft 365 Roadmap, planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 578879](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=578879)

SharePoint Lists gets a reorganized command bar, clearer breadcrumbs for lists with folders, more visible view selection and creation, filter pills that show active filters and consolidated view customization. The goal is to make everyday list tasks easier to find.

### Restrict collaboration by agentic users
- **Status:** Roadmap
- **Last change:** 2026-11-17, announced at Ignite 2026, public preview expected in December 2026
- **More info:** [Microsoft 365 Copilot and AI Agent readiness and resiliency with SharePoint Content Governance](https://techcommunity.microsoft.com/blog/spblog/microsoft-365-copilot-and-ai-agent-readiness-and-resiliency-with-sharepoint-cont/4573034)

A setting that limits Agentic Users to sharing sites and content only with their manager. AI admins turn it on when they onboard an agent template in the Agent 365 portal, and SharePoint admins manage it under Agent Governance in the SharePoint admin center settings.

### SharePoint Admin Agent
- **Status:** GA
- **Last change:** 2026-12-22, Governance Hub for site owners planned for general availability in January 2027 (Microsoft 365 Roadmap item 560541); 2026-12-09, Content Governance Hub for admins generally available (announced 2026-12-08), Governance Hub for site owners still in public preview; 2026-11-22, Content Governance Hub expected GA in December 2026
- **More info:** [SharePoint Admin Agent overview](https://learn.microsoft.com/en-us/sharepoint/content-governance-agent)

An AI agent for SharePoint admins that answers natural-language questions about the tenant, such as oversharing, storage, inactive sites and agent access, and suggests remediation steps. Admins open it in the Copilot app, in Teams or through Copilot in the SharePoint admin center. A Content Governance Hub on the Home tab of the SharePoint admin center brings SharePoint Advanced Management reports, agent recommendations and admin actions together; admins can dry-run an action and review its projected impact before approving it, and each action is traced to the admin who authorized it. The hub is generally available since December 2026. A Governance Hub for site owners, in public preview, shows owners their pending governance reviews. Needs SharePoint Advanced Management and the SharePoint Advanced Management Administrator role.

### SharePoint context enhancements in Work IQ
- **Status:** Preview
- **Last change:** 2026-12-01, rolled out to public preview in November 2026
- **More info:** [What's New in Microsoft Copilot | November 2026](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--november-2026/4576395)

Custom agents get deeper understanding of SharePoint documents through Work IQ, including Markdown content, images and thumbnails, summaries and semantic lookup within files. Makers use it to give agents better context to complete tasks.

### SharePoint extra storage pay-as-you-go
- **Status:** Rolling out
- **Last change:** 2026-12-24, Microsoft 365 Roadmap item 506743 changed to rolling out, general availability January 2027; 2026-11-17, public preview, GA planned for January 2027
- **More info:** [Add more SharePoint and OneDrive storage to your Microsoft 365 subscription](https://learn.microsoft.com/en-us/microsoft-365/commerce/add-storage-space?view=o365-worldwide)

A pay-as-you-go meter for SharePoint storage beyond the tenant quota, billed at USD 0.20 per GB per month. Admins pay for what they use instead of buying fixed storage add-ons, and set it up with a billing policy in the Microsoft 365 admin center. While it is on, the usual quota warnings stop, so a budget alert is useful. Not available for Education or GCC during the preview.

### SharePoint Knowledge Base
- **Status:** Preview
- **Last change:** 2026-12-30, public preview planned for February to March 2027 and general availability for May 2027 (Message Center post MC1610559); in preview for Frontier organizations
- **More info:** [Plan and set up SharePoint Knowledge Base (preview)](https://learn.microsoft.com/en-us/sharepoint/sharepoint-knowledge-base)

A knowledge base is a library of linked Markdown pages on a SharePoint site that brings together guidance, decisions and procedures from files, emails and meetings. Users create and edit pages by hand, import Markdown files, a Confluence space or classic wiki pages, or let Copilot in SharePoint or Autopilot build and update them. Work by an agent needs a Microsoft 365 Copilot license and Copilot Credits, and during the preview users must be in the Frontier program and enabled for usage-based billing. Pages use the permissions of the site, not those of their sources, and do not carry sensitivity labels.

### SharePoint list agent
- **Status:** Rolling out
- **Last change:** 2026-11-05, 2026-11-04, create Microsoft Lists from natural-language prompts
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

The list agent creates a Microsoft List from a natural-language prompt and generates the list schema and setup. End users use it on the web instead of building columns by hand.

### SharePoint mobile app redesign
- **Status:** Rolling out
- **Last change:** 2026-12-31, Android rollout now expected to complete by end of January 2027 (was end of November 2026); available on iOS (MC1480870)
- **More info:** [About SharePoint mobile app](https://support.microsoft.com/en-us/sharepoint/get-started-with-sharepoint/about-sharepoint-mobile-app)

The SharePoint app for iOS and Android opens on a redesigned home that brings together relevant files, sites, people and news. End users browse sites, preview files in the app, read news with an unread filter and can use dark mode. Following is now called Favorites, and Save for later for news is also replaced by Favorites. No admin action is needed.

### SharePoint tools in Work IQ
- **Status:** Preview
- **Last change:** 2026-12-05, Microsoft 365 Roadmap item 570156 dated: general availability February 2027; 2026-11-19, public preview, highlighted at Ignite 2026
- **More info:** [SharePoint Tools for Work IQ](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/sharepoint-iq)

Gives Copilot and agents more than 60 SharePoint operations, such as working with lists and libraries, organizing files, approvals, version history and knowledge bases. Developers and makers use them through the Work IQ MCP interface with the WorkIQ.Read or WorkIQ.Act permission, and admins must enable Work IQ. Users' own SharePoint permissions and tenant policies still apply. Usage is billed in Copilot Credits.

### Single-page app model for SharePoint sites
- **Status:** Roadmap
- **Last change:** 2026-11-24, preview planned in SPFx 1.25 (December 2026 to January 2027), general availability planned in SPFx 1.26
- **More info:** [SharePoint Framework roadmap](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/roadmap)

A new SharePoint Framework model in which an SPFx solution controls a site's full welcome page as a single-page application, instead of only a section of a SharePoint page. The site keeps its libraries, lists, permissions and other features. Intended for developers who build custom site experiences; Microsoft says the solutions can also be exposed in Teams and Copilot.

### Skills in Copilot in SharePoint
- **Status:** GA
- **Last change:** 2026-12-11, Microsoft 365 Roadmap status Launched (December 2026); 2026-12-07, Microsoft 365 Roadmap item 567668 planned for December 2026, documentation published
- **More info:** [Extend Copilot in SharePoint with skills](https://learn.microsoft.com/en-us/sharepoint/copilot-in-sharepoint-skills)

Users ask Copilot in SharePoint to turn a repeatable multistep workflow into a skill that it can reuse in later prompts. A personal skill is stored in the user's OneDrive and works across sites; a site skill is stored in the site's Agent Assets library and is managed by site owners under Settings, Site skills. Users need Edit permission to create a skill and View permission to run one, and skills never expand a user's permissions.

### Structured document generation
- **Status:** GA
- **Last change:** 2026-12-07, highlighted in the December 2026 Copilot in SharePoint update with collection forms and PDF output; roadmap item 545896 launched in October 2026
- **More info:** [Generate structured documents in a SharePoint document library](https://learn.microsoft.com/en-us/sharepoint/copilot-in-sharepoint-structured-document-generation)

Content managers turn a Word template in a SharePoint library into a form; Copilot suggests the fields and conditional sections. Anyone with the form link fills it in, and SharePoint creates a new Word or PDF document from the template with a unique reference number and the values stored as library metadata. Creating forms requires a Microsoft 365 Copilot license and Edit permission on the library. Power Automate triggers and actions for these forms are in preview.

### Tenant-wide version trimming
- **Status:** Preview
- **Last change:** 2026-11-17, public preview announced at Ignite 2026
- **More info:** [Microsoft 365 Copilot and AI Agent readiness and resiliency with SharePoint Content Governance](https://techcommunity.microsoft.com/blog/spblog/microsoft-365-copilot-and-ai-agent-readiness-and-resiliency-with-sharepoint-cont/4573034)

Admins can trim old file versions across the whole tenant to free storage, with a what-if analysis that shows the effect before anything is deleted. Available first through PowerShell, with SharePoint Admin Agent support to follow.

## Retired / replaced

| Feature | Date | Successor | More info |
|---|---|---|---|
| SharePoint one-time passcode (SPO OTP) authentication | 2026-10 | Microsoft Entra B2B for external sharing | [SharePoint and OneDrive integration with Microsoft Entra B2B](https://learn.microsoft.com/en-us/sharepoint/sharepoint-azureb2b-integration) |
