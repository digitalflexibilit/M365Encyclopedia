# Admin and governance

Last updated: 2027-01-02

## Current features

### Action center for agents
- **Status:** Roadmap
- **Last change:** 2026-11-17, announced at Ignite 2026, preview planned for December 2026
- **More info:** [What's new in Microsoft Agent 365: Ignite 2026](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)

A place in the Microsoft 365 admin center that lists governance tasks, such as inactive or ownerless agents, so admins can review and clean them up.

### Adaptive scope lifecycle status control
- **Status:** Roadmap
- **Last change:** 2026-12-10, on the Microsoft 365 Roadmap: preview December 2026, general availability January 2027
- **More info:** [Microsoft 365 Roadmap item 568785](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=568785)

Purview admins get explicit control over whether adaptive scopes evaluate the lifecycle state of recipients and site owners, so policy targeting and scope membership match organizational requirements.

### Administrative units for Copilot and Cowork DLP
- **Status:** GA
- **Last change:** 2026-12-11, Microsoft 365 Roadmap status Launched (November 2026)
- **More info:** [Microsoft 365 Roadmap item 575287](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=575287)

Purview DLP policies for Microsoft 365 Copilot, Copilot Chat and Cowork can be scoped to administrative units. Regional or departmental admins manage the Copilot DLP policies for their own unit without tenant-wide permissions. Existing tenant-wide policies keep applying, and using administrative units is optional.

### Agent 365 Business Analytics
- **Status:** GA
- **Last change:** 2026-12-05, roadmap item 577548 marked as launched, general availability December 2026; 2026-11-25, Interactive Insights (natural-language questions with summaries and charts) added to the Microsoft 365 Roadmap (item 577181): preview November 2026, general availability March 2027; general availability of the app planned for December 2026 (item 577548); 2026-11-17, rolling out in the Frontier program
- **More info:** [How to use the Agent 365 Business Analytics Overview page (Frontier)](https://learn.microsoft.com/en-us/a365-business-analytics/overview)

An app that connects AI spend, usage and value across Microsoft and non-Microsoft AI services, with cost forecasts, budget tracking and top cost drivers. Business leaders and IT see metrics such as success rate, satisfaction and estimated assisted hours. Interactive Insights lets users ask questions in natural language about AI adoption, engagement and consumption and get summaries, charts and reports. Insights for Microsoft services need at least one Microsoft 365 Copilot license in the tenant, and insights for non-Microsoft services need Agent 365 or Microsoft 365 E7.

### Agent 365 usage insights for Microsoft agents
- **Status:** GA
- **Last change:** 2026-11-17, generally available without an Agent 365 license
- **More info:** [What's new in Microsoft Agent 365: Ignite 2026](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)

Admins see agent overview, active users and usage metrics for Microsoft-built and Microsoft-platform agents in the Microsoft 365 admin center with a qualifying Microsoft 365 subscription. Insights for non-Microsoft agents and advanced governance and security still need Agent 365 or Microsoft 365 E7.

### Agent Rewind
- **Status:** Preview
- **Last change:** 2026-11-17, private preview announced at Ignite 2026
- **More info:** [Microsoft 365 Copilot and AI Agent readiness and resiliency with SharePoint Content Governance](https://techcommunity.microsoft.com/blog/spblog/microsoft-365-copilot-and-ai-agent-readiness-and-resiliency-with-sharepoint-cont/4573034)

Lets admins roll Microsoft 365 resources back to a chosen point in time after harmful changes by an agent or attacker, with suggested timestamps. It comes with anomaly detection for ransomware or mass deletion and restores the most recently active content first. Part of Microsoft 365 Backup.

### Agent use case classification
- **Status:** Preview
- **Last change:** 2026-11-17, announced at Ignite 2026, Frontier preview
- **More info:** [Understand use case classification in Microsoft Cowork and Agent 365 (Frontier)](https://learn.microsoft.com/microsoft-agent-365/admin/business-use-case-for-agents)

Classifies agent sessions and Cowork activity against a built-in taxonomy of use cases and shows the result in Agent Map, the Registry and an agent's Activity tab. Admins use it to see what agents do, find agents doing similar work and link AI costs to use cases. It is on by default, can be turned off, and needs a Frontier tenant with at least 50 Copilot licenses.

### Agent value metrics in the Microsoft 365 admin center
- **Status:** Roadmap
- **Last change:** 2026-12-16, added to the Microsoft 365 Roadmap, preview February 2027, general availability April 2027
- **More info:** [Microsoft 365 Roadmap item 583100](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=583100)

Admins will see AI value and task completion rate metrics for agents in the agent registry and on a new Cost tab in agent details. It lets them compare what an agent costs with the work it completes. Part of Microsoft Agent 365.

### Agents usage report
- **Status:** Rolling out
- **Last change:** 2026-11-05, 2026-11-04, new report in the Microsoft 365 admin center
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

Shows active agent users and agents for Microsoft 365 Copilot and Copilot Chat, split by licensed and unlicensed users and publisher type, with per-user, per-agent and user-agent detail. Admins use it to track agent adoption.

### Annual local currency price update
- **Status:** GA
- **Last change:** 2027-01-01, new prices in effect for AUD, CNY, INR, NOK and NZD
- **More info:** [November 2026 announcements - Partner Center announcements](https://learn.microsoft.com/en-us/partner-center/announcements/2026-november#annual-currency-adjustments-to-microsoft-commercial-cloud-pricing)

Microsoft reviews the local currency prices of its commercial cloud services once a year, effective each January. For 2027 the changes are INR +15.7%, NZD +10%, AUD -4%, NOK -5.9% and CNY up to -8.5%. The Japanese yen keeps a separate review each April. Relevant for admins and buyers who plan budgets in these currencies.

### Attack simulation training reports and names
- **Status:** Roadmap
- **Last change:** 2026-12-30, rollout planned from mid-January to mid-February 2027 (Message Center post MC1610557)
- **More info:** [Reports for Attack simulation training](https://learn.microsoft.com/en-us/defender-office-365/attack-simulation-training-insights)

Reports for individual simulations in Microsoft Defender for Office 365 will show compromise and reporting rates for all targeted users and for users who received the simulation email. New simulations created by an automation get the automation name at the start of their name. Admins do not need to configure anything, but should check scripts, filters and reports that match on simulation names.

### Attack surface graph for AI agents in Microsoft Defender
- **Status:** Preview
- **Last change:** 2026-12-22, public preview announced on 2026-12-15
- **More info:** [AI agents are your new insiders. You can now see what they can reach.](https://techcommunity.microsoft.com/blog/microsoft-security-blog/ai-agents-are-your-new-insiders-you-can-now-see-what-they-can-reach-/4581144)

Shows security teams which identities, tools, knowledge sources and other agents an AI agent is connected to, so they can see the possible impact if the agent is compromised. It is on the agent page in the Microsoft Defender portal under Assets, AI agents. Available to Agent 365 customers.

### Authoritative content management for Copilot Search
- **Status:** Rolling out
- **Last change:** 2026-11-05, 2026-11-04, designate up to 100 authoritative SharePoint sites
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

Admins designate up to 100 SharePoint sites as authoritative under Copilot, Search, Authoritative content, with bulk import and export. Before this there was no central management for these sources.

### Auto-claim Power Apps Premium licenses for Copilot Managed Runtime
- **Status:** Roadmap
- **Last change:** 2026-12-18, added to the Microsoft 365 Roadmap, planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 583236](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=583236)

In tenants with an auto-claim policy for Power Apps Premium, the policy will also assign a license when an unlicensed user launches an app on Copilot Managed Runtime. Users covered by a Copilot Managed Runtime spending policy are not assigned a license and keep consuming Copilot Credits, unless admins turn on a setting to assign available licenses to them too.

### Auto-expanding archive up to 3 TB
- **Status:** GA
- **Last change:** 2026-11-27, listed as launched on the Microsoft 365 Roadmap
- **More info:** [Enable auto-expanding archiving](https://learn.microsoft.com/purview/enable-autoexpanding-archiving)

Exchange Online auto-expanding archive mailboxes can grow beyond the former 1.5 TB limit to 3 TB, so archives no longer stop accepting content at 1.5 TB. It applies to mailboxes with eligible E5-level licenses such as Microsoft 365 E5, Office 365 E5 or Microsoft 365 Purview Suite. No extra configuration or per-GB charge is needed if auto-expanding archiving is already on; other licenses keep the 1.5 TB limit.

### Auto-labeling coverage report
- **Status:** Rolling out
- **Last change:** 2026-11-27, rolling out according to the Microsoft 365 Roadmap (item 572677)
- **More info:** [Automatically apply a sensitivity label to Microsoft 365 data](https://learn.microsoft.com/purview/apply-sensitivity-label-automatically)

For each enforced auto-labeling policy that covers SharePoint or OneDrive, admins can view which files were labeled, are pending or are not labeled, and whether those files were found in the latest simulation run. It helps admins follow enforcement progress against the simulation. The report is available for 30 days after a simulation run.

### Auto-labeling for legacy Office files
- **Status:** GA
- **Last change:** 2026-12-11, Microsoft 365 Roadmap item 574363 status Launched (December 2026); 2026-12-09, a second roadmap item (578872) lists general availability for January 2027; 2026-11-27, on the Microsoft 365 Roadmap (item 574363), planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 578872](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=578872)

Microsoft Purview server-side auto-labeling will also evaluate and label legacy Office formats (.doc, .xls and .ppt) in SharePoint and OneDrive. Admins configure it in existing auto-labeling policies.

### Auto-labeling scalability improvements
- **Status:** GA
- **Last change:** 2026-11-19, announced as generally available at Ignite 2026
- **More info:** [Secure the data that fuels AI with Microsoft Purview](https://techcommunity.microsoft.com/blog/microsoft-security-blog/secure-the-data-that-fuels-ai-with-microsoft-purview/4573266)

Microsoft Purview auto-labeling can now label up to 500,000 SharePoint and OneDrive files per tenant per day, up from 100,000, and simulation preview covers up to 20 million items. Admins can target sites by attribute with no cap on matching sites.

### Automatic attack disruption for agentic attacks
- **Status:** Preview
- **Last change:** 2026-12-30, can disable a compromised application and isolate servers
- **More info:** [Automatic attack disruption in Microsoft Defender](https://learn.microsoft.com/en-us/defender-xdr/automatic-attack-disruption#app-compromise)

When Microsoft Defender determines that an attack uses an agentic offensive framework, it can automatically disable the service principal of a compromised application in Microsoft Entra ID. It can also isolate servers, while automatic isolation otherwise covers only end-user workstations. Isolation ends after a defined time, and security teams can release a device earlier.

### Automatic attack disruption outcomes in advanced hunting
- **Status:** Preview
- **Last change:** 2026-12-24, DisruptionAndResponseEvents table records the outcome of each action request
- **More info:** [DisruptionAndResponseEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-disruptionandresponseevents-table)

Security teams can query in Microsoft Defender advanced hunting whether each automatic attack disruption action, such as containing a device or disabling a user, succeeded, failed or was skipped. The records link to the alert that triggered the action. A succeeded request means the action was started, not that the policy was applied on every device.

### Baseline Security Mode 2026
- **Status:** GA
- **Last change:** 2026-11-17, generally available with phased rollout, adds Intune, Purview and Dynamics 365
- **More info:** [Announcing Microsoft Baseline security mode 2026 general availability](https://techcommunity.microsoft.com/blog/microsoft_365blog/ignite%E2%80%9926-spotlight-announcing-microsoft-baseline-security-mode-2026-general-ava/4572694)

A set of Microsoft-recommended security settings that a Global Administrator applies or simulates from Microsoft 365 admin center > Org settings > Security & privacy > Baseline security mode. The 2026 version adds controls such as making external users wait in the Teams lobby, blocking guests from eDiscovery roles and requiring MFA for guests. Azure and Windows settings are in private preview.

### Block high-risk service principals policy in Microsoft Entra
- **Status:** Rolling out
- **Last change:** 2026-12-23, Microsoft-managed policy being created in eligible tenants in report-only mode; switches on from the week of January 21, 2027 if left unchanged
- **More info:** [Microsoft-managed Conditional Access policies](https://learn.microsoft.com/en-us/entra/identity/conditional-access/managed-policies)

A Microsoft-managed Conditional Access policy that blocks token requests from single-tenant service principals that Microsoft Entra ID Protection rates as high risk. It protects against compromised app credentials, but can interrupt apps and automated processes. Admins review the Report-only tab in the service principal sign-in logs, add exclusions, and can turn the policy on or off themselves before Microsoft enables it.

### Branded footer in the Microsoft Copilot app
- **Status:** GA
- **Last change:** 2026-12-16, listed in the December 15, 2026 Copilot release notes
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

Admins can show the organization logo from the Microsoft 365 admin center theme settings in the footer of the Copilot app Chat screen, with the label "Approved by". Users can then see that they are using the AI tool their organization approved.

### Browser-native XSLT in Microsoft Edge
- **Status:** Retiring
- **Last change:** 2026-12-10, off by default in the Stable channel from Edge 159
- **More info:** [Microsoft Edge release notes for Stable Channel](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnote-stable-channel)

XSLT lets web pages transform XML in the browser, and older business apps still depend on it. According to Message Center post MC1592704, legacy Power Apps features such as legacy Advanced Find and the report viewer can appear blank or incomplete without it. Admins can temporarily turn it back on with the XSLTEnabled policy, which is planned to stop working in Edge 176, and should move users to the modern experiences.

### Certificate-based authentication for the RMS connector
- **Status:** Roadmap
- **Last change:** 2026-12-10, on the Microsoft 365 Roadmap: preview December 2026, general availability February 2027
- **More info:** [Microsoft 365 Roadmap item 564617](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=564617)

The Microsoft Rights Management (RMS) connector moves from a shared secret to certificate-based authentication. Admins register their own Microsoft Entra app and certificate and configure it per workload (connector, Exchange, SharePoint, FCI) with a new PowerShell module. Setup no longer creates a service principal or secret for the customer, so admins should plan the app registration before installing or upgrading.

### Claude models enabled by default in the EU, EFTA and UK
- **Status:** GA
- **Last change:** 2026-12-23, Microsoft Learn confirms the change took effect on December 9, 2026; 2026-12-05, change takes effect on December 9, 2026; the "All users for Microsoft 365 apps only" option is removed
- **More info:** [Enable Claude models only for Copilot experiences in Microsoft 365 apps](https://learn.microsoft.com/en-us/copilot/implement/copilot-anthropic-apps)

Since December 9, 2026, Claude models from Anthropic are on for all users in eligible tenants that had not chosen an option for Anthropic under AI providers operating as Microsoft subprocessors, and in tenants that had limited Claude to Copilot in Word, Excel and PowerPoint. Tenants that had made another choice, including No users, keep it. The remaining options are All users, No users, and Specific users and groups. Admins with the AI Administrator or Global Administrator role can change the setting in the Microsoft 365 admin center under Copilot > Settings.

### Claude models in the EU Data Boundary
- **Status:** GA
- **Last change:** 2026-12-27, documentation explains how the EU hosting choice applies per user in Copilot Cowork; 2026-12-23, available to eligible customers since December 9, 2026, for Claude Opus 5.5 and Claude Sonnet 5.5 only; 2026-11-05, announced: processing moves into the EU Data Boundary by the end of 2026
- **More info:** [Claude models from Anthropic in Microsoft Online Services](https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor)

Eligible EU Data Boundary customers can use Claude Opus 5.5 and Claude Sonnet 5.5 with processing inside the EU Data Boundary. Other Claude models are not covered. In the Microsoft 365 admin center, admins choose between "Models hosted within the EU" and "Models hosted within and outside the EU"; tenants that enabled Claude before December 9, 2026 are set to the second option until an admin changes it. In Copilot Cowork, "Models hosted within the EU" applies only to users served from Europe, based on the location set on their account; those users cannot select Claude models hosted outside the EU, such as Opus 5.6 and Sonnet 5.6. With flex routing on, processing can still leave the EU at peak demand, so admins who want all processing inside the boundary also turn off flex routing.

### Clipchamp usage report
- **Status:** Preview
- **Last change:** 2026-12-23, preview rolling out from late December 2026, documented on Microsoft Learn on 2026-12-21
- **More info:** [Microsoft Clipchamp usage report](https://learn.microsoft.com/en-us/microsoft-365/admin/activity-reports/clipchamp-activity)

A report under Reports > Usage in the Microsoft 365 admin center that shows how many people use the Clipchamp editor and player, with a daily trend and activity per user. Admins can view 7, 28, 90 or 180 days and export the data to a .csv file.

### Cloud Update scheduling improvements
- **Status:** Roadmap
- **Last change:** 2026-12-10, on the Microsoft 365 Roadmap: preview February 2027, general availability March 2027
- **More info:** [Microsoft 365 Roadmap item 582983](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582983)

Cloud Update for Microsoft 365 Apps sends each device its update schedule in advance, so updates start on the scheduled date. Admins see update eligibility for all devices in the Microsoft 365 Apps admin center, can set or remove throttling, and schedules and exclusion windows follow each device's local time.

### Compliant web search for Microsoft Copilot
- **Status:** Roadmap
- **Last change:** 2026-12-08, announced: commercial cloud planned for the first quarter of 2027, GCC and GCC High for the second quarter of 2027
- **More info:** [Secure and govern Microsoft Copilot and Cowork: Ignite 2026 updates](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/secure-and-govern-microsoft-copilot-and-cowork-ignite-2026-updates/4580096)

An option for regulated and government customers in which Copilot's web grounding comes only from a curated, compliant web index, with no logging of query data and in-region handling of queries. Admins turn it on for the tenant.

### Connected platforms for third-party agents in Agent 365
- **Status:** Preview
- **Last change:** 2026-12-17, Entra Agent ID support for connected agents on 11 third-party platforms rolling out through December 2026, guided setup in preview
- **More info:** [How Microsoft Agent 365 brings third-party agents into view](https://techcommunity.microsoft.com/blog/agent-365-blog/how-microsoft-agent-365-brings-third-party-agents-into-view/4583016)

Admins connect third-party agent platforms to Agent 365 under Add connection in the Microsoft 365 admin center, and a panel shows what each connection supports before access is granted. Connected agents from Salesforce Agentforce, Amazon AgentCore, Google Vertex AI, Databricks, Snowflake, Anthropic Claude Managed Agents, OpenAI, Oracle, SAP, ServiceNow and UiPath get a Microsoft Entra Agent ID. Where supported, one organization-level connection covers several accounts and uses workload identity federation instead of stored secrets.

### Consent for recurring classification in Purview
- **Status:** Roadmap
- **Last change:** 2026-12-04, added to the Microsoft 365 Roadmap: preview December 2026, general availability January 2027
- **More info:** [Microsoft 365 Roadmap item 582702](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582702)

Recurring classification keeps the classification of existing content up to date as data and context change. A new consent page in Microsoft Purview Information Protection lets admins grant the consent that recurring classification needs.

### Copilot Chat fair use limits for unlicensed users
- **Status:** Rolling out
- **Last change:** 2026-11-09, rollout to organizations with more than 2,000 seats; 2026-11-02, rollout to organizations with 2,000 or fewer seats
- **More info:** [Limits for features in Microsoft Copilot Chat](https://support.microsoft.com/microsoft-365-copilot/standard-versus-priority-access-to-features-in-microsoft-365-copilot-chat)

Users without a Microsoft 365 Copilot license get fair use limits on more Copilot Chat features, not only image generation. When a user hits a limit, Copilot shows when the feature is available again and can offer to request a Microsoft 365 Copilot license from the admin. Admins cannot view or change the limits, and Microsoft does not publish the numbers. Copilot Chat stays included in Microsoft 365 subscriptions.

### Copilot connector rule editing
- **Status:** Rolling out
- **Last change:** 2026-10-06, query string and user identity mapping rules can be edited after creation
- **More info:** [Release Notes for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes)

Admins can edit the query string and user identity mapping rules of a Copilot connector under Settings, Search & intelligence, Data sources in the Microsoft 365 admin center. Before, this needed a support ticket.

### Copilot connectors usage report
- **Status:** GA
- **Last change:** 2026-12-18, Microsoft 365 Roadmap item marked as launched (November 2026)
- **More info:** [Microsoft 365 Roadmap item 519571](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=519571)

A usage report in the Microsoft 365 admin center shows how Copilot connectors are used in Microsoft 365 Copilot: overall connector activity, connector-powered responses over time and user-level adoption. Admins use it to monitor adoption and find usage patterns.

### Copilot Credit Capacity Pack price change
- **Status:** GA
- **Last change:** 2027-01-01, in effect; announced 2026-12-16
- **More info:** [December 2026 announcements - Partner Center announcements](https://learn.microsoft.com/partner-center/announcements/2026-december)

From 1 January 2027 the standard list price of a Copilot Credit Capacity Pack (25,000 Copilot Credits per tenant per month) rises from $200 to $250, Education and nonprofit discounts end for new purchases and renewals, and the CSP partner margin is removed. Copilot Credit, Agent and GitHub Pre-Purchase Plans can no longer be bought or renewed through MCA-E, direct online or CSP, and Enterprise Agreements lose built-in tiered volume discounts. Existing purchases and commitments keep their terms. Relevant for admins and buyers who plan Copilot Credit consumption.

### Copilot Credits cost management
- **Status:** GA
- **Last change:** 2026-11-17, expanded as Agent 365 Cost Management (preview) with model access controls and delegated budgets
- **More info:** [Understand usage-based billing and cost management for Copilot Credits](https://learn.microsoft.com/en-us/microsoft-365/copilot/usage-based-billing-overview-copilot-credits)

Admins configure spending policies, set user and organization limits, route credit requests and review consumption by user, group, agent and service. Covers Cowork, Code, Copilot Managed Runtime, Work IQ API and more. Agent 365 Cost Management, in preview, adds limits at resource level, model access controls that reserve premium models for chosen teams, delegated budget management for business leaders, and export to Fabric for chargeback.

### Copilot Studio credits reporting API
- **Status:** Preview
- **Last change:** 2026-11-25, added to the Microsoft 365 Roadmap: preview November 2026, general availability January 2027
- **More info:** [Microsoft 365 Roadmap item 579968](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579968)

A Power Platform API that gives admins Copilot Credit usage from Copilot Studio by resource, environment, user and feature, beyond the reports in the Power Platform admin center. It can be combined with Power Platform API credit allocations to monitor and optimize consumption.

### Copilot Studio spending policies in the Microsoft 365 admin center
- **Status:** Rolling out
- **Last change:** 2026-12-10, highlighted in the Copilot Studio blog; organizations opt in by creating a resource-based spending policy
- **More info:** [Manage Copilot Studio costs in the Microsoft 365 admin center](https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-manage-copilot-studio-costs)

Admins manage Copilot Studio Copilot Credit spending in Copilot > Cost Management in the Microsoft 365 admin center, with resource-based policies per agent or per environment, monthly and per-agent limits, alerts and a billing method. For covered environments the policy replaces Power Platform admin center capacity allocations and linked billing plans; other environments keep their Power Platform settings. AI Builder credits are not covered.

### Copilot welcome emails
- **Status:** Roadmap
- **Last change:** 2026-12-02, opt-out during license assignment is removed in early January 2027 (Message Center post MC1575964)
- **More info:** [Welcome users, create organizational messages, and enable feedback for Microsoft Copilot](https://learn.microsoft.com/en-us/copilot/adopt/enable-users)

Users who get a Microsoft 365 Copilot license receive up to two emails that introduce the Copilot features in their license. Admins who assign licenses in the Microsoft 365 admin center can no longer skip these emails from early January 2027. Later emails are sent only when both the organization and the user have opted in to promotional email.

### Cowork local browser use controls
- **Status:** GA
- **Last change:** 2026-12-14, December 2026 Cowork update adds admin controls for local browser actions, including per-site allow and block lists
- **More info:** [Manage local browser use for Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/cowork-manage-local-browser)

Admins decide who can let Copilot Cowork act in Microsoft Edge on their device and which websites it can use. In the Microsoft 365 admin center (Copilot, Cowork, Settings) they turn local browser use on for all users or for selected users and groups. The Edge policy CopilotCoworkToolActionsEnabled (Edge 152 and later) locks the user's browser preference on or off, and CopilotBrowserUseAllowList and CopilotBrowserUseBlockList (Edge 158 and later) limit the URLs, configurable under Settings, Microsoft Edge in the admin center. A configured but empty allow list blocks browser use on all websites.

### Cross-tenant orchestrated migration
- **Status:** Roadmap
- **Last change:** 2026-11-14, added to the Microsoft 365 Roadmap, planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 576273](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=576273)

From the Microsoft 365 admin center, admins can move data from one Microsoft 365 tenant to another. User data migration covers mailboxes, OneDrive, Teams chats and meetings. Shared data migration covers Microsoft 365 Groups, SharePoint sites, group mailboxes, and teams and channels.

### CSP offers for Copilot and Microsoft 365
- **Status:** GA
- **Last change:** 2026-12-17, nonprofit Copilot promotions extended through 2027-06-30; 2026-12-16, new and extended offers for Copilot Business, Microsoft 365 E3 and E7
- **More info:** [December 2026 announcements - Partner Center announcements](https://learn.microsoft.com/en-us/partner-center/announcements/2026-december#grow-ai-activation-and-microsoft-365-core-with-new-and-extended-cloud-solution-provider-csp-offers)

Time-limited promotions that customers get through Cloud Solution Provider partners. Copilot Business is up to 15% off through 30 June 2027, and eligible nonprofits can combine Copilot promotions of 15%, 20% or 30% with their 15% nonprofit offer until the same date. A one-year 15% offer on at least 100 new Microsoft 365 E3 licenses, for customers with 25 or fewer E3, E5 or E7 licenses, runs from 1 January to 30 June 2027 and replaces the 20% offer. New subscriptions with at least 300 new E7 licenses can get USD 7,500 in Copilot Credits for six months, through 31 March 2027.

### Custom MCP connectors
- **Status:** Rolling out
- **Last change:** 2026-10-27, listed in Copilot release notes (Roadmap ID 501585)
- **More info:** [Set up custom federated connectors](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/set-up-custom-federated-connectors)

Admins create a connector to their own Model Context Protocol (MCP) server in the Microsoft 365 admin center (Copilot, Connectors) and deploy it across the organization. Microsoft 365 Copilot can then read and act on internal data with user-scoped sign-in. Needs the Global Administrator or AI Administrator role.

### Custom Message Trace retention in Exchange Online
- **Status:** Roadmap
- **Last change:** 2026-12-22, general availability moved from December 30, 2026 to January 8, 2027
- **More info:** [Announcing general availability of customized Message Trace retention in Exchange Online](https://techcommunity.microsoft.com/blog/exchange/announcing-general-availability-of-customized-message-trace-retention-in-exchang/4581133)

Exchange admins will be able to shorten how long Message Trace records are kept for the whole tenant, from the default 90 days to 21 or 7 days, with Set-MessageTraceRetentionConfiguration in PowerShell. It is meant for organizations with a legal or compliance requirement. An accepted change cannot be undone and the setting is locked for 365 days. Mailbox content, Purview retention policies and holds are not affected.

### Default library labels for existing files
- **Status:** Rolling out
- **Last change:** 2026-12-12, Microsoft 365 Roadmap item 575283 moved to rolling out, December 2026; 2026-11-19, public preview announced at Ignite 2026
- **More info:** [Secure the data that fuels AI with Microsoft Purview](https://techcommunity.microsoft.com/blog/microsoft-security-blog/secure-the-data-that-fuels-ai-with-microsoft-purview/4573266)

Extends a SharePoint document library's default sensitivity label to files already in the library, without anyone opening or editing them. Compliance admins use it to protect data at rest.

### DLP alert tagging and auto-resolution rules
- **Status:** Roadmap
- **Last change:** 2026-12-22, preview planned for January 2027, general availability for March 2027
- **More info:** [Microsoft 365 Roadmap item 568371](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=568371)

Compliance admins define rules that Microsoft Purview Data Loss Prevention applies to every new alert. A rule can resolve predictable alerts automatically, for example low-severity alerts for mail to trusted partners, or tag alerts so the right team can find them.

### DLP for Copilot Cowork
- **Status:** GA
- **Last change:** 2026-12-27, preview of file checks planned from mid-January to early February 2027, general availability early March 2027, with action needed for existing sensitivity label rules (Message Center post MC1606436); 2026-12-23, GCC High added to the Microsoft 365 Roadmap (item 583635), planned for January 2027; 2026-12-17, general availability of file checks in Cowork prompts and web search (item 580459) moved from February to March 2027; 2026-12-12, file checks in Cowork prompts and web search added to the Microsoft 365 Roadmap (item 580459), preview January 2027, general availability February 2027; 2026-12-04, sensitive information type condition for Cowork grounding added to the Microsoft 365 Roadmap (item 582559), preview January 2027; 2026-11-12, roadmap status Launched, general availability October 2026
- **More info:** [Learn about using Microsoft Purview Data Loss Prevention to protect interactions with Microsoft 365 Copilot, Copilot Chat, and Cowork](https://learn.microsoft.com/purview/dlp-microsoft365-copilot-location-learn-about)

The Purview DLP policy location for Microsoft Copilot and Copilot Chat now also covers Copilot Cowork, so one policy applies to all three. Admins can stop Cowork from processing labeled files and emails, block prompts that contain sensitive information types and stop such prompts from going to web search. Blocking external email and custom policy tip links are not yet supported for Cowork. From a January 2027 preview, a "Content contains sensitive information types" condition with the "Restrict Copilot from processing content" action will also keep Cowork from grounding on files and emails already classified with those types, even when they are not labeled. From a January 2027 preview, DLP will also check files that users upload, reference or attach in Cowork prompts, including local uploads, OneDrive and SharePoint files and links, block matching files before they reach the model, and keep them out of external web search, with general availability planned for March 2027. Rules can also match files that have no sensitivity label, and admins choose to block a file completely or only keep it out of web search. Admins who block labeled files must add a sensitivity label condition with the same labels to a rule for processing prompts when the update arrives, otherwise there is a gap in protection. The sensitivity label, unlabeled and file conditions require Microsoft 365 E5. It reuses existing Copilot DLP policies and logs matches in audit and Activity Explorer. GCC High support is planned for January 2027.

### DLP for Copilot Studio agents
- **Status:** Roadmap
- **Last change:** 2026-12-05, added to the Microsoft 365 Roadmap: preview January 2027, general availability June 2027
- **More info:** [Microsoft 365 Roadmap item 582697](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582697)

Admins will be able to create Microsoft Purview DLP policies for the Agents location, scoped to specific agents built in Copilot Studio. Policies can block sensitive information in user prompts, agent responses and supported tool calls and results. Matches show up in DLP alerts and Activity Explorer.

### DLP for local AI agents on Windows
- **Status:** Roadmap
- **Last change:** 2026-11-19, public preview planned for January 2027
- **More info:** [Secure the data that fuels AI with Microsoft Purview](https://techcommunity.microsoft.com/blog/microsoft-security-blog/secure-the-data-that-fuels-ai-with-microsoft-purview/4573266)

Microsoft Purview will show the activity of local agents on Windows, such as Claude Code, GitHub CLI, the GitHub Copilot app and Claude Desktop, and DLP can block prompts and tool calls that contain sensitive information. Policies can be scoped to specific agents.

### DLP for Microsoft Foundry agents
- **Status:** Roadmap
- **Last change:** 2026-12-08, added to the Microsoft 365 Roadmap, preview planned for March 2027 and general availability for June 2027
- **More info:** [Microsoft 365 Roadmap item 582698](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582698)

Admins create a Microsoft Purview DLP policy for the Agents location, scope it to specific agents built in Microsoft Foundry, and block sensitive information in user prompts, agent responses and supported tool calls and results. Policy matches show in DLP alerts and Activity Explorer, and alerts also flow to Microsoft Defender.

### DLP for non-Microsoft connected apps in government clouds
- **Status:** Roadmap
- **Last change:** 2026-12-23, added to the Microsoft 365 Roadmap for GCC, GCC High and DoD, planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 575286](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=575286)

Purview data loss prevention and auto-labeling extend to connected non-Microsoft apps such as Google Workspace, Box, Dropbox, Salesforce, ServiceNow, AWS and Cisco Webex for US government customers. The supported conditions differ per app.

### DLP for sensitive files in Copilot grounding
- **Status:** Preview
- **Last change:** 2026-11-17, public preview planned for January 2027
- **More info:** [Secure the data that fuels AI with Microsoft Purview](https://techcommunity.microsoft.com/blog/microsoft-security-blog/secure-the-data-that-fuels-ai-with-microsoft-purview/4573266)

Purview DLP policies can stop Copilot from grounding responses on files that contain sensitive information, even when the files have no sensitivity label. Prompt protection also covers sensitive data in attachments and linked files. Used by compliance admins.

### Dynamic agent risk
- **Status:** Preview
- **Last change:** 2026-11-17, announced at Ignite 2026, preview
- **More info:** [What's new in Microsoft Agent 365: Ignite 2026](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)

Gives each agent one continuously updated risk level based on identity, access, data and activity signals. The same risk level is shown in the Microsoft 365 admin center, Defender, Entra and Purview, so admins and security teams work from one assessment.

### Edge messages about clearing browsing data on exit
- **Status:** Roadmap
- **Last change:** 2026-12-23, added to the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 583416](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=583416)

When an organization requires browsing data to be cleared on exit, Edge tells users with a warning at closing, a notice in the password save bubble and a banner on the Passwords settings page. Admins turn the messages on or off with the ClearBrowsingDataOnExitEducationEnabled policy. What gets deleted does not change.

### Edge modernized network error pages
- **Status:** Roadmap
- **Last change:** 2026-12-24, added to the Microsoft 365 Roadmap (item 583239), planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 583239](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=583239)

The built-in network error pages in Microsoft Edge get an updated look and accessibility improvements. What the pages do, offline behavior and enterprise policies stay the same, so admins do not need to change settings.

### Edge PDF viewer performance and visual update
- **Status:** Roadmap
- **Last change:** 2026-12-29, roadmap item updated, planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 516043](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=516043)

The PDF viewer in Microsoft Edge becomes more responsive and gets small visual changes that match the rest of the browser. Existing workflows for users do not change.

### Edge Protected Clipboard
- **Status:** Roadmap
- **Last change:** 2026-12-17, Microsoft 365 Roadmap item updated, planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 547828](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=547828)

Microsoft Edge for Business uses Purview DLP policies to define trusted boundaries across managed cloud apps for copy and paste. Data copied inside those boundaries stays protected, while external data can still be pasted in. Admins get granular control without blocking copy and paste entirely.

### Edge Select Password in the context menu
- **Status:** Roadmap
- **Last change:** 2026-12-29, roadmap item updated, planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 570662](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570662)

When Edge does not suggest a saved password, users can right-click a recognized username or password field and choose Select Password. No configuration is needed and existing password management policies continue to apply.

### Edge simpler downloads
- **Status:** Roadmap
- **Last change:** 2026-12-30, added to the Microsoft 365 Roadmap (item 582961), planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 582961](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582961)

Edge on Windows and macOS opens the Save As dialog directly when users are set to choose where each file is saved. A pop-up shows when a download finishes, and users can undo removing an item from the downloads list. Users can turn the start and finish pop-ups on or off separately, and existing download policies still apply.

### Edge Watermarking Protection
- **Status:** Roadmap
- **Last change:** 2026-12-17, Microsoft 365 Roadmap item updated, planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 547827](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=547827)

Microsoft Edge for Business overlays a persistent watermark on sensitive content viewed in the browser. It is meant to deter unauthorized sharing, such as screenshots, and remind users that the content is confidential. Admins configure it as part of their data protection policies.

### eDiscovery hold report
- **Status:** Preview
- **Last change:** 2026-12-11, general availability rollout paused; the Microsoft 365 Roadmap items (93268, and 93269 for US Government clouds) are marked Cancelled until Microsoft announces a new item
- **More info:** [Use the hold report (preview) in eDiscovery](https://learn.microsoft.com/purview/edisc-hold-report)

A built-in report in Microsoft Purview eDiscovery that lists all hold policies across eDiscovery cases and the mailboxes and sites they cover, with policy status and errors. eDiscovery Administrators and eDiscovery Managers open it under eDiscovery > Dashboards, filter and group it, and download it as a CSV file. It needs a subscription that includes premium eDiscovery features. The report syncs at most once every seven days.

### Endpoint DLP policy sync status within 30 minutes
- **Status:** Rolling out
- **Last change:** 2026-11-27, rolling out according to the Microsoft 365 Roadmap
- **More info:** [Microsoft 365 Roadmap item 558682](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=558682)

The Microsoft Purview portal shows the Endpoint DLP policy sync status within 30 minutes instead of up to 2 hours. Admins can confirm sooner that policy changes reached devices.

### Enhanced accuracy for built-in sensitive information types
- **Status:** Roadmap
- **Last change:** 2026-12-08, announced, rolling out from January 2027
- **More info:** [Secure and govern Microsoft Copilot and Cowork: Ignite 2026 updates](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/secure-and-govern-microsoft-copilot-and-cowork-ignite-2026-updates/4580096)

Microsoft Purview improves detection accuracy for its 400+ built-in sensitive information types, starting with the most used ones. Policies that use them, such as DLP and auto-labeling, get the better results automatically, with less manual tuning by compliance admins.

### Environment routing for Copilot Managed Runtime
- **Status:** GA
- **Last change:** 2026-11-16, listed in the October/November 2026 Power Platform feature update; documentation updated 2026-11-13
- **More info:** [Environment routing for Microsoft Copilot Managed Runtime](https://learn.microsoft.com/en-us/power-platform/admin/default-environment-routing-copilot-managed-runtime)

Environment routing for Copilot Managed Runtime is on in every tenant and admins cannot turn it off. If a tenant has no routing rules, an Everyone rule and a default environment group are created, and makers get personal managed environments without Dataverse. If routing rules already exist, only makers in the rule security groups can build apps on Copilot Managed Runtime until admins add an Everyone rule. Admins can limit app creation in the Microsoft 365 admin center under Set up app creation spaces.

### Exchange Online Admin API permissions
- **Status:** Retiring
- **Last change:** 2027-01-01, old permissions deprecated in government clouds; 2026-12-01, deprecated worldwide (Message Center post MC1540345)
- **More info:** [Authentication and authorization](https://learn.microsoft.com/en-us/exchange/reference/admin-api-authentication)

The permissions Exchange.ManageV2 and Exchange.ManageAsAppV2 for the Exchange Online Admin API v2.0 are being retired. Apps must use Exchange.AdminAPI.Manage for delegated access or Exchange.AdminAPI.ManageAsApp for app-only access, and an admin must grant consent to them. The API endpoints themselves are not retired.

### Expanded DLP enforcement in Edge for Business
- **Status:** Roadmap
- **Last change:** 2026-11-11, added to roadmap, planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 579894](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579894)

Microsoft Edge for Business extends its Data Loss Prevention enterprise connectors. Admins can enforce policy consistently on download, upload, paste and print, require a justification to bypass a block and show their own guidance to users.

### Frontier for Microsoft 365 public previews
- **Status:** Rolling out
- **Last change:** 2026-12-16, Frontier now covers eligible public previews in Teams, new Outlook for Windows, OneDrive and SharePoint (December 15, 2026 release notes)
- **More info:** [Plan for the retirement of Targeted release in Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/targeted-release-retirement)

Frontier is the admin-controlled program for early access to eligible public previews. It now covers new Outlook for Windows, OneDrive, SharePoint and Teams in addition to Copilot, managed from one enrollment setting in the Microsoft 365 admin center; existing Frontier users do not need to re-enroll. Standard release and Deferred release still control generally available features. Frontier is not available in GCC, GCC High or DoD. Targeted release retires in January 2027, and admins should move early adopters to Frontier.

### High Volume Email for external recipients
- **Status:** Roadmap
- **Last change:** 2026-11-27, on the Microsoft 365 Roadmap, planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 581778](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581778)

High Volume Email (HVE) in Exchange Online, which today only sends to internal recipients, will also deliver to external recipients such as customers and partners. It is meant for transactional messages like notifications, alerts and receipts, not marketing. Admins turn it on per HVE account with a cmdlet, throttling and suppression protect sending reputation, and billing is per external recipient.

### Information Barriers v2 upgrade
- **Status:** Roadmap
- **Last change:** 2026-12-17, Microsoft 365 Roadmap item updated: preview March 2027, general availability September 2027
- **More info:** [Microsoft 365 Roadmap item 115482](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=115482)

Information Barriers v2 supports more segments, users in multiple segments and more flexible people discoverability across Exchange, Teams, SharePoint and OneDrive. Tenants that still use Information Barriers v1 need an opt-in upgrade to get these capabilities; tenants that turn on Information Barriers later get v2 directly.

### Insider Risk Management triage summaries in Defender
- **Status:** Roadmap
- **Last change:** 2026-12-10, on the Microsoft 365 Roadmap: general availability January 2027
- **More info:** [Microsoft 365 Roadmap item 567472](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=567472)

When the Insider Risk Management triage agent is active, IRM alerts in the Microsoft Defender alert queue show the agent summary, with categorization, risk patterns and user details. Investigators can assess severity without leaving Defender and open the full investigation in the Purview portal.

### Local agents in the Microsoft 365 admin center
- **Status:** Preview
- **Last change:** 2026-11-17, announced at Ignite 2026 with Entra Agent ID for local agents and Intune controls, all in preview
- **More info:** [Local agents in Microsoft 365 admin center (Preview)](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-local)

A Local Agents page in the Microsoft 365 admin center shows developer AI tools found on managed Windows devices, such as Claude Code, GitHub Copilot CLI, Codex CLI and VS Code agent extensions, with the devices they run on. Admins can block some of them through an Intune policy. Supported local agents, starting with GitHub Copilot CLI and Claude Code, can also get their own Microsoft Entra Agent ID, and Intune can mark devices with unapproved agents as noncompliant. It needs the Frontier program, Intune enrollment and at least a Microsoft 365 E3 license.

### Low-latency Monitor alerts
- **Status:** Preview
- **Last change:** 2026-12-03, general availability planned for March 2027 on the Microsoft 365 Roadmap (item 581785); 2026-11-11, public preview in all commercial clouds by 2026-11-20
- **More info:** [Alerts in Monitor](https://learn.microsoft.com/en-us/power-platform/admin/monitoring/alerts#monitor-critical-resources-with-low-latency-alerts-preview)

Admins set an alert rule's data review period to 1 hour, so Monitor evaluates the metric every hour instead of once a day. It covers metrics for canvas, code, model-driven and Copilot Managed Runtime apps, cloud flows and agents, with a 24-hour hourly chart. Up to 10 hourly rules per admin center, and Managed Environments requirements apply.

### Maker guidelines for Copilot Studio
- **Status:** Preview
- **Last change:** 2026-11-16, public preview announced in the October/November 2026 Power Platform feature update
- **More info:** [Configure maker guidelines for Copilot Studio (preview)](https://learn.microsoft.com/en-us/power-platform/admin/maker-guidelines)

Power Platform admins can write a short message (up to 400 characters), with an optional link button and contact email, that Copilot Studio makers see in the Review pane of an agent. It points makers to internal guidance, request processes or support while they build. Admins set it per environment or environment group in the Power Platform admin center under Copilot, Settings. Available only in Managed Environments.

### Managed developer environment requirement
- **Status:** Retiring
- **Last change:** 2026-11-15, creation of unmanaged developer environments ends; suspended 2026-12-15, deleted 2027-01-15
- **More info:** [Important changes (deprecations) coming in Power Platform](https://learn.microsoft.com/en-us/power-platform/important-changes-coming)

From 15 November 2026 new developer environments must be managed, with one per user, and the Power Apps Developer Plan no longer creates one. Existing unmanaged developer environments are suspended on 15 December 2026 and deleted on 15 January 2027. Admins enable Managed Environments or move solutions, and makers export their solutions. Managed Environments use rights need a premium license.

### Microsoft 365 Backup recovery window up to 10 years
- **Status:** GA
- **Last change:** 2026-11-17, configurable recovery window generally available
- **More info:** [Create, view, and edit backup policies in Microsoft 365 Backup](https://learn.microsoft.com/en-us/microsoft-365/backup/backup-view-edit-policies?view=o365-worldwide#configure-the-backup-recovery-window)

Admins set how long Microsoft 365 Backup keeps restore points per policy: from 3 months up to 10 years for SharePoint and OneDrive, and up to 2 years for Exchange. Existing policies default to 1 year. Shortening the window deletes older restore points only after a 30-day grace period.

### Microsoft 365 Copilot add-on SKU rename
- **Status:** GA
- **Last change:** 2026-12-03, since 2026-12-01 organizations can buy Copilot without a Microsoft 365 subscription; 2026-10-16, current offers renamed with (add-on)
- **More info:** [Expanding the availability of Copilot](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/expanding-the-availability-of-copilot/4578077)

From 16 October 2026 the Copilot offers that need a base subscription carry (add-on) in the name. From 1 December 2026 new Copilot and Copilot Business offers can be bought without a base subscription, at the same price. The standalone offer includes Chat, Copilot Cowork, Code, Autopilot and Copilot in Word, Excel and PowerPoint. Work IQ grounding and Copilot in Outlook, Teams, OneNote and SharePoint need a Microsoft 365 license.

### Microsoft 365 Copilot for Education without prerequisites
- **Status:** GA
- **Last change:** 2026-12-03, Copilot EDU Faculty and Student SKUs relaunched without prerequisite licenses
- **More info:** [December 2026 announcements - Partner Center](https://learn.microsoft.com/en-us/partner-center/announcements/2026-december)

From 1 December 2026 the Microsoft 365 Copilot EDU Faculty and EDU Student SKUs can be bought without a prerequisite license. The December price list shows a wrong price for these SKUs, so new volume licensing customers use the November price list until the fix on 1 January 2027.

### Microsoft 365 data location choice
- **Status:** Rolling out
- **Last change:** 2026-12-11, available from 2026-12-16, selections take effect 2027-03-09 (Partner Center announcement of 8 December 2026)
- **More info:** [December 2026 announcements - Microsoft 365 data residency update](https://learn.microsoft.com/en-us/partner-center/announcements/2026-december#microsoft-365-data-residency-update)

Admins of eligible tenants in India, Japan, Canada and the United Kingdom, and eligible Education tenants in France, Germany, Norway, Sweden and Switzerland, choose whether Microsoft 365 customer data at rest is stored in-country or in the macro region. It covers Exchange Online, SharePoint, OneDrive, Teams, Copilot and Copilot Chat. The setting is under Settings > Org settings > Organization profile > Data location in the Microsoft 365 admin center, each tenant already has a default, and no data moves before 9 March 2027.

### Microsoft 365 Education portfolio change
- **Status:** Retiring
- **Last change:** 2026-12-29, Message Center post MC1609347 confirms the retirement of Office 365 A1, the Student Use Benefit and free Exchange Online for Alumni
- **More info:** [Microsoft 365 Education portfolio evolution](https://learn.microsoft.com/en-us/training/educator-center/instructor-materials/microsoft-365-education-portfolio)

Office 365 A1 can no longer be bought through partners from May 1, 2027. Office 365 A1, the Student Use Benefit and free Exchange Online for Alumni retire on January 1, 2028, and existing licenses stay valid until the end of the current enrollment term. The new lineup runs from the free, student-only A0, without Exchange Online, SharePoint Online and Teams, to A7. From the first renewal on or after January 1, 2028, the 100 TB base storage is removed and storage depends on the number of paid licenses. Admins of schools and universities should check their licenses, storage and renewal date.

### Microsoft Agent 365
- **Status:** GA
- **Last change:** 2026-05-01, feature listed
- **More info:** [Microsoft Agent 365, now generally available](https://www.microsoft.com/en-us/security/blog/2026/05/01/microsoft-agent-365-now-generally-available-expands-capabilities-and-integrations/)

A control plane for AI agents with governance, observability and security for the agents an organization runs. Used by admins and security teams.

### Microsoft AutoUpdate 4.87 for Mac
- **Status:** GA
- **Last change:** 2026-12-30, install by January 31, 2027 to keep receiving updates (Message Center post MC1610553); released 2026-12-17
- **More info:** [Release history for Microsoft AutoUpdate (MAU)](https://learn.microsoft.com/en-us/officeupdates/release-history-microsoft-autoupdate)

Microsoft AutoUpdate installs updates for Office and other Microsoft apps on Mac. Version 4.87 supports the new certificate that signs these updates from February 1, 2027; older versions reject all updates after that date, including security fixes. Admins who manage Macs, host update files or defer updates need to deploy 4.87 or later. Apps updated only through the Mac App Store are not affected.

### Microsoft Graph PowerShell sign-in change
- **Status:** Roadmap
- **Last change:** 2026-12-22, announced on 2026-12-17, enforcement on February 23, 2027
- **More info:** [Upcoming security change to Microsoft Graph PowerShell interactive sign-in](https://devblogs.microsoft.com/microsoft365dev/upcoming-security-change-to-microsoft-graph-powershell-interactive-sign-in/)

From February 23, 2027, browser-based interactive sign-in with the default Microsoft Graph PowerShell application fails in version 2.36.0 and earlier. Admins who use it must update to version 2.37.0 or later. Windows brokered sign-in, device code, app-only authentication and customer-owned app registrations are not directly affected.

### Microsoft Perception
- **Status:** GA
- **Last change:** 2026-12-24, trial with up to USD 6,000 in usage credits open to Microsoft 365 E5 and E7 customers since 2026-12-21, until 2027-01-31
- **More info:** [Get started with Microsoft Perception](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-get-started)

An agentic security system in the Microsoft Defender portal. Security teams use chat, agents and playbooks to triage alerts, investigate incidents and work with threat intelligence. It needs at least one Defender P2 workload, the Security Administrator role for setup and pay-as-you-go billing. It is not available in government clouds or with Frontline licenses.

### Monitor alert routing to connector destinations
- **Status:** Preview
- **Last change:** 2026-12-03, general availability planned for February 2027 on the Microsoft 365 Roadmap (item 581767); 2026-11-10, public preview announced in the October/November feature update
- **More info:** [Create alerts for your resources](https://learn.microsoft.com/en-us/power-platform/admin/monitoring/alerts)

A "When an alert fires" trigger in the Power Platform for Admins V2 connector lets admins route Power Platform Monitor alerts through Power Automate to any connector-backed destination, such as a Teams channel or a ticketing system. Used by admins who watch the health of critical apps and flows.

### Monitor metrics export API
- **Status:** Preview
- **Last change:** 2026-12-03, general availability planned for February 2027 on the Microsoft 365 Roadmap (item 581784), with export through the Power Platform API or PAC CLI; 2026-11-10, announced in the October/November feature update
- **More info:** [Export Monitor metrics by using the API](https://learn.microsoft.com/en-us/power-platform/admin/monitoring/monitor-data-export)

A REST API returns Monitor's daily metric aggregates for Power Platform resources in OpenTelemetry (OTLP JSON) format. Admins store the data themselves to keep it beyond Monitor's 30-day window, share it with colleagues or combine it with other operational data in tools such as Datadog or Splunk. Export will also be possible with the Power Platform CLI (PAC CLI).

### Multi-tenant agent management
- **Status:** Preview
- **Last change:** 2026-11-17, announced at Ignite 2026, public preview
- **More info:** [What's new in Microsoft Agent 365: Ignite 2026](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)

Partners and organizations with several tenants get one view to deploy, compare and approve or block agents across tenants, instead of managing each tenant separately.

### Network DLP for all websites through Global Secure Access
- **Status:** Roadmap
- **Last change:** 2026-11-27, on the Microsoft 365 Roadmap, planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 575285](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=575285)

Admins will be able to scope Purview network data security DLP policies, integrated with Microsoft Entra Global Secure Access Internet Access, to all websites or to all websites except specific cloud apps. This extends protection to sites that are not in the Defender for Cloud Apps catalog.

### Nonprofit Microsoft 365 Copilot Business
- **Status:** GA
- **Last change:** 2026-12-11, new nonprofit SKU available since 2026-12-01 (Partner Center announcement of 10 December 2026)
- **More info:** [December 2026 announcements - Nonprofit Microsoft 365 Copilot Business SKU](https://learn.microsoft.com/en-us/partner-center/announcements/2026-december#now-available-nonprofit-microsoft-365-copilot-business-sku)

Small and medium-sized nonprofits can buy Microsoft 365 Copilot Business at 17.85 USD per user per month, 15% below the commercial price, for up to 300 users. It is sold through Cloud Solution Provider partners.

### Office LTSC 2021 end of support
- **Status:** Retiring
- **Last change:** 2026-10-13, feature listed
- **More info:** [October 2026 announcements - Partner Center](https://learn.microsoft.com/en-us/partner-center/announcements/2026-october)

Office, Project and Visio LTSC 2021 no longer receive updates or security fixes. Copilot works only on cloud-backed Microsoft 365 apps.

### Office.js on the Microsoft 365 unified domain
- **Status:** GA
- **Last change:** 2026-12-11, new CDN endpoint available, required for new Marketplace submissions and for existing add-ins from May 2027 (Microsoft 365 Developer blog of 10 December 2026)
- **More info:** [Referencing the Office JavaScript API library from its CDN](https://learn.microsoft.com/en-us/office/dev/add-ins/develop/referencing-the-javascript-api-for-office-library-from-its-cdn)

Office Add-ins can load Office.js from officeapis.public.onecdn.static.microsoft, part of the Microsoft 365 unified domains, instead of appsforoffice.microsoft.com. Admins who follow Microsoft 365 network guidance need no allow-list change. Developers must stop relying on Microsoft Ajax loaded by Office.js, register every ExecuteFunction handler with Office.actions.associate and check Content Security Policy and Trusted Types settings.

### Plugin and skill governance
- **Status:** GA
- **Last change:** 2026-11-17, plugins and skills governance generally available, gateway support in preview
- **More info:** [Overview of the Tools page in Microsoft 365 admin center](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-tools-overview)

Admins use the Tools page in the Microsoft 365 admin center to see and block plugins, skills, MCP servers and connectors, and to assign plugins and skills to users and groups for Copilot and Cowork. Before blocking an MCP server, admins can see which agents and plugins depend on it. Azure AI Gateway and LiteLLM support is in preview.

### Power Apps license required to open apps
- **Status:** Roadmap
- **Last change:** 2027-01-01, added to this register; enforcement starts February 2027
- **More info:** [Power Apps licensing FAQs](https://learn.microsoft.com/en-us/power-platform/admin/powerapps-licensing-faq#licensing-compliance-for-power-apps)

From February 2027, users without an appropriate premium license can no longer open apps in managed environments, model-driven apps, or custom apps used outside a Dynamics 365 environment context. The license requirement is not new, but it was applied leniently. Admins can download a report of users who need a license in the Power Platform admin center, under Licensing, and can assign licenses by hand or with an auto-claim policy.

### Power Apps Premium price increase
- **Status:** GA
- **Last change:** 2027-01-01, new prices in effect; announced 2026-09-09
- **More info:** [New pricing for Power Apps Premium](https://www.microsoft.com/en-us/licensing/news/power-apps-premium-price-update)

The list price of Power Apps Premium goes from $20 to $22 per user per month, and from $12 to $14 for the plan with a minimum of 2,000 seats. It applies to new purchases, renewals and co-terminations that start on or after 1 January 2027, and existing subscriptions keep their price until the end of the term. Other Power Apps and Power Platform products do not change.

### Power Platform Admin in Cowork
- **Status:** Preview
- **Last change:** 2026-11-10, public preview highlighted in the October/November feature update
- **More info:** [Power Platform Admin in Cowork (preview)](https://learn.microsoft.com/en-us/power-platform/admin/power-platform-admin-cowork)

A plugin for Copilot Cowork that lets Power Platform, Dynamics 365 and Global admins ask plain-language questions about environments, inventory, usage, ownership, capacity and licensing. Cowork can turn answers into reports, draft emails to owners or repeat a question on a schedule. The plugin is read-only, and questions consume Copilot Credits.

### Priority cleanup for Exchange mailboxes
- **Status:** Preview
- **Last change:** 2026-12-13, Microsoft 365 Roadmap item 473493 plans general availability for GCC, GCC High and DoD in February 2027
- **More info:** [Expedite the permanent deletion of sensitive information from mailboxes](https://learn.microsoft.com/purview/priority-cleanup-exchange)

Admins use Priority cleanup in Purview Data Lifecycle Management to permanently delete sensitive email, for example after a data spill or a privacy request, even when retention policies or eDiscovery holds would keep it. A KeyQL query selects the items. The process needs a separate Priority Cleanup role, several approvers and a full audit trail.

### Priority Cleanup permanent deletion
- **Status:** Preview
- **Last change:** 2026-11-25, timeline updated 2026-11-23: preview completes early December 2026, general availability early December 2026 to mid-January 2027
- **More info:** [Permanently delete files with Microsoft Purview Priority Cleanup](https://learn.microsoft.com/purview/priority-cleanup-permanent-deletion)

A Delete data permanently option in Purview Priority Cleanup lets admins hard-delete targeted SharePoint and OneDrive files, such as old Teams recordings and transcripts, even when retention policies or holds apply. Deleted files skip the recycle bins and disappear from SharePoint search, Microsoft 365 Copilot and eDiscovery. It needs simulation, a second Priority Cleanup admin and approvers, and eDiscovery approval for items under hold. It is off by default.

### Profile data quality report
- **Status:** GA
- **Last change:** 2026-12-16, listed in the December 15, 2026 Copilot release notes
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

A report in Microsoft 365 Organizational Data Service that shows how complete people profile attributes are across the organization. Organizational data, People and AI administrators use it to find missing data that affects People Card, Org Explorer, Copilot and Cowork.

### Purview DLP for network traffic through Azure Firewall
- **Status:** Preview
- **Last change:** 2026-11-25, added to the Microsoft 365 Roadmap: preview November 2026, general availability March 2027
- **More info:** [Microsoft 365 Roadmap item 577828](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=577828)

Microsoft Purview DLP policies can inspect supported network traffic through Azure Firewall, including text, files and AI interactions from servers, virtual machines and background services. This helps stop sensitive data going to cloud apps through browsers, apps and APIs, and sends signals to Insider Risk Management.

### Real-time protection for AI agents in Microsoft Defender
- **Status:** Preview
- **Last change:** 2026-12-21, the earlier real-time protection onboarding for Copilot Studio retires on December 23, 2026; blocking settings do not migrate automatically
- **More info:** [Protect AI agents in real time using Microsoft Defender](https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/ai-agent-real-time-protection)

Microsoft Defender inspects what AI agents do while they run and blocks risky actions before they happen, based on rules that security admins set under Settings, Security for AI, Policies and rules. It covers Agent 365 tooling servers (GA), Microsoft Foundry agents and Copilot Studio agents built on the standard harness (both preview); for Copilot Studio only tool calls are checked. A default rule audits all agents, and custom rules block matching actions. Since November 22, 2026 Copilot Studio agents are onboarded automatically at tenant level; admins who used the earlier onboarding must disable it and re-create their blocking rules before December 23, 2026, or agents run in audit mode only.

### Retention and deletion for Copilot memory
- **Status:** GA
- **Last change:** 2026-12-08, announced as generally available
- **More info:** [Secure and govern Microsoft Copilot and Cowork: Ignite 2026 updates](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/secure-and-govern-microsoft-copilot-and-cowork-ignite-2026-updates/4580096)

Compliance admins can create a Microsoft Purview Data Lifecycle Management retention policy for Copilot memory, in the same way as for other locations such as Teams messages. The policy can keep memory for a set period, delete it, or both.

### Retention-based archiving of SharePoint files
- **Status:** Rolling out
- **Last change:** 2026-12-04, Microsoft 365 Roadmap item marked as rolling out, general availability December 2026
- **More info:** [Microsoft 365 Roadmap item 561208](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=561208)

Purview Data Lifecycle Management retention policies can archive SharePoint files, not only keep or delete them. Inactive content moves to low-cost storage while staying discoverable for compliance. Compliance admins add the archive action to existing retention policies.

### Sensitivity label inheritance for Teams meeting artifacts
- **Status:** Roadmap
- **Last change:** 2026-12-01, Teams Roadmap item 582254 added for worldwide, GCC, GCC High and DoD, planned for January 2027 on desktop and mobile; 2026-11-25, added to the Microsoft 365 Roadmap, planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 581739](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581739)

Teams meeting recordings, transcripts and Loop notes can be set to inherit the sensitivity label of the meeting automatically, so meeting content is protected without manual labeling. Copilot and agent answers based on transcripts then reflect the meeting's label. Admins turn it on in the sensitivity label policy.

### Shadow AI in the Microsoft 365 admin center
- **Status:** Preview
- **Last change:** 2026-11-17, announced at Ignite 2026, Frontier public preview
- **More info:** [Shadow AI in Microsoft 365 admin center (Preview)](https://learn.microsoft.com/en-us/microsoft-agent-365/admin/agent-shadow-ai)

A Shadow AI page lists unmanaged AI apps and agents found on devices, such as ChatGPT Desktop, Claude Desktop, Ollama and OpenClaw, with device, user and network details. Admins can block OpenClaw on Intune-managed Windows devices. It needs the Frontier program, Defender for Endpoint, Intune and a Microsoft 365 E5 license.

### Share custom organizational attributes with people experiences
- **Status:** Rolling out
- **Last change:** 2026-11-19, listed in the November 17, 2026 release notes
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

Admins choose custom organizational attributes in the Microsoft 365 Organizational Data Service to share with the Microsoft 365 people store. Shared attributes are visible to all users and guests in the tenant. The setting is off by default.

### Skills in Copilot Studio setting
- **Status:** GA
- **Last change:** 2026-11-16, announced in the October/November 2026 Power Platform feature update
- **More info:** [Configure skills in the Power Platform admin center](https://learn.microsoft.com/en-us/power-platform/admin/skills-copilot-studio-rule)

Admins choose which types of skills Copilot Studio agents can reference, per environment (Security, Data and privacy) or per environment group (Rules tab) in the Power Platform admin center. It gives environment-level governance and observability for skills. Advanced connector policies do not support this rule. Replaces Copilot Studio virtual connectors in classic data policies.

### SMTP AUTH Basic authentication disabled by default
- **Status:** Retiring
- **Last change:** 2026-12-28, rollout completes by mid-March 2027, including government clouds (MC1603745); 2026-12-17, Exchange team reminder: default disablement starts gradually from late January 2027, self-service exemptions possible until March 31, 2027
- **More info:** [Deprecation of Basic authentication in Exchange Online](https://learn.microsoft.com/exchange/clients-and-mobile-in-exchange-online/deprecation-of-basic-authentication-exchange-online)

Exchange Online will turn off Basic authentication for SMTP AUTH by default, so apps, devices and workflows that send mail with a user name and password stop working. Admins find affected mailboxes in the SMTP AUTH Clients Submission report in the Exchange admin center and move them to OAuth. Global or Exchange admins can request exemptions for up to 50 mailboxes with a self-service diagnostic, valid until March 31, 2027.

### SOCHealth table in advanced hunting
- **Status:** Preview
- **Last change:** 2026-12-28, preview added to the December 2026 Defender XDR what's new
- **More info:** [SOCHealth in Microsoft Defender (preview)](https://learn.microsoft.com/en-us/defender-xdr/sochealth-overview)

Security teams use this table in Microsoft Defender advanced hunting to find automated actions and playbooks that failed or wait for approval, with the reason. They can query it or create a custom detection rule that raises an alert on failures. It needs no setup and keeps records for 90 days. It is not available in US government or sovereign clouds, and playbooks that run through the Microsoft Sentinel connector are not included.

### Static egress IP addresses for MCP connectors
- **Status:** GA
- **Last change:** 2026-12-11, documented with a downloadable IP list, highlighted in the Copilot connectors update of 10 December 2026
- **More info:** [Static IP addresses for MCP and federated connectors](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/federated-connectors-network-requirements)

MCP tool calls from declarative agents and federated Copilot connectors come from a fixed, published set of outbound IP addresses, with a separate list for EU regions. Admins of MCP servers can allow-list these addresses instead of large Azure ranges. It is on by default, does not replace authentication, and the list can change with seven days' notice.

### Study and Learn lock for student Copilot Chat
- **Status:** Rolling out
- **Last change:** 2026-12-08, rolling out, available to tenants by mid-December 2026
- **More info:** [Lock Copilot Chat to Study and Learn for students](https://techcommunity.microsoft.com/blog/educationblog/lock-copilot-chat-to-study-and-learn-for-students/4576011)

Education IT admins can lock Copilot Chat for students to the Study and Learn agent, under Settings, Org settings, Microsoft Education in the Microsoft 365 admin center. Other agents and standard Copilot Chat are then blocked for students in the Copilot app, Edge, and Copilot Chat in Teams and Outlook, while teachers and staff are not affected. The setting applies to the whole tenant and does not cover premium Copilot in Word, Excel and PowerPoint.

### Targeted release retirement
- **Status:** Retiring
- **Last change:** 2026-12-16, admins can no longer change Targeted release enrollment since November 2026; retirement in January 2027
- **More info:** [Plan for the retirement of Targeted release in Microsoft 365](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/targeted-release-retirement)

Targeted release, which gave selected users or the whole tenant features early in services such as Teams, OneDrive, SharePoint, Outlook and Office for the web, retires in January 2027. Users assigned to it then get updates according to Frontier, Standard release or Deferred release. Admins should enroll early adopters in Frontier. In government clouds, Standard release remains the only option.

### Teams channel backup
- **Status:** Preview
- **Last change:** 2026-11-17, private preview announced at Ignite 2026
- **More info:** [Microsoft 365 Copilot and AI Agent readiness and resiliency with SharePoint Content Governance](https://techcommunity.microsoft.com/blog/spblog/microsoft-365-copilot-and-ai-agent-readiness-and-resiliency-with-sharepoint-cont/4573034)

Microsoft 365 Backup can protect Teams channels, recover a channel together with its SharePoint content and restore deleted or edited channel messages within 30 days. New channels in a protected team are protected automatically. Hard deletion is not yet covered.

### Unified classification management in Purview
- **Status:** Roadmap
- **Last change:** 2026-12-03, on the Microsoft 365 Roadmap: preview October 2026, general availability January 2027
- **More info:** [Microsoft 365 Roadmap item 570844](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570844)

Microsoft Purview brings all classifiers, including sensitive information types, Exact Data Match, fingerprint types and trainable classifiers, into one place. Compliance admins discover, create, validate and manage classifiers there instead of in separate pages.

### Unified finance and operations user and role management
- **Status:** Roadmap
- **Last change:** 2026-11-27, on the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 581777](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581777)

Admins manage system administrator users and security roles for both finance and operations apps and Dataverse in one place in the Power Platform admin center. They can add and enable users, assign and remove roles and review access across both, instead of switching between separate pages. This is the general availability release after the preview.

### Version trimming for content under retention
- **Status:** Roadmap
- **Last change:** 2026-11-27, on the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 575284](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=575284)

Admins with the right Purview roles will be able to let SharePoint version management trim file versions in OneDrive and SharePoint even when retention policies apply, through a policy-scoped setting. Version limits are enforced except for protected cases such as legal holds and records. It helps regulated organizations reclaim storage used by retained versions.

### Work IQ enterprise controls
- **Status:** Preview
- **Last change:** 2026-12-06, granular MCP policies added to the Microsoft 365 Roadmap (ID 570671), planned for February 2027; 2026-11-17, announced at Ignite 2026, preview
- **More info:** [What's new in Work IQ at Ignite 2026: agents that get work done](https://techcommunity.microsoft.com/blog/microsoft_365blog/whats-new-in-work-iq-at-ignite-2026-agents-that-get-work-done/4572219)

Admins can set a tenant-wide ceiling for agent actions in Work IQ, for example read, create and update but not delete, that per-agent policies cannot exceed. Separate WorkIQ.Read and WorkIQ.Act permissions let policies allow, block or require a person's approval for an action. Planned granular MCP policies will restrict MCP access to trusted platforms, workloads and supported operations.

## Retired / replaced

| Feature | Date | Successor | More info |
|---|---|---|---|
