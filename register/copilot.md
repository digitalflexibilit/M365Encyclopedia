# Microsoft 365 Copilot

Last updated: 2027-01-02

## Current features

### Account targeting skills in Cowork
- **Status:** Roadmap
- **Last change:** 2026-12-03, added to the Microsoft 365 Roadmap (items 582569, 582570 and 582571): preview February 2027, general availability June 2027
- **More info:** [Microsoft 365 Roadmap item 582569](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582569)

Three Cowork skills help marketers and sellers plan outreach from Dynamics 365 data. Account Context turns a plain-language outreach goal into a proposed account list from Dynamics 365 Customer Insights, Sales and Customer Service data and leaves out accounts with an open case or opportunity. Target Group suggests the decision makers to contact in each account, and a segmentation skill adds the confirmed contacts to a static Customer Insights - Journeys segment. The user reviews and confirms each step.

### Admin-published federated connectors
- **Status:** Rolling out
- **Last change:** 2026-12-11, ServiceNow ITSM, Benchling and Snowflake connectors available as admin-published connectors (Copilot connectors update of 10 December 2026)
- **More info:** [Admin-published federated connectors](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/admin-published-federated-connectors)

Federated Copilot connectors for products where each customer has its own MCP endpoint or OAuth app, such as ServiceNow ITSM, Salesforce, Benchling and Snowflake. Admins pick a Microsoft-curated template in the Microsoft 365 admin center under Copilot > Connectors, enter only the organization-specific endpoint and sign-in details, and choose the audience. The connector reads data live at query time without indexing it and is ready to test within 30 minutes.

### App Blocks
- **Status:** Rolling out
- **Last change:** 2026-11-12, roadmap status changed to rolling out, November 2026
- **More info:** [Microsoft 365 Roadmap item 577743](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=577743)

App Blocks turns a Copilot Chat request and its data into an interactive element inside the conversation, such as a calculator, dashboard, form, planner, comparison tool or simulation. Users can change inputs and see the result in place instead of reading a static answer. It can also retrieve current information first and then show it in the interactive element.

### Audio Overview updates in Copilot Workspaces
- **Status:** Rolling out
- **Last change:** 2026-12-26, topic-based episodes, sensitivity labels and more source types (Roadmap ID 570966, rolling out); Message Center post MC1492959, updated December 22, moves completion from late November 2026 to mid-January 2027
- **More info:** [Microsoft 365 Roadmap item 570966](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570966)

Audio Overview turns the content of a Copilot Workspace (formerly Copilot Notebook) into a spoken discussion. Longer overviews can be split into topic-based episodes, and new formats such as Critique and Debate are added. Overviews can also use OneNote and Loop pages, .txt files, emails, Teams meetings and Teams chats as sources. An overview saved to OneDrive takes over the most restrictive sensitivity label of its sources, if the tenant has turned on sensitivity labels for video files.

### Auto model routing
- **Status:** Preview
- **Last change:** 2026-11-17, Auto in Cowork rolling out to Frontier, chat-to-Cowork recommendations GA
- **More info:** [Home: your starting place for work in the Microsoft Copilot app](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/home-your-starting-place-for-work-in-the-microsoft-copilot-app/4573945)

Auto chooses the model and reasoning effort for each task or step, balancing quality, speed and cost. In Cowork it uses Microsoft-Decision-1.1 and splits large tasks across subagents that run side by side, which can use models from different providers. End users no longer need to pick a model by hand.

### Auto-open Copilot side pane for Outlook links
- **Status:** Roadmap
- **Last change:** 2026-12-10, on the Microsoft 365 Roadmap: general availability February 2027
- **More info:** [Microsoft 365 Roadmap item 557561](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=557561)

When a user opens a link from Outlook in Microsoft Edge, Edge can open the Copilot side pane automatically with key points and suggested next actions based on the email and the page. Admins control it with the M365LinksAutoOpenCopilotEnabled policy.

### Autopilot
- **Status:** Preview
- **Last change:** 2026-11-17, rolling out to Frontier program customers
- **More info:** [Autopilot (Frontier) overview](https://learn.microsoft.com/en-us/copilot/autopilot/overview)

Autopilot is a persistent, cloud-based agent in the Copilot app with its own Entra identity, mailbox, calendar, memory and workspace. An end user describes an outcome, sources and boundaries, and Autopilot prepares documents, follows up on work and runs routines on a schedule or on events, asking for approval before actions that don't match the request. Colleagues can @mention it in Teams channels and group chats. Needs Frontier enrollment and runs on usage-based billing. Replaces Scout.

### Brand Kit in Cowork
- **Status:** Rolling out
- **Last change:** 2026-11-17, rolling out
- **More info:** [What's new in Copilot Cowork at Ignite 2026](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/whats-new-in-copilot-cowork-at-ignite-2026/4572242)

Cowork applies an organization's named brand kit, with colors, fonts and brand voice, when it builds content. It helps end users produce on-brand documents and decks without manual formatting.

### Browser data sync between the Copilot desktop app and Edge
- **Status:** Roadmap
- **Last change:** 2026-12-18, rollout moved from December 2026 to mid-January through the end of February 2027 (Message Center post MC1562269)
- **More info:** [Privacy FAQ for Microsoft Copilot](https://support.microsoft.com/en-us/microsoft-copilot/privacy-faq-for-microsoft-copilot)

End users can choose to sync passwords, personal info, settings and browsing history between the Copilot desktop app for Windows and Mac and Microsoft Edge, for the account they are signed in with. This makes saved information available in both apps. Sync is opt-in and, in the rollout for organizations, excludes payment info. Users manage it in the Copilot app under Settings, Browsing settings, Sync and Import.

### Business Apps in Work IQ
- **Status:** Preview
- **Last change:** 2026-12-08, Dynamics 365 and Power Apps data as a knowledge source in Agent Builder launched (Microsoft 365 Roadmap item 573289); 2026-11-26, Power Apps model-driven apps available as Business Apps in Work IQ (Microsoft 365 Roadmap item 571888, launched); 2026-11-14, Microsoft 365 Roadmap item 573293 adds access from Copilot Cowork, planned for December 2026
- **More info:** [Business apps in Work IQ](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/business-applications-work-iq)

Brings business context from Dynamics 365 and Power Apps into Copilot and agents, with governed actions. Used by makers and admins who want agents to act on business data. Copilot Cowork users will also be able to reach business applications through Work IQ and use business skills to complete business processes. Power Apps model-driven apps can be used through the Work IQ tool in Copilot Studio or through Work IQ MCP chat to list, read, create, update and delete records, with explicit user confirmation before changes are submitted. Makers can also select Dynamics 365 and Power Apps data as a read-only knowledge source for agents in Agent Builder, once an admin has enabled Business Applications in Work IQ.

### Business skill learning from existing systems
- **Status:** Preview
- **Last change:** 2026-12-04, added to the Microsoft 365 Roadmap: preview November 2026, general availability February 2027
- **More info:** [Microsoft 365 Roadmap item 579976](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579976)

Copilot analyzes an organization's Power Automate flows, business process flows, Dataverse plug-ins and Dataverse schema and suggests business skills that describe its procedures and rules. Makers and admins review and refine each suggestion and decide when to activate it, and no suggested skill becomes active without approval. It saves writing every business skill for agents from scratch.

### Business Skills in Sales Agent
- **Status:** GA
- **Last change:** 2026-12-16, Microsoft 365 Roadmap item 571394 marked as launched, December 2026
- **More info:** [Microsoft 365 Roadmap item 571394](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=571394)

Business Skills are plain-language instructions, stored in Dataverse, that tell Sales Agent how the organization works, for example lead qualification, pipeline reviews, account planning or opportunity scoring. Sellers ask Sales Agent questions in natural language and get answers that follow these admin-defined processes and policies. Admins and makers author the skills; sellers use them through Sales Agent.

### Business skills in Work IQ MCP
- **Status:** Roadmap
- **Last change:** 2026-11-14, added to the Microsoft 365 Roadmap, planned for November 2026
- **More info:** [Microsoft 365 Roadmap item 573290](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=573290)

Business skills are plain-language instructions that describe how an organization does a type of work: the steps, the information needed and the business rules. Agents find the skills they have access to through the Work IQ MCP server and follow them at runtime, so several agents handle the same process in the same way. Used by makers and admins who want agents to follow company processes.

### Claude Fable 5.2 model in Cowork
- **Status:** GA
- **Last change:** 2026-11, available in the Cowork model selector for select customers, replacing Fable 5.1
- **More info:** [What's new in Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/whats-new)

End users can select Anthropic Claude Fable 5.2 in the Cowork model selector. It replaces Fable 5.1 in Cowork and requires data retention by the model provider.

### Claude Opus 5.5 Fast option in Cowork
- **Status:** GA
- **Last change:** 2026-11, Fast option added to Claude Opus 5.5 in the Cowork model selector
- **More info:** [What's new in Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/whats-new)

End users who pick Claude Opus 5.5 in the Copilot Cowork model selector can turn on a Fast option to get quicker responses. It is useful for tasks where speed matters more than the deepest reasoning.

### Claude Opus 5.6 and Claude Sonnet 5.6 models
- **Status:** Rolling out
- **Last change:** 2026-12-23, rolling out from 2026-12-22 in Cowork, Copilot Studio, Copilot Chat, Word, Excel and PowerPoint
- **More info:** [Available today: Anthropic's Claude Opus 5.6 and Claude Sonnet 5.6 in Microsoft Copilot](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/available-today-anthropics-claude-opus-5-6-and-claude-sonnet-5-6-in-microsoft-copilot/4584239)

Two Anthropic models that eligible users can use in Copilot Cowork, Copilot Studio, Copilot Chat and Copilot in Word, Excel and PowerPoint. Sonnet 5.6 runs with Anthropic as a Microsoft subprocessor, without data retention by Anthropic. Opus 5.6 runs the same way only for eligible organizations; all others must have an admin opt in to data retention, which is off by default. Admins control access to Anthropic models in the Microsoft 365 admin center, and availability varies by region and organization.

### Code in Copilot
- **Status:** Rolling out
- **Last change:** 2026-12-16, Microsoft 365 Roadmap item 571887 moved to rolling out, December 2026; 2026-11-17, general availability planned for December 2026, local sandbox on Windows
- **More info:** [Use Copilot Code (Frontier)](https://learn.microsoft.com/en-us/copilot/code/use-code)

Code lets users describe an app, tracker, dashboard or automation in natural language and have Copilot build it in a sandbox, using the same technology as GitHub Copilot. Results can be published as managed apps on Copilot Managed Runtime inside the tenant and, optionally, connected to GitHub repositories and pull requests. Needs a Copilot license and runs on usage-based billing.

### Confluence Cloud connector query filters
- **Status:** Rolling out
- **Last change:** 2026-11-19, listed in the November 17, 2026 release notes
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

Admins can include or exclude specific Confluence spaces and use CQL query strings to limit which Confluence Cloud pages the Copilot connector syncs. This keeps irrelevant or sensitive pages out of Copilot answers.

### Copilot app mode handoffs
- **Status:** GA
- **Last change:** 2026-12-11, Microsoft 365 Roadmap status Launched (November 2026); 2026-12-08, Microsoft 365 Roadmap item rolling out (planned November 2026)
- **More info:** [Microsoft 365 Roadmap item 577841](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=577841)

When a prompt in Chat in the Microsoft 365 Copilot app fits another mode better, such as Cowork, Copilot shows a suggestion card that explains why and offers to switch. The chat conversation is attached to the prompt in the new mode so context is kept. Used by end users.

### Copilot Chat in Dynamics 365 finance and operations
- **Status:** Roadmap
- **Last change:** 2026-12-11, added to the Microsoft 365 Roadmap, preview December 2026, general availability July 2027
- **More info:** [Microsoft 365 Roadmap item 582070](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582070)

Microsoft 365 Copilot Chat is embedded in Dynamics 365 finance and operations apps. Users ask questions in natural language, for example why an account balance is high, and Copilot opens the right pages, applies filters and summarizes the data. It combines ERP data with context from email, meetings, documents and Teams.

### Copilot Chat regenerate response
- **Status:** Rolling out
- **Last change:** 2026-10-06, Regenerate action with model switching on the web
- **More info:** [Release Notes for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes)

The Regenerate action gives an alternative answer to the latest prompt, with Try Again or Switch Model options. End users no longer need to retype the prompt.

### Copilot Chat search of text in images in Word and PowerPoint files
- **Status:** Roadmap
- **Last change:** 2026-12-15, added to the Microsoft 365 Roadmap (item 570469), general availability planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 570469](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570469)

Copilot Chat better matches search results to text that appears inside images embedded in a user's Word and PowerPoint files, such as scanned contracts or pictures of tables. Content that was hard to find before becomes searchable without extra steps by the user. Applies to users with access to Copilot Chat.

### Copilot Cost Management API
- **Status:** GA
- **Last change:** 2026-10, new API for governing Copilot credit consumption
- **More info:** [Understand usage-based billing and cost management for Copilot Credits](https://learn.microsoft.com/en-us/microsoft-365/copilot/usage-based-billing-overview-copilot-credits)

A Microsoft Graph API that lets admins manage spending policies, configure service access and notifications, and read tenant and user level Copilot Credit consumption. It reports credits only, not prices or invoices.

### Copilot Cowork in government clouds
- **Status:** Rolling out
- **Last change:** 2026-12-22, Microsoft 365 Roadmap item 583099 plans GCC High for January 2027 (earlier December 2026); 2026-12-18, GPT 6.2 Sol available in GCC, hosted in Azure Government, replacing the GPT-6.1 models; 2026-12-01, generally available in GCC since November 2026, GCC High planned for December 2026
- **More info:** [Copilot Cowork is now generally available in GCC](https://techcommunity.microsoft.com/blog/publicsectorblog/copilot-cowork-is-now-generally-available-in-gcc-delegate-multi-step-work-inside/4574184)

Copilot Cowork runs inside the GCC boundary for US government customers, using OpenAI models hosted in Azure Government, currently GPT 6.2 Sol; Anthropic models are not used there. Users need a Microsoft 365 Copilot license, with no separate Cowork license, and usage is billed through Copilot Credits. GCC High is planned for January 2027.

### Copilot in Edge sidebar and new tab page for government clouds
- **Status:** Roadmap
- **Last change:** 2026-12-05, added to the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 582706](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582706)

Copilot in the Microsoft Edge sidebar and on the Edge new tab page will become available in GCC, GCC High and DoD. Government users can then use Copilot next to the page they are viewing and from the new tab page, as commercial users already can.

### Copilot Managed Runtime
- **Status:** GA
- **Last change:** 2026-11-17, generally available, Fabric storage option in Frontier preview
- **More info:** [Copilot Managed Runtime is now generally available](https://techcommunity.microsoft.com/blog/copilot-managed-runtime-blog/copilot-managed-runtime-is-now-generally-available-with-additional-new-preview-f/4571846)

Microsoft-operated hosting for apps built in Copilot Code, Cowork, Copilot Studio, GitHub Copilot, VS Code or third-party tools. Apps run inside the tenant with Entra identity, governed data and connector access, policy enforcement and audit logging, and stay editable and Git-backed. Admins see an app inventory and monitoring in the Microsoft 365 admin center. Consumes Copilot Credits.

### Copilot memory
- **Status:** Rolling out
- **Last change:** 2026-12-22, rolling out in GCC, GCC High and DoD (announced 2026-12-21); 2026-12-11, Microsoft 365 Roadmap item 551195 (memory personalized with Microsoft 365 activity, with updated settings to view and manage what Copilot remembers) planned for general availability in February 2027; 2026-11-27, Microsoft 365 Roadmap item for memory in Researcher (562996) cancelled, memory in Word, Excel, PowerPoint, Workspaces and OneNote (580889) still planned for November 2026; 2026-11-21, memory expanding to Word, Excel, PowerPoint, Workspaces, Pages, Outlook and Teams; memory citations GA; email writing style and Work IQ MCP memory access rolling out (announced 2026-11-18)
- **More info:** [The End of Starting Over: How Work IQ helps Copilot understand you and your work](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/the-end-of-starting-over-how-work-iq-helps-copilot-understand-you-and-your-work/4571169)

Copilot remembers custom instructions, saved memories and details from chat history so users do not have to repeat context. Memory now also learns formatting, tone and work structure across Word, Excel, PowerPoint, Workspaces, Pages, Outlook and Teams, and learns a user's email writing style for drafts. Memory citations under a response show which instructions, memories and past chats were used, and users can delete memories from there. Authorized agents can read the memory profile through a Work IQ MCP tool. Admins control it with the Enhanced personalization setting, which is on by default and can be turned off for the tenant or an Entra group.

### Copilot New Tab Page in Microsoft Edge
- **Status:** Rolling out
- **Last change:** 2026-11-05, 2026-11-04, refreshed new tab page with search, chat and suggested actions
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

The refreshed Edge new tab page combines search, chat, Copilot-suggested actions, curated work content, news and activities in one search box. End users use it on the web.

### Copilot Pages
- **Status:** Preview
- **Last change:** 2026-12-03, opening and editing pages in Teams (item 580886) now planned as preview January 2027 and general availability February 2027, including GCC, GCC High and DoD; 2026-11-26, opening and editing pages in Teams added to the Microsoft 365 Roadmap (item 580886), planned for January 2027; 2026-11-25, on-page Copilot edits through comments and interactive reports and dashboards added to the Microsoft 365 Roadmap (items 580449 and 580445): preview November 2026, general availability December 2026; 2026-11-17, announced at Ignite 2026, Frontier public preview
- **More info:** [Office at Ignite 2026: From apps to agentic system of work](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/office-at-ignite-2026-from-apps-to-agentic-system-of-work/4572226)

Copilot turns a prompt and source material into an interactive report, brief, dashboard or animation. Agents can keep the data in the page up to date in the background. Users can leave comments on a page to ask Copilot questions or request specific edits, and people and Copilot can work on the page at the same time with visible presence. End users with Microsoft 365 Copilot get it through the Frontier program. Pages shared in a Teams chat or channel will open in Teams, in the main window or a new window, for editing and discussion.

### Copilot personalization with Edge browsing data
- **Status:** Roadmap
- **Last change:** 2026-12-17, added to the Microsoft 365 Roadmap (item 583238), planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 583238](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=583238)

Microsoft 365 Copilot will be able to use Microsoft Edge browsing data, including page content, to give more personal answers, for example to find an article the user read last week. It is off by default: an admin must enable a new Edge policy, and then users signed in to Edge with an Entra ID account and an eligible Microsoft 365 Copilot license can turn it on in Edge settings or in Copilot. Browsing data is shared only after the user turns it on.

### Copilot Search with embedded chat
- **Status:** Rolling out
- **Last change:** 2026-10-06, chat embedded in Copilot Search results on Windows and web (Roadmap ID 512429)
- **More info:** [Release Notes for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes)

Microsoft 365 Chat is built into Copilot Search results. End users can ask follow-up questions, synthesize information and generate content without leaving the search page. A Microsoft 365 Copilot license is needed.

### Copilot usage metrics for apps
- **Status:** Rolling out
- **Last change:** 2026-10-27, new metrics for the Copilot app, Edge, OneNote, Outlook, Word, Excel and PowerPoint
- **More info:** [Release Notes for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes)

The Copilot Dashboard and Viva Insights Advanced Analysis show new usage metrics for Copilot in the Copilot app, Edge, OneNote, Outlook, Word, Excel and PowerPoint. Admins and analysts use them to track adoption.

### Copilot Workspaces
- **Status:** Rolling out
- **Last change:** 2026-12-02, sections for shared content (Roadmap ID 582069) and adding an existing Project as a reference (Roadmap ID 582068) added to the Microsoft 365 Roadmap, planned for January 2027; 2026-12-01, workspace suggestions, activity summaries and Work IQ workspace memory rolled out to the Frontier program, worldwide rollout planned for December 2026; 2026-11-25, workspace suggestions, catch-up on changes and workspace memory added to the Microsoft 365 Roadmap (items 579889 and 580869): preview November 2026, general availability December 2026; 2026-11-17, Copilot Notebooks renamed to Copilot Workspaces, with team collaboration added; phased rollout started late October 2026
- **More info:** [Copilot Notebooks is now Copilot Workspaces](https://support.microsoft.com/en-us/microsoft-365-copilot/copilot-notebooks-to-copilot-workspaces)

Workspaces are a shared place where a team collects files, pages and Copilot chats and works on them together with Copilot. Members can see who else is in the workspace, work across several documents at once and invite people from the Invite button. Personal work stays in Projects on the Home tab, and items can be moved from a project into a workspace to share them. Copilot will suggest relevant workspaces, show what changed and what is still open, and remember workspace details, preferences and recurring instructions across sessions. Members will be able to group content into named sections and link an existing Project so Copilot can use its files without copying them. Existing notebooks convert automatically with their content and sharing, and no features are removed. Replaces Notebooks in Microsoft 365 Copilot.

### Copy with sources setting
- **Status:** Roadmap
- **Last change:** 2026-12-01, added to the Microsoft 365 Roadmap, planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 581795](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581795)

A Copy with sources setting lets users choose whether citations are included when they copy a Copilot response. It is on by default, so copied text keeps its sources; users turn it off when they want clean text to paste elsewhere.

### Cowork and Chat in Home
- **Status:** GA
- **Last change:** 2026-11-17, Chat and Cowork in Home generally available, Home rolling out worldwide
- **More info:** [Home: your starting place for work in the Microsoft Copilot app](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/home-your-starting-place-for-work-in-the-microsoft-copilot-app/4573945)

Home is the starting point in the Copilot app, with one prompt box and a shared conversation history. Chat handles quick questions and drafts, and Cowork runs delegated, multistep tasks end to end. When a request is complex, Copilot can recommend switching from Chat to Cowork and carries the prompt and context over.

### Cowork event-driven triggers for non-Microsoft connectors
- **Status:** Rolling out
- **Last change:** 2026-10, tasks can start from events in supported non-Microsoft connectors and plugins
- **More info:** [What's new in Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/whats-new)

Besides scheduled prompts and Microsoft 365 events such as a matching email, Cowork tasks can now start from events in supported non-Microsoft connectors and plugins, for example a new case in a customer relationship management system. Users set this up by describing what to watch for, and Cowork proposes the automation to confirm. Power Platform and Copilot connectors can also be used to reach more external systems.

### Cowork local Microsoft Edge browser use
- **Status:** GA
- **Last change:** 2026-12-14, admins can now limit which users and which websites Cowork can use in the local browser (December 2026 update); 2026-11-06, released in the November 4 update
- **More info:** [Use the local browser with Cowork](https://learn.microsoft.com/en-us/copilot/cowork/cowork-local-browser)

Lets Cowork use the end user's local Microsoft Edge browser to complete web steps, including on sites the user is already signed in to. Cowork works in a separate Edge tab, and credentials, cookies and session tokens stay on the device. Admins control who can use it and which sites it can reach, see "Cowork local browser use controls" in the admin and governance register.

### Cowork Plugins page
- **Status:** GA
- **Last change:** 2026-11-26, Customize page renamed to Plugins (November 2026 Cowork update)
- **More info:** [Customize Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/cowork-customize)

The Plugins page in Copilot Cowork is the single place where end users browse, install and share plugins and skills, and create new skills through a guided conversation. It was called the Customize page when it launched with Cowork general availability in June 2026; only the name changed.

### Cowork proactive task recommendations
- **Status:** Preview
- **Last change:** 2026-12-01, rolled out to the Frontier program in November 2026
- **More info:** [What's New in Microsoft Copilot | November 2026](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--november-2026/4576395)

Cowork uses Work IQ signals from email, meetings and Teams chats to suggest tasks worth delegating, such as preparing for a customer call or answering a thread that waits on the user. Suggestions appear below the composer and one click starts the task. Available to end users in the Frontier program.

### Cowork projects
- **Status:** GA
- **Last change:** 2026-11-17, Projects generally available across Chat and Cowork
- **More info:** [Home: your starting place for work in the Microsoft Copilot app](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/home-your-starting-place-for-work-in-the-microsoft-copilot-app/4573945)

Projects keep related Chat conversations, Cowork tasks, saved instructions, sources and outputs together. Users start tasks from a project, return to related chats and review the files the tasks produced, which are stored in OneDrive.

### Cowork reasoning effort levels
- **Status:** GA
- **Last change:** 2026-12-14, December 2026 Cowork update: a chosen effort level now persists across tasks, with an Auto adjust effort toggle to return to automatic selection
- **More info:** [Choose a model for Cowork](https://learn.microsoft.com/en-us/copilot/cowork/cowork-models#set-the-reasoning-effort-level-to-balance-quality-speed-and-cost)

End users pick how much reasoning a Cowork model uses, from Light through Medium (the default), High and Extra High to Max, in the dropdown next to the model picker on web, Windows and macOS. Higher levels give more thorough answers but are slower and use more credits. The chosen level stays in place for later tasks until the user changes it. With the Auto adjust effort toggle on, Cowork picks the level itself.

### Create, update and delete CRM records in Sales Agent
- **Status:** Roadmap
- **Last change:** 2026-12-15, added to the Microsoft 365 Roadmap (item 579900): public preview for Dynamics 365 Sales customers planned for mid-December 2026, general availability June 2027
- **More info:** [Microsoft 365 Roadmap item 579900](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579900)

Sellers ask Sales Agent in plain language to create new CRM records, update existing information or delete records they no longer need, without leaving the conversation. The actions are off by default: an admin must turn them on per environment, and they respect the seller's existing CRM permissions. Requires Sales Agent connected to a supported CRM.

### Data Enrichment for CRM records
- **Status:** GA
- **Last change:** 2026-12-16, listed in the December 15, 2026 Copilot release notes
- **More info:** [AI-powered Data Enrichment for Contact, Opportunity, Lead, and Account records](https://learn.microsoft.com/en-us/dynamics365/sales/data-enrichment-agent-overview)

Links relevant customer emails and Teams meetings to account, contact and lead records and suggests updates to contact and lead fields such as job title, email address and phone numbers, with source citations. Sellers review and accept or reject each suggestion; admins can turn on automatic updates, which sellers can undo. It does not create new records. Works with Dynamics 365 Sales and supported CRMs.

### Declarative agents in Copilot Cowork
- **Status:** Preview
- **Last change:** 2026-11-17, announced at Ignite 2026, private preview through the Frontier program
- **More info:** [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)

Cowork can suggest tasks for and call declarative agents that an organization has built, so company agents become part of Cowork tasks. End users with a Microsoft 365 Copilot license get it through the Frontier program while it is in private preview.

### Dynamics 365 ERP data in Work IQ
- **Status:** Roadmap
- **Last change:** 2026-12-17, added to the Microsoft 365 Roadmap (item 580466), general availability planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 580466](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=580466)

Through Work IQ, Copilot Chat, Cowork and agents will be able to retrieve data from the most commonly used Dynamics 365 finance and operations entities in natural language. It gives users governed access to ERP data without opening the finance and operations apps.

### Dynamics 365 plugins in Copilot
- **Status:** GA
- **Last change:** 2026-12-02, Customer Service plugin in Cowork listed in the Copilot release notes as available after an admin enables it; 2026-11-17, Sales and ERP plugins generally available
- **More info:** [What's new in Copilot Cowork at Ignite 2026](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/whats-new-in-copilot-cowork-at-ignite-2026/4572242)

Plugins that bring Dynamics 365 Sales, Customer Service and finance and operations skills into Copilot Cowork, PowerPoint and Excel. The Sales plugin covers account briefs, pitch decks, business reviews, proposals and pipeline insights, and the ERP plugin adds finance skills such as month-end close support. The Customer Service plugin, delivered through the Service app, lets representatives in Cowork prioritize cases, get case briefs with SLA context, draft replies from knowledge articles and prepare escalations, with checkpoints before changes are written to Dynamics 365. Users need a Copilot license and access to the Dynamics 365 data.

### Expanded Context IQ
- **Status:** GA
- **Last change:** 2026-12-12, Microsoft 365 Roadmap item 570854 marked Launched, general availability November 2026
- **More info:** [Microsoft 365 Roadmap item 570854](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570854)

While writing a prompt, users can find and pick additional agents, skills and content sources to include, extending the existing Context IQ suggestions. It helps end users point Copilot at the right tools and files without leaving the prompt box.

### Export Copilot responses to Office and PDF
- **Status:** Roadmap
- **Last change:** 2026-12-02, added to the Microsoft 365 Roadmap, planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 582253](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582253)

Users can export a Copilot Chat response to Word, Excel, PowerPoint or PDF. The export is generated by the model, so the content is reshaped to fit the target format and can then be edited and shared like any other file. Planned for desktop and web.

### Fabric IQ grounding for Copilot
- **Status:** GA
- **Last change:** 2026-09-25, GA in Chat and Cowork
- **More info:** [Introducing the new Copilot with Home, Code and Autopilot](https://blogs.microsoft.com/blog/2026/09/25/introducing-the-new-copilot-with-home-code-and-autopilot/)

Fabric IQ grounds Copilot Chat and Cowork in trusted business data, including Power BI semantic models. Business users get answers based on governed data without leaving Copilot.

### Federated Copilot connector actions
- **Status:** GA
- **Last change:** 2026-12-11, connector write actions generally available in Copilot Chat and Cowork (Copilot connectors update of 10 December 2026); 2026-12-02, listed in the Microsoft 365 Copilot release notes of 1 December 2026
- **More info:** [Federated connectors overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/federated-connectors-overview)

Federated Copilot connectors, which read data from third-party services through MCP in real time, can now also create, update and delete data in those services from Copilot Chat, for example turning an email into an issue or updating a CRM record. Actions run with the user's own permissions, and each write or delete needs the user's approval (allow once, for the conversation, or always). Admins review a connector's tools and can disable it in the Microsoft 365 admin center; Researcher stays read-only.

### Full refresh of custom Copilot connector data sources
- **Status:** Roadmap
- **Last change:** 2026-12-06, on the Microsoft 365 Roadmap (ID 498910), planned for May 2027
- **More info:** [Microsoft 365 Roadmap item 498910](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=498910)

Admins and developers will be able to run a full refresh of a custom Copilot connector's data source through Microsoft Graph APIs. Items deleted in the source are removed during the full sync, so admins no longer need separate delete API calls to keep the index current.

### Generative UI responses
- **Status:** Roadmap
- **Last change:** 2026-12-05, added to the Microsoft 365 Roadmap, planned for December 2026 on desktop and web
- **More info:** [Microsoft 365 Roadmap item 581864](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581864)

Copilot will answer with more visual and interactive responses that are generated for the question, so users can explore information, compare options and take action from the response. Planned for Copilot on desktop and the web in the worldwide cloud.

### Google Workspace plugins for Copilot
- **Status:** GA
- **Last change:** 2026-12-03, plugins for Google Drive, Sheets, Tasks, Calendar and Contacts announced, available in the Copilot Plugin Catalog
- **More info:** [Expanding the availability of Copilot](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/expanding-the-availability-of-copilot/4578077)

Copilot plugins connect to Google Drive, Sheets, Tasks, Calendar and Contacts, so organizations that use Google Workspace can work with that content in Copilot. Admins and users find the plugins in the Copilot Plugin Catalog. It was announced together with the option to buy Copilot without a Microsoft 365 subscription.

### GPT-6.2 Sol and GPT-6.2 Astra models
- **Status:** Rolling out
- **Last change:** 2026-11-21, rolling out worldwide from 2026-11-20
- **More info:** [Available today: OpenAI's GPT-6.2 Sol and GPT-6.2 Astra in Microsoft Copilot](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/available-today-openais-gpt-6-2-sol-and-gpt-6-2-astra-in-microsoft-copilot/4574229)

Two new OpenAI models for Copilot. GPT-6.2 Sol is rolling out to eligible users in Copilot Chat, Copilot Cowork, Copilot Studio and Copilot in Word, Excel and PowerPoint. GPT-6.2 Astra is rolling out in Cowork and Copilot Studio, and Frontier users also get it in Copilot Chat and the Office apps. Admins manage model availability in the Microsoft 365 admin center.

### GPT-6.3 Astra model
- **Status:** Rolling out
- **Last change:** 2026-12-24, listed as generally available in Copilot Studio since 2026-12-16; 2026-12-17, available in Cowork, Word, Excel and PowerPoint; rolling out to Copilot Chat through Frontier
- **More info:** [Available today: OpenAI's GPT-6.3 Astra in Microsoft Copilot](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/available-today-openais-gpt-6-3-astra-in-microsoft-copilot/4583376)

OpenAI's GPT-6.3 Astra model is a model choice for eligible users in Copilot Cowork and Copilot in Word, Excel and PowerPoint, is generally available for agents in Copilot Studio, and comes to Copilot Chat through the Frontier program. Work IQ grounds it in the user's files, meetings, chats and business data. It uses usage-based billing, and admins control access and spending in the Microsoft 365 admin center.

### Grok models in Copilot
- **Status:** Rolling out
- **Last change:** 2026-12-15, rolling out beyond the Frontier program to more organizations
- **More info:** [Available today: Mistral Large 4 and more Grok availability in Microsoft Copilot](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/available-today-mistral-large-4-and-more-grok-availability-in-microsoft-copilot/4582112)

Grok models, offered with SpaceXSI as a Microsoft subprocessor, are a model choice in Copilot Chat, Copilot Cowork, Copilot in Word, Excel and PowerPoint, and Copilot Studio. They use usage-based billing paid with Copilot Credits. Admins decide in the Microsoft 365 admin center which users can use them.

### HR Documents and Policies plugin
- **Status:** GA
- **Last change:** 2026-12-01, rolled out in November 2026
- **More info:** [What's New in Microsoft Copilot | November 2026](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--november-2026/4576395)

A plugin for Cowork and Word that gives HR teams source-grounded answers about their own documents, drafts from approved templates and reviews files against guidance. It flags conflicts between policies and checks whether a document is ready to be signed or published.

### HubSpot connector in Researcher
- **Status:** Rolling out
- **Last change:** 2026-11-05, 2026-11-04, Researcher can use the HubSpot connector
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

Researcher can add HubSpot data to its responses through the HubSpot connector. End users use it for research that needs CRM data.

### Image generation in Cowork
- **Status:** GA
- **Last change:** 2026-12-18, Cowork now uses ChatGPT Images 2.6 for image generation
- **More info:** [What's new in Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/whats-new)

End users ask Cowork for an image in chat, and Cowork generates it and saves it to the conversation and their OneDrive output folder. It now uses ChatGPT Images 2.6. Where images are generated depends on the organization's OpenAI subprocessor setting, and no hosting option currently processes images in-country in Japan.

### In-app browsing in the Copilot desktop app
- **Status:** GA
- **Last change:** 2027-01-01, on by default for work accounts from early to late January 2027 (Message Center post MC1560922)
- **More info:** [Configure Microsoft Copilot policies](https://learn.microsoft.com/en-us/windows/client-management/configure-microsoft-copilot-policies)

Links that end users select in Copilot chat open inside the Copilot desktop app for Windows and Mac, next to the conversation, instead of in the default browser. It was off by default for work accounts and becomes on by default in January 2027. Admins turn it off with the BrowsingEnabled policy, and can use other policies to control site access, downloads and sign-in. Browser actions by Cowork have a separate policy.

### Learning agent in Microsoft 365 Copilot
- **Status:** Rolling out
- **Last change:** 2026-12-26, general availability of the personalized homepage and of the upskilling notifications in Teams moved from mid-December 2026 to mid-January 2027 according to Message Center posts MC1556094 and MC1556093, updated December 23 (Roadmap items 579904 and 579905 still show December 2026); 2026-12-16, personalized homepage and learning experience based on memory from Teams, chats, email and meeting transcripts added to the Microsoft 365 Roadmap (item 579904), planned for December 2026; 2026-12-01, admin-led Copilot onboarding announced: Frontier in December 2026, worldwide in January 2027; 2026-11-25, personalized AI upskilling notifications in Teams added to the Microsoft 365 Roadmap (item 579905): preview November 2026, general availability December 2026; 2026-11-21, AI upskilling tab, AI Skills Navigator playlists, starter prompts, prompt coaching and admin AI policy (Frontier) announced 2026-11-17
- **More info:** [Overview of Learning agent](https://learn.microsoft.com/en-us/viva/learning/learning-agent-overview)

An agent in Microsoft Copilot that gives employees personalized microlearning and structured learning paths, including Copilot upskilling tips, plans and assessments. An AI upskilling tab, AI Skills Navigator playlists and prompt coaching help users practice Copilot in their own work, personalized with Work IQ memory. The agent will also send Teams notifications with learning suggestions based on the user's role, Copilot adoption stage and usage. End users add it from the agent store, and admins deploy it in the Microsoft 365 admin center, assign training and, in Frontier, add their AI usage policy. A Microsoft Copilot license is needed, and Viva Learning Premium unlocks advanced features. Admins can also run guided Copilot onboarding with short, role-based activities on prompting, work scenarios and AI safety, tailored to each user's experience and license. The agent also shows each user a personalized homepage based on Copilot memory from Teams, chats, email and meeting transcripts.

### Microsoft 365 Insights Agent
- **Status:** GA
- **Last change:** 2026-12-01, rolled out in November 2026
- **More info:** [Microsoft 365 Insights Agent overview](https://learn.microsoft.com/en-us/plugins/insights-agent-overview)

An agent in Copilot Chat that answers plain-language questions about agent usage in the tenant, such as daily, weekly and monthly active users, retention, stickiness and growth, and compares two agents. Agent owners can also read ratings and verbatim feedback when an admin turns on Agent feedback sharing in the Microsoft 365 admin center. Included with a Microsoft 365 Copilot license; programmatic access through Work IQ uses Copilot Credits.

### Mistral Large 4 in Copilot Cowork
- **Status:** Preview
- **Last change:** 2026-12-14, available in Cowork for organizations in the Frontier program
- **More info:** [Use the Mistral AI Large model in Microsoft Online Services (Copilot Cowork)](https://learn.microsoft.com/copilot/implement/mistral-ai-large)

Mistral Large 4 is a model choice in Copilot Cowork for Frontier organizations, for those that want AI from a European provider. It is off by default: an AI or Global Administrator enables Mistral AI as an independent processor, then enables the model for users or groups, and sets up usage-based billing with Copilot Credits. Mistral's own terms apply instead of Microsoft's product terms, and it is not available in government or sovereign clouds.

### Office in Copilot
- **Status:** GA
- **Last change:** 2026-11-17, generally available in Chat and Cowork in the Copilot app
- **More info:** [Home: your starting place for work in the Microsoft Copilot app](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/home-your-starting-place-for-work-in-the-microsoft-copilot-app/4573945)

Word, Excel and PowerPoint are built into the Copilot app, so Copilot creates or updates real, editable documents, workbooks and presentations that people can coauthor and share. Files save to OneDrive and keep Microsoft 365 permissions, sensitivity labels and compliance controls. Used by end users with a Copilot license, with no metered usage for creating decks or spreadsheets.

### PagerDuty Copilot connectors
- **Status:** GA
- **Last change:** 2026-12-29, roadmap item 515161 marked as launched
- **More info:** [PagerDuty Schedules connector overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/pagerduty-schedules-overview)

Two connectors index PagerDuty on-call schedules and escalation policies, so users can ask Copilot or Microsoft Search who is on call or how an incident escalates. They respect PagerDuty permissions. Admins set them up in the Microsoft 365 admin center, and makers can use the content as knowledge in agents.

### People and organizational context in Work IQ
- **Status:** Rolling out
- **Last change:** 2026-11-21, people and org data, analytical reasoning and skills insights rolling out to GA through December 2026; organizational context in Frontier (announced 2026-11-16)
- **More info:** [Copilot that understands your organization: Introducing people and org context in Work IQ](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/copilot-that-understands-your-organization-introducing-people-and-org-context-in/4573356)

Copilot can answer questions about people and organizational structure using authoritative HR data, including standard and custom attributes, and can calculate counts, ratios, averages and rankings. Organizational skills insights show how skills are spread across teams. Admins bring in HR data through the Microsoft 365 Organizational Data Service or Copilot connectors. In Frontier, admins and HR specialists can add company terminology, attribute definitions and guidelines in the Workforce Insights Agent, which needs Microsoft 365 Copilot licenses.

### Plugin registry
- **Status:** GA
- **Last change:** 2026-12-15, generally available in Word, Excel, Teams, Cowork, SharePoint and the Copilot app; PowerPoint rolling out by the end of December 2026
- **More info:** [Your plugins, available across all apps](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/your-plugins-available-across-all-apps/4582076)

A unified catalog of Microsoft, partner and custom plugins for Copilot. IT approves and manages plugins centrally, and developers publish once to extend Copilot across supported experiences. A plugin installed in one Copilot app, such as Cowork, is also available in Word, Excel, PowerPoint and Copilot in SharePoint.

### Record in the Microsoft 365 Copilot mobile app
- **Status:** GA
- **Last change:** 2026-12-16, listed in the December 15, 2026 Copilot release notes
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

Users with a Microsoft 365 Copilot license can record in-person conversations or voice notes of up to 120 minutes in the Copilot mobile app for iOS and Android, from the + menu in the prompt box or by long-pressing Dictate. Recording continues in the background, the audio is stored in the user's OneDrive, and Copilot Chat returns a transcript and summary.

### Researcher output formats
- **Status:** GA
- **Last change:** 2026-12-16, listed in the December 15, 2026 Copilot release notes
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

Users can export a Researcher report to PowerPoint, PDF, an infographic or an Audio Overview, next to the existing Word and Pages outputs, which get an updated design. It saves converting a research report by hand before sharing or presenting it.

### Rich entity cards for connector results
- **Status:** Rolling out
- **Last change:** 2026-10-27, listed in Copilot release notes
- **More info:** [Release Notes for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes)

Results from Copilot connectors in Search appear as entity cards with metadata instead of plain text links. End users can see more about an item before opening it.

### Salesforce in Copilot
- **Status:** Preview
- **Last change:** 2026-12-27, general availability targeted for January 30, 2027 (Message Center post MC1603749); 2026-12-11, documented as the Salesforce connector (Copilotforce), an admin-published federated connector for Copilot Chat and Cowork in public preview; on the Microsoft 365 Roadmap (item 583107) for January 2027; 2026-11-17, public preview announced
- **More info:** [Salesforce connector (preview) - Copilotforce](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/salesforce-admin-published-federated-connector)

A plugin that brings Salesforce account, opportunity and pipeline context into Copilot Cowork, with more than 38 prebuilt sales skills. Sales users work with Salesforce data without leaving Copilot. Admins control which plugins are available. Admins set it up in the Microsoft 365 admin center under Copilot > Connectors with a Salesforce External Client App. It uses the Salesforce beta MCP server, reads and writes live CRM data with each user's own Salesforce permissions, and asks for confirmation before saving changes.

### Separate Copilot conversations across Edge tabs
- **Status:** Roadmap
- **Last change:** 2026-12-18, added to the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 583361](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=583361)

Copilot in Microsoft Edge keeps a separate conversation per browser tab, so end users can have several conversations open at once. Switching tabs shows the conversation that belongs to that tab, and tabs opened from an existing tab or a Copilot conversation keep that conversation. Page context capabilities do not change.

### Service Agent in Microsoft 365
- **Status:** Roadmap
- **Last change:** 2026-11-25, added to the Microsoft 365 Roadmap: preview December 2026, general availability December 2027
- **More info:** [Microsoft 365 Roadmap item 577829](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=577829)

An agent that handles customer service questions around the clock, grounded in company knowledge, Microsoft 365 data and connected CRM systems. Managers onboard it with knowledge sources, communication guidelines and escalation rules, choose semi or fully autonomous mode, and can review its activity, reasoning and performance. A CRM is optional. It is built on Agent 365 and Work IQ.

### SharePoint Server Copilot connector
- **Status:** GA
- **Last change:** 2026-12-29, roadmap item 513284 marked as launched
- **More info:** [SharePoint Server connector overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/sharepoint-server-overview)

Indexes documents and site pages from an on-premises SharePoint Server farm, so users can find them in Copilot and Microsoft Search with their existing permissions. Admins need the Microsoft Graph connector agent and one connection per web application. The content can be used in declarative agents, but not as a knowledge source in Copilot Studio.

### Skills Recorder in Edge
- **Status:** Roadmap
- **Last change:** 2026-12-10, on the Microsoft 365 Roadmap: preview December 2026, general availability March 2027
- **More info:** [Microsoft 365 Roadmap item 582978](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582978)

Users teach Copilot Cowork a repeatable browser task by doing it once in Microsoft Edge. Skills Recorder turns the recorded actions into a personal skill that the user can review, save and later ask Cowork to run.

### Slack Copilot connector
- **Status:** Preview
- **Last change:** 2026-12-17, announced in private preview, no general availability date
- **More info:** [Find the Right People, Expertise, Context, and Decisions with Copilot](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/find-the-right-people-expertise-context-and-decisions-with-copilot/4582460)

A Microsoft 365 Copilot connector that brings Slack messages and threads into Copilot, so users can catch up on discussions and decisions that happened in Slack. It is in private preview. Admins enable the connector, and users need a Microsoft 365 Copilot license and access in Slack.

### Tableau Copilot connector
- **Status:** Rolling out
- **Last change:** 2026-11-19, listed in the November 17, 2026 release notes
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

A Copilot connector for Tableau lets end users ask Copilot about Tableau dashboards and visualizations and get explanations of the data. Permissions from Tableau still apply, so users only see content they can already access. Admins set up the connector.

### Today
- **Status:** Preview
- **Last change:** 2026-11-17, private preview through the Frontier program
- **More info:** [Home: your starting place for work in the Microsoft Copilot app](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/home-your-starting-place-for-work-in-the-microsoft-copilot-app/4573945)

Today surfaces an end user's priorities across mail, calendar, Teams chats, meetings and Cowork tasks, in the Copilot app and in Outlook. It prepares drafts and scheduling changes for the user to review and approve. Today Brief is included with a Microsoft 365 Copilot license, and Today Feed uses Copilot Credits.

### Trello Copilot connector
- **Status:** GA
- **Last change:** 2026-12-16, listed in the December 15, 2026 Copilot release notes
- **More info:** [Trello connector overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/trello-overview)

A Copilot connector that brings Trello boards and cards into Microsoft 365 Copilot, so users can find and work with project information without switching tools. Admins set up the connector in the Microsoft 365 admin center.

### Usage-based billing default for Copilot Business
- **Status:** Roadmap
- **Last change:** 2026-12-11, start moved from 2026-12-01 to Microsoft FY27 Q3 (January to March 2027), announced 2026-11-03; 2026-10-01, effective date moved from 2026-11-02 to 2026-12-01
- **More info:** [November 2026 announcements - Partner Center](https://learn.microsoft.com/en-us/partner-center/announcements/2026-november)

From Microsoft FY27 Q3 (January to March 2027), usage-based billing is on by default for new Microsoft 365 Copilot Business licenses bought through CSP, with a default limit of 4,000 Copilot Credits per user per month that admins can change. Not available at first in several markets.

### Usage-based billing models in Chat and Office
- **Status:** GA
- **Last change:** 2026-12-18, Microsoft 365 Roadmap item 571400 marked as launched in December 2026: models with usage-based billing are selectable in the Chat model selector
- **More info:** [Understand usage-based billing and cost management for Copilot Credits](https://learn.microsoft.com/en-us/copilot/plan/usage-based-billing-overview-copilot-credits)

Users with a Microsoft 365 Copilot license who reach a model usage limit in Copilot Chat or in Word, Excel and PowerPoint can switch to Auto at no extra cost, or keep their chosen model and pay with Copilot Credits if usage-based billing is on for them. A credits icon shows when the current experience is metered, and the prompt /cost shows session usage. Admins allow it through the service "Models with usage-based billing in Chat and Office" in a spending policy and allocate credits; users who use up their credits can request more from their admin.

### Work IQ agent capabilities
- **Status:** Roadmap
- **Last change:** 2026-12-06, roadmap items updated on 4 December 2026: Retrieve, Upload, Human in the loop, A2A and MCP long-running tasks and elicitation, custom agents and third-party calls, and federated connectors planned for January 2027; Execute (recipes) planned for February 2027
- **More info:** [Microsoft 365 Roadmap: Work IQ](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=Work%20IQ)

A set of planned Work IQ capabilities for developers and agent builders. Agents will be able to retrieve Microsoft 365 content and context, upload files to Microsoft 365 locations, run reusable recipes that combine tools and actions, and pause for a person's input or approval. A2A and MCP tasks will support long-running work with progress tracking and cancellation, and can ask for missing information or authorization and then resume. Work IQ will also call custom agents and third-party tools, and use federated connectors to reach more enterprise data.

### Work IQ API declarative agent access
- **Status:** Rolling out
- **Last change:** 2026-10-27, listed in Copilot release notes
- **More info:** [Work IQ overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/)

Developers get programmatic access to first-party and tenant-defined declarative agents through the Work IQ endpoint, so their own apps can call those agents.

### Work IQ API usage-based billing
- **Status:** Rolling out
- **Last change:** 2026-10-27, listed in Copilot release notes (Roadmap ID 559017)
- **More info:** [Work IQ overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/)

Developers can call Work IQ endpoints (A2A, MCP and REST) from their own agents and apps without a pre-assigned Microsoft 365 Copilot license. Usage is billed in Copilot Credits per request, based on the agents and models invoked. Admins manage the cost in the Microsoft 365 admin center.

### Work IQ context enhancements
- **Status:** Preview
- **Last change:** 2026-12-16, public preview for Copilot Studio agents and the Work IQ MCP server, billed in Copilot Credits
- **More info:** [Now available: Work IQ context enhancements for agents](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/now-available-work-iq-context-enhancements-for-agents/4583052)

Gives custom agents built on Work IQ the same document understanding that Copilot uses, including Markdown, images, thumbnails, summaries and lookups inside a file. Developers and makers get better answers from SharePoint and OneDrive content without building their own processing. Available to agents built in Copilot Studio and through the Work IQ MCP server, billed in Copilot Credits for customers with a Microsoft 365 Copilot license. Deeper context for sites, chats, meetings and email is planned later, without dates.

### Work IQ dynamic skills
- **Status:** Preview
- **Last change:** 2026-12-12, on the Microsoft 365 Roadmap (item 570869) with preview from October 2026 and general availability planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 570869](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570869)

Agents built on Work IQ choose the most relevant skills for each request at run time, instead of using a fixed set. Makers and developers get agents that pick the right procedure for the task without extra configuration.

### Work IQ enterprise profiles
- **Status:** Roadmap
- **Last change:** 2026-12-17, planned date moved from December 2026 to January 2027; 2026-12-12, added to the Microsoft 365 Roadmap (item 579901), planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 579901](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579901)

New Work IQ paths (/people/me, /people/byEmail and /people/byObjectId) let the Work IQ MCP server read the full Microsoft 365 profile of any user in the organization. Developers and agent builders use it to give agents richer people context in their answers.

### Work IQ listen capability
- **Status:** Preview
- **Last change:** 2026-12-05, Microsoft 365 Roadmap item 570867 dated: preview December 2026, general availability January 2027; 2026-11-17, announced at Ignite 2026
- **More info:** [What's new in Work IQ at Ignite 2026: agents that get work done](https://techcommunity.microsoft.com/blog/microsoft_365blog/whats-new-in-work-iq-at-ignite-2026-agents-that-get-work-done/4572219)

Agents that use Work IQ can react to events, such as a new message or a business event, without a person starting the conversation and without polling for updates. Makers and developers use it to build proactive agents.

### Work IQ memory for agents
- **Status:** Roadmap
- **Last change:** 2026-12-17, added to the Microsoft 365 Roadmap (item 578869), preview December 2026, general availability January 2027
- **More info:** [Microsoft 365 Roadmap item 578869](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=578869)

A new Work IQ MCP path, /memory/me/coreMemories, lets authorized agents read a user's Copilot memory profile, so agents can give more personal answers. At launch the profile includes custom instructions, saved memories, relevant work account data and memories derived from chat history. Used by developers and agent builders.

### Work IQ plugin for ChatGPT
- **Status:** GA
- **Last change:** 2026-11-19, available in the ChatGPT plugin directory, announced at Ignite 2026
- **More info:** [What's new in Work IQ at Ignite 2026: agents that get work done](https://techcommunity.microsoft.com/blog/microsoft_365blog/whats-new-in-work-iq-at-ignite-2026-agents-that-get-work-done/4572219)

A Work IQ plugin brings Microsoft 365 work context, such as mail, meetings and files, into ChatGPT for ChatGPT Business and Enterprise customers. Users install it from the ChatGPT plugin directory, and Work IQ permissions and tenant policies still apply. A similar plugin for Anthropic is announced as coming soon.

### Work IQ real-time transcription for meetings and calls
- **Status:** Roadmap
- **Last change:** 2026-11-25, added to the Microsoft 365 Roadmap: preview December 2026, general availability January 2027
- **More info:** [Microsoft 365 Roadmap item 572674](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=572674)

Authorized apps and agents can read the transcript of a supported Teams meeting or call while it is in progress, through Work IQ and the Model Context Protocol (MCP). Developers combine the live conversation with business data for things like recommendations, support assistance and action-item capture. It uses an active Teams transcript, needs the right permissions and consent, and does not start transcription by itself.

### Work IQ REST endpoint tools
- **Status:** GA
- **Last change:** 2026-12-12, Microsoft 365 Roadmap item 570868 marked Launched, general availability November 2026
- **More info:** [Microsoft 365 Roadmap item 570868](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570868)

Agents can use supported REST endpoints as tools through governed Work IQ integrations. Developers and makers use it to connect agents to services that do not offer an MCP server, while admins keep control through Work IQ governance.

### Workforce Insights Agent
- **Status:** Roadmap
- **Last change:** 2026-12-06, on the Microsoft 365 Roadmap (ID 515145), planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 515145](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=515145)

An agent in Microsoft 365 Copilot that gives admins a workspace to set organizational definitions, data descriptions and business context, and to check how Copilot reasons over them for questions about people and the organization. The goal is more accurate answers from organizational data. The settings will first apply to some Copilot experiences and later to all of them.

### Workforce requests in Microsoft 365 Copilot
- **Status:** GA
- **Last change:** 2026-11-27, listed as launched on the Microsoft 365 Roadmap
- **More info:** [Microsoft 365 Roadmap item 581992](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581992)

Dynamics 365 Workforce Engagement Management connects to Microsoft 365 Copilot through MCP tools. Supervisors can list and filter time-off, shift-swap and shift-bid requests they may access, open a request to see scheduling context, and approve or reject pending time-off requests in natural language if they have the reviewer permission.

### Zendesk Ticket Copilot connector
- **Status:** GA
- **Last change:** 2026-12-16, listed in the December 15, 2026 Copilot release notes
- **More info:** [Zendesk Ticket Microsoft 365 Copilot connector overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/zendesk-ticket-overview)

Indexes Zendesk tickets so support teams can search, summarize and triage them in Microsoft 365 Copilot and Microsoft Search. It respects Zendesk permissions, syncs users, organizations and groups, and crawls every 15 minutes (incremental) and daily (full). Attachments are not indexed. An AI administrator deploys it from the Microsoft 365 admin center.

### Zoom Meetings Copilot connector
- **Status:** GA
- **Last change:** 2026-12-17, listed as available in the Microsoft Copilot blog
- **More info:** [Zoom Meetings connector](https://learn.microsoft.com/microsoft-365/copilot/connectors/zoom-connector)

A Copilot connector that indexes Zoom meeting transcripts, meeting details, key points, summaries and cloud recording links, so meeting owners can ask Copilot about their Zoom meetings. Only the original meeting owner can see the content, and webinars, meeting chat and local recordings are not indexed. An AI administrator sets it up in the Microsoft 365 admin center and needs a paid Zoom Business or Enterprise plan with cloud recording.

## Retired / replaced

| Feature | Date | Successor | More info |
|---|---|---|---|
| Notebooks in Microsoft 365 Copilot | 2026-11-17 | Copilot Workspaces | [Copilot Notebooks is now Copilot Workspaces](https://support.microsoft.com/en-us/microsoft-365-copilot/copilot-notebooks-to-copilot-workspaces) |
| GPT 5.5 model in Cowork | 2026-11 | GPT 6.1 Sol | [What's new in Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/whats-new) |
| GPT 5.6 Terra model in Cowork | 2026-11 | None named | [What's new in Copilot Cowork](https://learn.microsoft.com/en-us/copilot/cowork/whats-new) |
