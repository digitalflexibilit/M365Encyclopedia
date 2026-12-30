# Copilot Studio

Last updated: 2026-12-30

## Current features

### Agent accounts
- **Status:** Preview
- **Last change:** 2026-12-10, the Copilot Studio blog says any eligible organization can now give supported agents an account in the Frontier preview; the Learn page notes availability in the European Economic Area, where the agent shows in Teams only if Teams is licensed separately; 2026-11-21, public preview planned for December 2026, after the Frontier preview
- **More info:** [Give your agent an account (Microsoft Copilot) (Frontier)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-account)

A maker gives an agent its own Microsoft Entra account, mailbox and presence in Teams and the directory, so people can email, chat with and @mention it like a colleague. The agent keeps one shared memory across everyone it works with. During the Frontier preview it needs an early release cycle environment, admin activation in the Microsoft 365 admin center and the Power Platform admin center, Frontier enrollment and one Microsoft 365 Frontier for AI Teammates license per agent. Makers need Microsoft 365 E5 with Agent 365 or Microsoft 365 E7.

### Agent management Power Platform API
- **Status:** GA
- **Last change:** 2026-06, build 2026.6.3
- **More info:** [Copilot Studio Platform build 2026.6.3](https://learn.microsoft.com/en-us/power-platform/released-versions/copilotstudio/2026.6.3)

New Power Platform API endpoints let admins and developers create, update, list, get and delete agents and read agent components. Authorization failures now return HTTP 403.

### Agent node in workflows
- **Status:** Rolling out
- **Last change:** 2026-11-25, agent-generated files (PDF, Word, Excel, PowerPoint, CSV) as workflow outputs, general availability December 3, 2026 (roadmap item 580865); 2026-11-19, listed in the November 17, 2026 release notes (roadmap items 562222 and 566998)
- **More info:** [Add an agent node to a workflow (Microsoft Copilot)](https://learn.microsoft.com/microsoft-copilot-studio/workflows-experience/agent-node-workflow)

Makers add an agent node to a workflow so one step can reason over data, call tools and return a response. It is useful when a workflow needs judgment, for example classifying or summarizing input before the next action. The node can also return files the agent creates, such as PDF, Word, Excel, PowerPoint and CSV, so later steps can email them, save them to SharePoint or OneDrive or attach them to records. This works with inline and published agents.

### Apps in Copilot Studio
- **Status:** GA
- **Last change:** 2026-11-19, app creation generally available, announced at Ignite 2026; 2026-10-07, public preview
- **More info:** [Microsoft Ignite 2026: Introducing Dynamics 365 in Copilot](https://www.microsoft.com/en-us/dynamics-365/blog/business-leader/2026/11/17/microsoft-ignite-2026-introducing-dynamics-365-in-copilot/)

Makers describe an app in natural language and Copilot Studio generates a draft that they refine in conversation, with access to the underlying code. Apps sit next to workflows and agents so one solution can combine an interface, repeatable steps and an agent. Apps run on Copilot Managed Runtime.

### Claude Fable 5.1 model
- **Status:** GA
- **Last change:** 2026-09-23, available in Copilot Cowork and Copilot Studio
- **More info:** [Introducing the new Copilot with Home, Code and Autopilot](https://blogs.microsoft.com/blog/2026/09/25/introducing-the-new-copilot-with-home-code-and-autopilot/)

Makers can select Anthropic Claude Fable 5.1 as a model for agents in Copilot Studio, next to other frontier models.

### Code node in workflows
- **Status:** Roadmap
- **Last change:** 2026-11-25, announced: general availability on December 1, 2026
- **More info:** [Microsoft 365 Roadmap item 580866](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=580866)

Makers add a Code node to run Python as a step in a Copilot Studio workflow, for logic that expressions and connectors cannot handle, such as data transforms, regex, file parsing and conversion (for example PDF to text, CSV or XML). The code can be generated from a natural-language description or written by hand. It runs in a Microsoft-managed sandbox without outbound calls and consumes Copilot Credits.

### Connected agents
- **Status:** Preview
- **Last change:** 2026-10, Foundry and Microsoft 365 Agents SDK agents added, A2A agents in preview
- **More info:** [Connected agents overview (Microsoft Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-add-other-agents)

A primary agent on the Microsoft Copilot harness can delegate requests to connected agents: other Copilot Studio agents, Microsoft Foundry agents, Microsoft 365 Agents SDK agents and, in preview, remote agents over the Agent2Agent (A2A) protocol. Makers add them from the Add a connected agent dialog on the Build tab, and the orchestrator routes requests based on each agent's name and description. Usage consumes Copilot Credits.

### Continue using retired models
- **Status:** GA
- **Last change:** 2026-10, up to 30 days on the retired model after an automatic upgrade
- **More info:** [Continue using a retired AI model](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-retired-model)

When Copilot Studio upgrades the default model, makers can keep an agent on the retired model for up to 30 days. They turn on Continue using retired models under Settings, Model, and can switch between the retired and upgraded model during that period. It applies to agents on the standard harness and gives makers time to test before support for the old model ends.

### Copilot Studio MCP
- **Status:** GA
- **Last change:** 2026-11-14, listed in the October 2026 Copilot Studio release notes
- **More info:** [Connect to Microsoft Copilot Studio with MCP](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/copilot-studio-mcp)

Copilot Studio MCP brings Copilot Studio tools into MCP-compatible clients such as Visual Studio Code and GitHub Copilot CLI. The client starts the Microsoft-published @microsoft/copilot-studio-mcp npm package, the maker signs in and picks an environment, and can then create, test, deploy and monitor agents and workflows from that tool. Used by makers and developers.

### Custom pronunciation for voice agents
- **Status:** Preview
- **Last change:** 2026-12-29, general availability announced for January 29, 2027 (Message Center post MC1609301 of December 28)
- **More info:** [Add custom pronunciations to a voice agent (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/voice-custom-pronunciation)

Makers define how a voice agent says brand names, product names, acronyms and technical terms, with a phonetic (IPA) or "sounds like" spelling in the voice settings. It works for basic voice agents and for real-time agents that use the GPT-5-Chat (Preview) model, on the standard harness. Items can be imported from a CSV file, up to 2,500 per language, and take effect after training and publishing the agent.

### Customer Conversation harness
- **Status:** GA
- **Last change:** 2026-12-10, general availability announced in the Copilot Studio blog; the Learn page no longer carries a preview label; 2026-11-12, listed in What's new in Copilot Studio for October 2026
- **More info:** [Agents powered by the Customer Conversation harness overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/overview-customer-conversation)

Makers build customer-facing agents, called Customer Assist Agents, that answer questions and resolve issues over voice and chat. The harness uses specialized sub-agents, each with its own escalation path to a human representative, for example through Teams Phone, email or a live agent. Agents can be published on a website or given a phone number. Usage is billed in Copilot Credits.

### Foundry IQ knowledge for agents
- **Status:** GA
- **Last change:** 2026-10-07, generally available
- **More info:** [Connect to Foundry IQ from an agent (GitHub Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/foundry-iq-connect)

Makers connect an agent built with the GitHub Copilot harness to a Foundry IQ knowledge base from Azure AI Foundry, added as a tool. One knowledge base can be reused across agents, answers include citations, and private networking is supported. Each agent can have one Foundry IQ connection.

### GPT-5 Mini fine-tuned model
- **Status:** GA
- **Last change:** 2026-06, enabled by default in build 2026.6.3
- **More info:** [Copilot Studio Platform build 2026.6.3](https://learn.microsoft.com/en-us/power-platform/released-versions/copilotstudio/2026.6.3)

A fine-tuned GPT-5 Mini model is enabled by default and can be selected in the Copilot Studio interface by makers.

### Hooks for agents
- **Status:** Preview
- **Last change:** 2026-10-07, preview for agents using the GitHub Copilot harness
- **More info:** [Hooks (GitHub Copilot) (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/hooks-overview)

A hook runs a workflow every time a lifecycle event fires, such as session start, user prompt, before or after a tool call, or an error. Makers use hooks to add context, block or change a tool call, redact results or log activity. Only the pre tool use event can block an action.

### Knowledge source controls for agents
- **Status:** GA
- **Last change:** 2026-11-12, listed in What's new in Copilot Studio for October 2026
- **More info:** [Choose knowledge sources for agents built in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/choose-knowledge-sources)

Admins use the Knowledge sources for agents setting in the Power Platform admin center to decide which knowledge sources makers can add: uploaded documents, SharePoint and OneDrive, and public websites, each on its own. Blocking document uploads does not block files from SharePoint or OneDrive. Endpoint filtering can allow or deny specific SharePoint sites or websites.

### Local development and CLI publishing
- **Status:** Preview
- **Last change:** 2026-12-10, the CLI is documented as the msagent CLI (preview), which takes a project from an empty folder to a deployed agent from the terminal; 2026-11-17, public preview
- **More info:** [msagent CLI command reference (preview)](https://learn.microsoft.com/en-us/microsoft-365/copilot-managed-runtime/developer/agents/cli/command-reference)

Makers and developers build Copilot Studio agents and workflows locally with their own development tools, keep them under version control in GitHub and deploy them to Copilot Studio with the msagent CLI. The CLI handles sign-in, environment selection, creating and pulling agent projects and deployments, with JSON output for scripts. It is the first iteration of pro-code authoring on Copilot Managed Runtime.

### MCP and A2A client channels
- **Status:** Preview
- **Last change:** 2026-11-12, listed in What's new in Copilot Studio for October 2026; early release cycle environments only
- **More info:** [Connect clients to your agent with the MCP and A2A channels (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/publication-channels-mcp-agent-to-agent)

A published agent can be exposed as a remote Model Context Protocol (MCP) server or as an Agent2Agent (A2A) agent, so IDEs, tools and other orchestrators can call it. Clients sign in with Microsoft Entra ID on behalf of the user, and Copilot Studio checks that the user has access to the agent. An admin or maker creates an app registration with the Copilot Studio delegated permissions first.

### MCP apps
- **Status:** Preview
- **Last change:** 2026-12-10, preview announced in the Copilot Studio blog
- **More info:** [Use MCP apps in Copilot Studio (Microsoft Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/mcp-apps)

An MCP server connected to an agent as a tool can provide an interactive user interface for a tool, which is shown inside the conversation. The app can call tools and read resources on its MCP server and runs in a sandboxed iframe with content security policy limits. Makers or developers declare a UI resource for the tool following the MCP Apps standard. It works in Microsoft Copilot and Copilot Studio preview chat, not in Teams or web chat.

### MCP tools in workflows
- **Status:** GA
- **Last change:** 2026-12-16, listed in the December 15, 2026 Copilot release notes
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

Makers can add MCP-compliant tools to Copilot Studio workflows to connect business systems, knowledge sources and custom actions. The same MCP integration can be reused across agents and workflows instead of being built separately for each.

### Memory for agents
- **Status:** GA
- **Last change:** 2026-12-10, general availability confirmed in the Copilot Studio blog; 2026-12-06, general availability rolling out (November 2026 Copilot Studio what's new)
- **More info:** [Memory (Microsoft Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/memory-overview)

Agents powered by the Microsoft Copilot harness remember a person's role, preferences, corrections and ongoing work across conversations and automated runs, so users don't need to repeat themselves. Memories are short notes kept per user account, and each person can see only their own. The agent treats memories as background, not instructions, and follows the current conversation when they conflict. Agents with their own account use shared memory instead.

### Microsoft Copilot harness
- **Status:** GA
- **Last change:** 2026-11-17, generally available, announced at Ignite 2026
- **More info:** [Harnesses in Copilot Studio](https://learn.microsoft.com/microsoft-copilot-studio/harnesses-overview)

The Microsoft Copilot harness is the runtime for reasoning-heavy agents and workflows in Copilot Studio. It breaks a goal into steps, calls connectors, knowledge, MCP tools and connected agents, recovers when a step fails, and creates and edits Word, Excel, PowerPoint and PDF files in a sandbox. Makers choose it when they create an agent, and usage is billed in Copilot Credits.

### Mistral Large 4 in Copilot Studio
- **Status:** GA
- **Last change:** 2026-12-24, listed as generally available since 2026-12-07 for agents on the Microsoft Copilot harness
- **More info:** [Model availability in Copilot Studio (Microsoft Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-model-availability)

Makers can select Mistral Large 4 as the model for agents on the Microsoft Copilot harness. The Mistral provider setting is off by default: an admin accepts Mistral's terms in the Microsoft 365 admin center, and a Power Platform admin also allows the provider's models per environment or environment group. Mistral works as an independent processor under its own terms. Usage is billed in Copilot Credits. Replaces Mistral Medium 3.5 in Copilot Studio.

### Model retirement lifecycle
- **Status:** GA
- **Last change:** 2026-12-20, upcoming retirements listed: GPT Chat Latest (Oct 2026) on 23 December 2026 and Claude Sonnet 4.6 on 15 January 2027 (standard harness); Claude Sonnet 4.6 on 1 February 2027 and Claude Opus 4.8, Claude Opus 5, Claude Sonnet 5 and GPT-6 Sol on 15 February 2027 (Microsoft Copilot harness)
- **More info:** [Model availability in Copilot Studio (Microsoft Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-model-availability)

Microsoft aims to keep each model in Copilot Studio for six months after general availability and gives 60 days' notice before a retirement. The documentation lists each retiring model with its date and replacement, for example Claude Sonnet 5.5 for Claude Sonnet 4.6 and GPT-6.2 Sol for GPT-6 Sol on the Microsoft Copilot harness. Makers test agents on the replacement model before the date; on the standard harness some retirements allow up to 30 more days on the old model. Used by makers and admins.

### Per-agent operations analytics
- **Status:** GA
- **Last change:** 2026-06, build 2026.6.3
- **More info:** [Copilot Studio Platform build 2026.6.3](https://learn.microsoft.com/en-us/power-platform/released-versions/copilotstudio/2026.6.3)

Agent operations analytics shows per-agent, over-time metrics, with health reported as error rate. Makers and admins use it to monitor agents.

### Privacy statement link for agents
- **Status:** Preview
- **Last change:** 2026-11-14, listed in the October 2026 Copilot Studio release notes
- **More info:** [Configure a privacy statement link for Microsoft Copilot Studio agents (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-privacy-statement-link)

A Power Platform admin sets a link to the organization's privacy policy per environment, and it is shown at the start of agent conversations. The URL can be set, but the message shown to users cannot be changed. Applies to agents on the standard harness.

### Review panel
- **Status:** GA
- **Last change:** 2026-10-07, generally available
- **More info:** [Review agent readiness and status in Microsoft Copilot Studio (GitHub Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-status)

The Review panel in the top menu bar lists blocking issues and warnings while a maker builds an agent, such as data policy blocks or missing sign-in. Each issue has an explanation and an action, and shows when an organization policy causes the restriction.

### Service principal owner for workflows
- **Status:** Roadmap
- **Last change:** 2026-12-29, added to the roadmap for GCC (January 2027, item 583878) and GCC High (February 2027, item 583879); worldwide planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 580863](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=580863)

A Copilot Studio workflow can be owned by a service principal (a Microsoft Entra app registration) instead of a named user. This keeps production workflows running when the person who built them leaves or changes role.

### Shared skills marketplace
- **Status:** Preview
- **Last change:** 2026-11-14, listed in the October 2026 Copilot Studio release notes
- **More info:** [Manage and delete skills in an agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-manage)

Makers can browse and add skills that admins or skill owners shared through the marketplace, and share their own skills with specific people, groups or the whole organization. Recipients are notified when a shared skill is updated and can choose to move to the new version. Applies to agents on the Microsoft Copilot harness.

### Sharing controls for agents with embedded maker credentials
- **Status:** GA
- **Last change:** 2026-12-06, listed in the November 2026 Copilot Studio what's new
- **More info:** [Configure sharing agents with embedded maker credentials](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-sharing-agents-embedded-maker-credentials)

An environment setting in the Power Platform admin center that stops shared agents from running actions with the maker's own credentials. In "All sharing allowed" mode, makers are warned about unsafe connections; in "Safe sharing enforced" mode, an unsafe agent can't be newly shared or published. Admins set it per environment under Settings, Features, and it does not unshare existing agents.

### Success criteria for workflow agents
- **Status:** Preview
- **Last change:** 2026-12-06, preview listed in the November 2026 Copilot Studio what's new, for inline agents in early release cycle environments
- **More info:** [Set success criteria for workflow agents (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/workflows-experience/agent-success-criteria)

Makers write one or more measurable outcomes, such as "the reply includes the order number and a delivery date", for an agent node in a workflow. After each run, the agent's work is checked against each criterion and marked passed, failed or not measurable, with a reason. Makers review single runs in Activity and the pass rate over 7, 14 or 28 days in Monitor. Checks are AI-generated and use Copilot Credits.

### Task agents
- **Status:** Preview
- **Last change:** 2026-12-06, listed in the November 2026 Copilot Studio what's new; available in early release cycle environments
- **More info:** [Use task agents (Microsoft Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/task-agents-overview)

An agent powered by the Microsoft Copilot harness can hand a focused assignment, such as independent research, analysis of one document or a review of a draft, to a task agent and use the result. Makers guide when to delegate through the agent's instructions or a skill, so they don't need to build and publish a separate connected agent for each assignment. Each task agent has its own context window, shares the parent's tools and workspace, and can run in parallel with others. Task agents can increase Copilot Credit consumption.

### Teams Phone Agent integration for voice agents
- **Status:** GA
- **Last change:** 2026-12-06, general availability for agents on the Customer Conversation harness and the standard harness, with Japan added as a supported region for the standard harness (November 2026 Copilot Studio what's new)
- **More info:** [Integrate voice agents with Teams Phone Agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/voice-teams-phone-agent)

Organizations connect a Copilot Studio voice agent to Teams Phone Agent so callers are handed off to it for specialized tasks such as billing, prescription refills or order status. Makers publish the agent to the Teams Phone Agent channel, and admins assign it to a dial key or voice command in the Teams admin center, with tags to pass transfer targets. It needs Copilot Studio tenant and user licenses and the right Teams Phone licenses. Admins can turn off the channel in the Power Platform admin center.

### Triggers for autonomous agents
- **Status:** GA
- **Last change:** 2026-12-30, channels such as Teams, Copilot and web apps are now set up as triggers (Learn page of 2026-12-29), and GCC High is planned for February 2027 (Microsoft 365 Roadmap item 583883); 2026-12-20, the Learn page no longer carries a preview label and adds a Runs in option per trigger (new chat each run or same session); 2026-11-12, listed in What's new in Copilot Studio for October 2026
- **More info:** [Add triggers to an agent (Microsoft Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-add-event-trigger)

Makers add triggers so an agent built on the Microsoft Copilot harness runs on its own when an event happens, such as a new SharePoint item, an incoming email or a scheduled time. For each trigger the maker chooses whether every run starts a new conversation or continues the same session, so the agent can build on earlier runs. After publishing, the maker activates the agent for themselves or shares it so others run it with their own credentials and edit only the trigger options the maker allows. Triggers also replace the separate Channels page: makers add a "Chat with the agent" trigger to make the agent available in Teams or Copilot. Usage is billed in Copilot Credits through the hosting environment.

### Upgrade agents to the Microsoft Copilot harness
- **Status:** Preview
- **Last change:** 2026-11-14, listed in the October 2026 Copilot Studio release notes
- **More info:** [Upgrade agents to the Microsoft Copilot harness (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/upgrade-to-github-copilot-from-standard-harness)

Makers can ask Copilot Studio to move an existing agent from the standard harness to the Microsoft Copilot harness. Instructions, tools and prompts are carried over, topics are rebuilt as skills or workflows, and a migration report shows what came over, what needs attention and what was skipped. Agents on the new harness use usage-based billing in Copilot Credits.

### WhatsApp channel through Azure Communication Services
- **Status:** Retiring
- **Last change:** 2026-11-14, new connections closed since 2026-10-23
- **More info:** [Publish an agent to WhatsApp](https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-whatsapp)

Publishes a Copilot Studio agent to WhatsApp through Azure Communication Services. Since 23 October 2026 no new WhatsApp connections can be made through this channel, whatever the agent's creation date. Agents connected before that date keep working.

### Windows 365 for Agents in the Microsoft Copilot harness
- **Status:** Roadmap
- **Last change:** 2026-11-17, preview in the Microsoft Copilot harness planned for December 2026; Windows 365 for Agents becomes eligible for Copilot Credits
- **More info:** [Windows 365 at Ignite 2026: Introducing new Cloud PC capabilities for people, agents and IT](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-365-at-ignite-2026-introducing-new-cloud-pc-capabilities-for-people-agen/4570006)

Makers can give an agent a Windows 365 Cloud PC as a computer-use tool, so it can work in apps and websites that have no API. It already works in the standard harness, and a preview for the Microsoft Copilot harness starts in December 2026. Usage can be billed through Copilot Credits.

### Work IQ in Copilot Studio
- **Status:** GA
- **Last change:** 2026-11-12, generally available and added by default to new agents on the GitHub Copilot harness; Business apps workload stays in preview
- **More info:** [Work IQ in Microsoft Copilot Studio (GitHub Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-work-iq)

Work IQ grounds an agent in the user's work context from SharePoint, OneDrive, Outlook mail, Teams, Calendar and People, and can take actions. Makers keep or clear whole workloads; write operations are on by default within the organization's permissions and policies. The Business apps workload, with context from Dynamics 365 and Power Apps, is a preview workload that makers turn on in the agent settings. Usage is billed in Copilot Credits.

### Workflow co-owners
- **Status:** Roadmap
- **Last change:** 2026-12-29, added to the roadmap for GCC (January 2027, item 583880) and GCC High (February 2027, item 583881); worldwide planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 580864](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=580864)

Makers can share a Copilot Studio workflow with other users as co-owners, from the workflows page or the designer. Before sharing, the maker reviews the connections the workflow uses. Co-owners can view, edit, manage and run the workflow.

## Retired / replaced

| Feature | Date | Successor | More info |
|---|---|---|---|
| Mistral Medium 3.5 in Copilot Studio | 2026-11-30 | Mistral Large 4 in Copilot Studio | [Model availability in Copilot Studio (Microsoft Copilot)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-agent-model-availability) |
