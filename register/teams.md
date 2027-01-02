# Microsoft Teams

Last updated: 2027-01-02

## Current features

### Activity in other accounts and orgs
- **Status:** Preview
- **Last change:** 2026-12-15, Microsoft 365 Roadmap item 577901 plans general availability for February 2027, including GCC, GCC High and DoD
- **More info:** [Activity in other accounts and orgs (Preview)](https://learn.microsoft.com/en-us/microsoftteams/activity-in-other-accounts-orgs)

A panel in the Teams sidebar collects activity notifications from the other accounts and organizations a user is signed in to. Users preview and open chats and channels from another tenant in a separate window without switching the main window, and can pin up to three tenants to the sidebar. Available in Teams for Windows and Mac.

### Add tag members to channels automatically
- **Status:** Rolling out
- **Last change:** 2026-12-01, rolling out (Microsoft 365 Roadmap status changed from in development); 2026-11-26, on the Microsoft 365 Roadmap, in development
- **More info:** [Microsoft 365 Roadmap item 577174](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=577174)

Team owners can link channels to a tag, so people added to the tag automatically become members of those channels. It keeps channel membership in line with changing groups and reduces manual work.

### Agent recommendations for apps used in your organization
- **Status:** GA
- **Last change:** 2026-12-08, listed in Teams admin release notes (December 2, 2026)
- **More info:** [Manage recommended agents for existing applications in Teams](https://learn.microsoft.com/en-us/microsoftteams/agents-existing-applications)

Admins see, in the Teams admin center under Manage apps, Teams agents for third-party applications that users already sign in to with their work accounts. They can make a recommended agent available to or install it for everyone, chosen groups or recent users of the application, and optionally add future users automatically. Recommendations are off by default and use Microsoft Purview Audit sign-in data after the admin gives consent.

### Agent response streaming in all conversation types
- **Status:** GA
- **Last change:** 2026-10-28, streaming extended from one-on-one chats to group chats, channels and meeting chats
- **More info:** [Teams Platform Developer Announcements](https://learn.microsoft.com/en-us/microsoftteams/platform/developer-announcements)

Agents built for Teams can now stream their reply while it is generated, in every conversation type. Users see informative updates under the message the agent is replying to. Developers update to the latest Teams SDK, or set `replyToId` when using the REST API outside one-on-one chats.

### Agentic Users
- **Status:** GA
- **Last change:** 2026-12-05, listed as generally available in the Teams What's New roundup for October to December 2026; 2026-11-17, public preview announced at Ignite 2026
- **More info:** [What's New in Microsoft Teams | October - December 2026](https://techcommunity.microsoft.com/blog/microsoftteamsblog/whats-new-in-microsoft-teams--october---december-2026/4572650)

Agents get their own Microsoft Entra account, so they join teams under their own name with an accountable owner. People can find them, add them to chats, channels and meetings, and @mention them like colleagues, and agents can contribute proactively within organizational limits. Admins approve agents, set their access, review their activity in Microsoft Agent 365 and can disable them. Developers build them with the Teams SDK from an agent blueprint.

### AI Interpreter for Teams events
- **Status:** Roadmap
- **Last change:** 2026-12-12, on the Microsoft 365 Roadmap (item 576711), planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 576711](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=576711)

Brings real-time AI speech interpretation from Interpreter to town halls and webinars. Organizers choose the supported languages for the event, and attendees listen in their preferred language instead of reading translated captions.

### AI Workflows in the Workflows app
- **Status:** Rolling out
- **Last change:** 2026-11-05, 2026-11-04, Copilot-powered scheduled prompt templates in Workflows
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

Users get Copilot-powered scheduled prompt templates in the Workflows app on Windows and Mac. Admins control access in Teams app management settings, and the feature is off unless the Workflows app is enabled.

### AI-generated meeting memory
- **Status:** Roadmap
- **Last change:** 2026-12-09, on the Microsoft 365 Roadmap (formerly AI-generated meeting archive): preview and general availability planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 558933](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=558933)

For meetings where intelligent recap was on, Teams stores an AI-generated meeting memory file so Copilot and Facilitator can keep answering questions about the meeting after the transcript expires or when no transcript was saved. Admins can set how long the meeting memory file is kept. Uses Copilot in Teams meetings.

### AI-generated values in workflow fields
- **Status:** Roadmap
- **Last change:** 2027-01-01, rollout planned from mid to late January 2027 (Message Center post MC1602135); 2026-12-05, added to the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 582564](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582564)

When building a workflow in the Workflows app in Teams, users can describe in plain language what a supported field should contain. AI fills in the value when the workflow runs, using information from earlier steps, so users do not have to pick the right dynamic content by hand.

### Allowed external meeting bots
- **Status:** Roadmap
- **Last change:** 2026-12-05, allow list (item 580451) moved to March 2027; 2026-11-25, allow list (item 580451) and bot detection and activity reports (item 582050) added to the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 580451](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=580451)

Admins can set a list of external meeting bots, such as notetakers, that may join meetings hosted in the organization, and block all other bots or send them to the lobby. Allowed bots are treated as regular external participants and meeting policies apply. A report in the Teams admin center will show detected external bots and their meeting access.

### Alternative text for images from OneDrive and SharePoint
- **Status:** Rolling out
- **Last change:** 2026-11-14, rolling out in November 2026
- **More info:** [Microsoft 365 Roadmap item 571687](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=571687)

Users can add alternative text to images they share in Teams from OneDrive and SharePoint. Screen reader users then get a description of the image.

### Ask Copilot from Search on mobile
- **Status:** GA
- **Last change:** 2026-12-03, roadmap status changed to launched; 2026-11-12, roadmap status changed to rolling out, November 2026
- **More info:** [Microsoft 365 Roadmap item 571299](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=571299)

In Teams mobile, typing in the search bar shows an option to ask Copilot next to the search results, and Ask Copilot on the results page turns the query into a Copilot conversation with follow-up questions.

### Audio announcement for recording and transcription
- **Status:** GA
- **Last change:** 2026-12-30, listed in the Teams admin release notes; the roadmap item still shows rolling out; 2026-12-16, Microsoft 365 Roadmap item 559609 rolling out, December 2026
- **More info:** [Audio announcements for recording and transcription](https://learn.microsoft.com/en-us/microsoftteams/manage-meeting-recording-options#audio-announcements-for-recording-and-transcription)

Admins can turn on a policy that plays an audio announcement in a meeting when recording or transcription starts, for the whole tenant or specific groups. It makes sure all participants, including those not watching the screen, know the meeting is being recorded or transcribed. Available in worldwide, GCC, GCC High and DoD clouds. It is off by default, with separate settings in the meeting policy and, for one-to-one VoIP calls, the calling policy. Whether a user hears it depends on that user's own policy.

### Automatic recording and transcription choices follow policy
- **Status:** GA
- **Last change:** 2026-12-23, Microsoft 365 Roadmap item marked as launched; 2026-11-14, rolling out in November 2026
- **More info:** [Microsoft 365 Roadmap item 570468](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570468)

In Meeting options, organizers only see the automatic recording and transcription choices that their meeting policies allow. A new "Record only" choice starts recording automatically without transcription. If policy turns off both recording and transcription, the automatic setting is hidden.

### Automatic recording indicator for call queue calls on mobile
- **Status:** GA
- **Last change:** 2026-12-23, Microsoft 365 Roadmap item marked as launched, December 2026
- **More info:** [Microsoft 365 Roadmap item 578867](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=578867)

When an organization automatically records call queue calls, Teams on iOS and Android shows that recording and transcription started automatically and cannot be stopped. Call queue agents get the same information on mobile as on desktop.

### Breakout rooms on Teams Rooms on Android
- **Status:** GA
- **Last change:** 2026-12-23, Microsoft 365 Roadmap item marked as launched; 2026-12-02, roadmap status changed to rolling out, December 2026
- **More info:** [Microsoft 365 Roadmap item 569447](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=569447)

A Teams Rooms on Android device can be assigned to a breakout room and moved between the main meeting and breakout rooms like other participants. This helps organizers run breakout sessions that include people in a meeting room.

### Call history upgrade in the Calls app
- **Status:** Rolling out
- **Last change:** 2026-12-31, rollout to complete by late January 2027 (MC1485056 and MC1484013)
- **More info:** [Microsoft 365 Roadmap item 570843](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570843)

The Teams Calls app keeps up to 3,000 call records or 6 months of history, whichever comes first, instead of 100 records. A missed call and its voicemail appear as one entry. Users with several phone lines get a separate history tab per line (roadmap item 570962).

### Connect meetings to existing Planner plans
- **Status:** Roadmap
- **Last change:** 2026-12-03, on the Microsoft 365 Roadmap, general availability planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 561490](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=561490)

Teams meetings create a Planner plan for meeting tasks automatically. With this change, users can link a meeting to an existing Planner plan instead, so tasks from a series of meetings about one project are tracked in one plan.

### Consecutive interpretation in Interpreter
- **Status:** GA
- **Last change:** 2026-12-17, Microsoft 365 Roadmap item 557180 marked as launched; 2026-12-01, rolled out in November 2026
- **More info:** [Manage Interpreter agent for your organization](https://learn.microsoft.com/microsoftteams/interpreter-agent-teams)

A turn-based Interpreter mode for Teams meetings: after each speaker finishes, Interpreter speaks the translation for everyone, which suits small bilingual discussions of up to 50 people. The organizer turns it on in Teams desktop and picks two languages, and all participants hear the interpretation without their own Copilot license. The organizer needs a Microsoft Copilot license, and usage is billed in Copilot Credits.

### Coordinated meetings on Teams Rooms on Android
- **Status:** Roadmap
- **Last change:** 2026-12-09, on the Microsoft 365 Roadmap, planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 569420](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=569420)

Paired Teams Rooms on Android devices and Android-based touch boards can work together in one hybrid meeting, with coordinated join and leave and collaboration across front-of-room displays and touch boards. Applies to worldwide and government clouds.

### Copilot and AI controls for meetings
- **Status:** Roadmap
- **Last change:** 2027-01-02, details from Message Center post MC1532253: preview late January to early February 2027, general availability mid to late February 2027; 2026-12-12, general availability moved from January to February 2027, preview stays January 2027; 2026-12-10, preview moved from December 2026 to January 2027, general availability stays January 2027; 2026-12-09, on the Microsoft 365 Roadmap: preview December 2026, general availability January 2027
- **More info:** [Microsoft 365 Roadmap item 577399](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=577399)

Meeting organizers get more control over who can turn on and use Copilot and other AI features in a meeting, and IT admins get a simpler policy model to govern AI in meetings and in post-meeting experiences. The aim is more predictable administration for compliance and governance scenarios. The Copilot meeting policy is replaced by two policies: MeetingAI for whether AI is available, and TranscriptionWithMeetingAI for whether transcription starts with it. Existing settings are converted automatically, but scripts that set the Copilot policy must be updated.

### Copilot Chat after a call in Queues
- **Status:** Rolling out
- **Last change:** 2026-10-27, listed in Copilot release notes
- **More info:** [Release Notes for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes)

In the Recap tab of a recorded call queue call in the Queues app, users can open Copilot Chat to summarize the call and ask questions about it. Available on Windows and Mac, and the user needs Copilot.

### Copilot summary of new chat messages
- **Status:** Roadmap
- **Last change:** 2026-12-12, on the Microsoft 365 Roadmap (item 501201), planned for May 2027
- **More info:** [Microsoft 365 Roadmap item 501201](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=501201)

When a user has missed many messages in a chat, Copilot automatically summarizes the new messages so they can catch up without reading them all. Requires a Microsoft 365 Copilot license.

### Custom admin roles in the Teams admin center
- **Status:** Rolling out
- **Last change:** 2026-12-31, listed in the Teams What's New post for October to December 2026, without rollout dates
- **More info:** [What's New in Microsoft Teams | October - December 2026](https://techcommunity.microsoft.com/blog/microsoftteamsblog/whats-new-in-microsoft-teams--october---december-2026/4572650)

Admins create custom roles with granular permissions for managing Teams policies, so that delegated administrators only get the access they need. This adds to the built-in Teams administrator roles.

### Custom blocked file types for Weaponizable File Protection
- **Status:** GA
- **Last change:** 2026-12-23, Microsoft 365 Roadmap item marked as launched; 2026-12-04, Microsoft 365 Roadmap item marked as rolling out, general availability December 2026
- **More info:** [Microsoft 365 Roadmap item 571298](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=571298)

Admins can choose which file types Weaponizable File Protection blocks in Teams, or keep the Microsoft-recommended default list. It lets organizations match file blocking to their own security requirements.

### Custom recording and transcription notifications for calls
- **Status:** Rolling out
- **Last change:** 2026-11-19, listed in the November 17, 2026 release notes (roadmap item 567302)
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

Admins can customize part of the notification text that users see when a call is recorded or transcribed. Organizations use it to add their own privacy or compliance wording. Available on Windows and Mac.

### Decline a call with a message on mobile
- **Status:** Rolling out
- **Last change:** 2026-12-08, Microsoft 365 Roadmap item rolling out, December 2026
- **More info:** [Microsoft 365 Roadmap item 577176](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=577176)

From the incoming call screen in Teams on mobile, users can decline a call and send the caller a predefined message at the same time, for example that they are unavailable or will call back.

### Default meeting templates
- **Status:** Rolling out
- **Last change:** 2026-11-12, roadmap status changed to rolling out, November 2026
- **More info:** [Microsoft 365 Roadmap item 576609](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=576609)

Admins set meeting settings, including protection settings, that apply automatically when users schedule a Teams meeting from Outlook or the Teams calendar. Organizers then do not need to set meeting options by hand. Only organizers with a Teams Premium license can use default meeting templates.

### Desk utilization analytics in the Teams Pro Management portal
- **Status:** GA
- **Last change:** 2026-12-09, roadmap status changed to launched, December 2026; 2026-12-03, rolling out
- **More info:** [Microsoft 365 Roadmap item 570648](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570648)

Teams admins see utilization analytics for bookable desks in the Teams Pro Management portal, like the analytics for meeting rooms. A desk needs at least one associated peripheral device and a Teams Shared Space or Teams Shared Space - Single Space license.

### Detect third-party apps capturing meeting audio
- **Status:** Roadmap
- **Last change:** 2026-12-15, added to the Microsoft 365 Roadmap (item 582982), general availability planned for March 2027 (worldwide and GCC)
- **More info:** [Microsoft 365 Roadmap item 582982](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582982)

Teams admins can turn on detection of third-party applications on participants' devices that capture Teams meeting audio. Participants are made aware of possible unauthorized audio capture, which helps organizations protect sensitive conversations.

### Event chat for large-audience events in government clouds
- **Status:** Roadmap
- **Last change:** 2026-12-17, added to the Microsoft 365 Roadmap, planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 573625](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=573625)

Attendees of events with more than 1,000 people, or of any event optimized for a large audience, can chat with each other in a public event chat in GCC, GCC High and DoD. This brings the event chat that worldwide tenants have to the US government clouds.

### Event group chat on Teams Rooms on Android
- **Status:** GA
- **Last change:** 2026-12-08, listed in Teams admin release notes (December 2, 2026)
- **More info:** [Release notes for Microsoft Teams admin features](https://learn.microsoft.com/en-us/officeupdates/teams-admin)

During webinars and structured meetings, organizers, co-organizers and presenters can open the private event group chat for event management from a Teams Rooms on Android device, and switch to a separate chat with attendees. Available in rooms with a Teams Rooms Pro license.

### Event Highlights
- **Status:** Roadmap
- **Last change:** 2026-12-27, rollout planned for late January 2027 (Message Center post MC1605704); 2026-12-02, added to the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 581727](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581727)

After a large event (previously called a town hall), organizers can use AI to create highlights from the event transcript and publish them from the event details in the Events app. The highlights contain a summary, key topics, relevant questions and answers, and speaker information if supplied, and organizers can edit them before publishing. Published highlights replace the event details, so attendees and people who missed the event can catch up without the full recording. It is for customers with Microsoft 365 Copilot.

### Event registrations up to 20,000
- **Status:** Roadmap
- **Last change:** 2026-12-11, timeline updated: preview January 2027, general availability February 2027; 2026-11-25, timeline updated 2026-11-23: preview mid to late December 2026, general availability January 2027
- **More info:** [Microsoft 365 Roadmap item 574110](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=574110)

Registration capacity for town halls and webinars grows with the event's attendee capacity. Organizers with Teams Enterprise can allow up to 3,000 registrations and those with Attendee Capacity Packs up to 20,000. Large webinars with registration do not support broadcast-style streaming. Admins assign capacity packs in the Teams admin center.

### Expanded Markdown support
- **Status:** Roadmap
- **Last change:** 2027-01-02, preview early to mid-January 2027, general availability early February to late March 2027 (Message Center post MC1562278); 2026-12-17, preview January 2027, general availability moved to February 2027, now also for GCC, GCC High and DoD; 2026-11-26, on the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 576199](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=576199)

The Teams compose box will accept more Markdown syntax, so users can structure and format messages while typing Markdown. Planned for Teams on Windows, Mac and web. Users can switch between Markdown and rich text and preview a message before sending.

### Explicit consent for phone (PSTN) participants
- **Status:** Rolling out
- **Last change:** 2027-01-02, coverage of Copilot planned from mid to late January 2027, until mid-February in government clouds (Message Center post MC1593027); 2026-12-05, explicit consent in one-to-one PSTN calls rolling out (item 577543, December 2026); coverage of Copilot added to the Microsoft 365 Roadmap (item 582700), planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 582700](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582700)

When an explicit consent policy applies, people who join a Teams call or meeting by phone hear a prompt and press 1 to consent and speak or 2 to decline and stay muted. This now works in one-to-one PSTN calls, and one decision will cover recording, transcription and Copilot, so participants are not asked again in the same call. Admins set it in the Teams calling and meeting policies.

### Explicit mode for Information Barriers in Teams
- **Status:** Preview
- **Last change:** 2026-11-17, public preview announced at Ignite 2026
- **More info:** [Microsoft 365 Copilot and AI Agent readiness and resiliency with SharePoint Content Governance](https://techcommunity.microsoft.com/blog/spblog/microsoft-365-copilot-and-ai-agent-readiness-and-resiliency-with-sharepoint-cont/4573034)

Admins can convert a team that uses Information Barriers in implicit mode to explicit mode. This gives admins direct control over which segments a team is associated with, instead of deriving them from team membership.

### Express face enrollment
- **Status:** Roadmap
- **Last change:** 2026-11-13, roadmap item updated, planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 570846](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570846)

Users who opt in can create a face profile with their camera during eligible Teams meetings. Teams Rooms can then recognize them in the room, which improves recaps and Copilot. Admins can turn the feature on or off for the organization.

### Express voice enrollment
- **Status:** Rolling out
- **Last change:** 2026-11-19, listed in the November 17, 2026 release notes (roadmap item 537269)
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/copilot/microsoft-365/release-notes)

Users can opt in to create a voice profile from audio captured in their Teams meetings, from the Recognition tab in Teams settings, instead of recording a separate enrollment. The voice profile helps Teams identify speakers in transcripts and recaps. Admins can turn the feature on or off. Available on Windows and Mac.

### External messaging limits for onmicrosoft.com tenants
- **Status:** GA
- **Last change:** 2026-12-31, documented on Microsoft Learn; the Teams What's New post still describes the limits as upcoming
- **More info:** [Limits and specifications for Microsoft Teams](https://learn.microsoft.com/en-us/microsoftteams/limits-specifications-teams#messaging)

Organizations that only use their default onmicrosoft.com domain are subject to limits on outbound external Teams messages, to reduce spam and phishing. When a limit is reached, users may temporarily be unable to message external people; internal messages are not affected. Admins avoid these limits by adding a custom domain.

### External presenters in event group chat
- **Status:** Roadmap
- **Last change:** 2026-12-11, added to the Microsoft 365 Roadmap, preview February 2027, general availability March 2027
- **More info:** [Microsoft 365 Roadmap item 573706](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=573706)

The event group chat, a private chat for organizers, co-organizers and presenters of an event or structured meeting, will also include presenters from outside the organization. This helps the event team coordinate with external speakers before and during the event. Applies to Teams on desktop, Mac, iOS and Android.

### Facilitator answers open questions
- **Status:** Roadmap
- **Last change:** 2026-11-13, roadmap item updated, planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 558341](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=558341)

Facilitator, the Copilot agent in Teams meetings, detects questions that nobody answers and offers to look them up with web search. A participant selects Yes and Facilitator shares the answer in the meeting.

### Facilitator follow-up mode
- **Status:** Roadmap
- **Last change:** 2026-12-22, preview and general availability moved from December 2026 to April 2027; 2026-11-14, added to the Microsoft 365 Roadmap, planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 566523](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=566523)

Users can keep chatting with Facilitator in a meeting without @mentioning it in every message. Facilitator is the Copilot agent that takes notes and helps run Teams meetings.

### Facilitator for in-person meetings in Teams Rooms
- **Status:** Rolling out
- **Last change:** 2026-12-31, launched for Teams Rooms on Windows and rolling out on Android according to the roadmap; the Teams What's New post still calls it public preview
- **More info:** [Microsoft 365 Roadmap item 560318](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=560318)

People in a meeting room add Facilitator with one tap on the room console, and it captures notes, decisions and action items of an in-person meeting. Notes appear on the room display and are deleted if nobody shares them. Requires Teams Rooms Pro. The Android version is roadmap item 560700.

### Facilitator in GCC
- **Status:** Rolling out
- **Last change:** 2026-12-22, rolling out in GCC (announced 2026-12-21)
- **More info:** [Facilitator in Microsoft Teams meetings](https://support.microsoft.com/en-us/teams/copilot/facilitator-in-microsoft-teams-meetings)

Facilitator, the Copilot agent in Teams meetings, becomes available to US government customers in GCC. It writes real-time notes that participants can edit together, summarizes decisions and open questions, answers questions in the meeting chat and shows an agenda timer.

### Facilitator in Teams mobile with speaker attribution
- **Status:** Rolling out
- **Last change:** 2026-12-16, roadmap status changed to rolling out, December 2026; 2026-11-25, added to the Microsoft 365 Roadmap, planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 579864](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579864)

Users start Facilitator from their phone to take notes during an in-person conversation. Facilitator transcribes the discussion, shows who said what, and produces notes, a summary and follow-up actions.

### Facilitator scam alerts
- **Status:** Rolling out
- **Last change:** 2026-11-12, roadmap status changed to rolling out
- **More info:** [Microsoft 365 Roadmap item 573450](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=573450)

When Facilitator is in a meeting, its Protection skill checks the transcript for signs that someone outside the organization is trying to trick participants into sharing sensitive information. If it detects an attempt, participants see a warning with options to end the meeting or temporarily restrict information sharing. Teams desktop on Windows and Mac.

### File upload and download authentication for agents
- **Status:** Rolling out
- **Last change:** 2026-11-20, announced as action required: code changes available now, new RSC manifest permissions from 2027-01-15, deadline 2027-03-01
- **More info:** [Send and receive files using bot](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/bots-filesv4)

Changes how Teams agents (bots) authenticate when they send and receive files, to align with OneDrive and SharePoint authentication requirements. Developers must update the agent code and declare additional resource-specific consent (RSC) permissions in the app manifest, which become available on 15 January 2027. Agents that are not updated by 1 March 2027 can no longer upload or download files.

### GitHub app in Teams
- **Status:** GA
- **Last change:** 2026-10-23, new app combines GitHub notifications and GitHub Copilot
- **More info:** [Turn GitHub notifications into code with GitHub Copilot in Microsoft Teams](https://techcommunity.microsoft.com/blog/microsoftteamsblog/turn-github-notifications-into-code-with-github-copilot-in-microsoft-teams/4566408)

The new GitHub app in Teams brings GitHub notifications and GitHub Copilot into Teams so developers can act on notifications from chat. Replaces GitHub (deprecated), the legacy app, which is retired on 16 November 2026.

### Granular Conditional Access for meetings
- **Status:** Rolling out
- **Last change:** 2026-11-14, rolling out in November 2026
- **More info:** [Microsoft 365 Roadmap item 571879](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=571879)

Admins can apply Microsoft Entra Conditional Access policies to selected Teams meetings instead of all meetings. Participants must meet the policy requirements before they can join, which helps protect sensitive meetings.

### Impersonation protection for meetings
- **Status:** Rolling out
- **Last change:** 2026-11-14, rolling out in November 2026
- **More info:** [Microsoft 365 Roadmap item 573157](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=573157)

Teams detects possible impersonation by meeting participants or organizers and shows warnings and risk indicators. This helps users recognize suspicious identities before or while they join a meeting. No user action is needed to turn it on.

### Improved device settings on Teams Rooms on Android
- **Status:** Roadmap
- **Last change:** 2026-11-27, on the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 581965](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581965)

The on-device admin settings on Teams Rooms on Android get a clearer structure, grouping and navigation. Admins can find and change device settings from the console more easily.

### In-room attendee recognition on Teams Rooms on Android
- **Status:** Roadmap
- **Last change:** 2026-12-01, added to the Microsoft 365 Roadmap, planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 581892](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581892)

In meetings on Teams Rooms on Android with Cloud IntelliFrame, Teams recognizes enrolled people in the room, adds them to the meeting roster and frames them on camera, so remote attendees see who is present. Users enroll a face profile in Teams settings, the organization must allow facial recognition, and a Teams Rooms Pro license is needed.

### IntelliFrame AI data channel for intelligent cameras
- **Status:** Roadmap
- **Last change:** 2026-12-06, on the Microsoft 365 Roadmap (ID 564969), planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 564969](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=564969)

On Teams Rooms on Windows with certified AI-capable cameras, IntelliFrame processes video on the camera itself. Remote participants get faster active speaker framing, people recognition with name labels and more responsive meeting views, also on weak networks. Requires a Teams Rooms Pro license.

### Intelligent call delegation
- **Status:** Preview
- **Last change:** 2026-12-01, rolled out to public preview in November 2026
- **More info:** [Manage Intelligent call delegation in Microsoft Teams](https://learn.microsoft.com/microsoftteams/intelligent-call-delegation)

An AI voice agent answers a user's incoming Teams calls, asks why the caller is calling, routes urgent calls through, sends suspected spam to voicemail and can schedule follow-ups through Microsoft Bookings. Users monitor calls live and get a summary afterwards. Admins control it with Intelligent call delegation policies in the Teams admin center. Users need a Microsoft Copilot license, and usage is billed in Copilot Credits through a spending policy.

### Intelligent insights for meeting quality
- **Status:** GA
- **Last change:** 2026-12-08, listed in Teams admin release notes (December 2, 2026)
- **More info:** [Release notes for Microsoft Teams admin features](https://learn.microsoft.com/en-us/officeupdates/teams-admin)

AI-based insights in the Teams admin center show IT admins emerging meeting quality patterns, which users and locations are affected, likely causes and recommended actions. This helps admins find and fix meeting quality problems earlier.

### Intelligent recap without saving the transcript
- **Status:** GA
- **Last change:** 2026-11-12, roadmap status Launched, October 2026
- **More info:** [Microsoft 365 Roadmap item 558286](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=558286)

Organizers can choose in meeting options, before or during the meeting, to generate the intelligent recap without keeping the transcript after the meeting. The AI summary stays available, but chapters, topics, mentions and audio recap may not. Uses Copilot in Teams meetings.

### Interactive slides in PowerPoint Live
- **Status:** Rolling out
- **Last change:** 2026-12-01, rolled out in November 2026
- **More info:** [What's New in Microsoft Copilot | November 2026](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/what%E2%80%99s-new-in-microsoft-copilot--november-2026/4576395)

Meeting attendees can explore interactive content in a PowerPoint Live presentation on their own, such as a project timeline or a dashboard, without changing what the presenter or others see.

### Keep calls visible in a separate window on the web
- **Status:** Rolling out
- **Last change:** 2026-11-04, listed in Teams release notes
- **More info:** [Release notes for Microsoft Teams](https://learn.microsoft.com/en-us/officeupdates/teams-admin)

In Teams for the web and the Teams PWA, a call can open in a simplified window that stays on top of other content when the user leaves or hides the browser tab. End users can keep an eye on the call while they work in other tabs.

### Malicious URL protection
- **Status:** Rolling out
- **Last change:** 2026-11-17, near-real-time detection of malicious QR codes in messages rolling out
- **More info:** [Malicious URL protection in Microsoft Teams](https://learn.microsoft.com/microsoftteams/malicious-url-protection-teams)

Teams checks URLs in chats, channels and meeting messages, including URLs embedded in QR codes, against threat intelligence and shows a warning to the sender and all recipients when a link looks malicious. It warns but does not block links on click. It is part of Teams baseline protection with no extra license, and admins of existing tenants can turn it off or on under Messaging settings in the Teams admin center.

### Manage call groups on mobile
- **Status:** Rolling out
- **Last change:** 2026-12-08, Microsoft 365 Roadmap item rolling out, December 2026
- **More info:** [Microsoft 365 Roadmap item 578860](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=578860)

Users can create and manage their call group in Teams on mobile: add or remove members, set how the group rings, and choose to forward incoming calls to the group or ring them at the same time.

### Meeting shared files
- **Status:** Roadmap
- **Last change:** 2026-12-09, on the Microsoft 365 Roadmap: preview January 2027, general availability February 2027
- **More info:** [Microsoft 365 Roadmap item 570427](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570427)

Users add relevant files and links to a Teams meeting, and Teams shares them with all participants automatically. AI in the meeting, such as the Facilitator agent, uses these files as targeted grounding to answer questions. Available in Teams for Windows, Mac and the web.

### Meeting timers in Teams Rooms on Windows
- **Status:** Roadmap
- **Last change:** 2026-11-27, on the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 581893](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581893)

A shared countdown timer for meetings in Microsoft Teams Rooms on Windows. People start, pause, resume or cancel it from the room touch console, and the countdown shows on the front-of-room display and in participants' meeting views. Requires a Teams Rooms Pro license.

### Microsoft 365 Copilot in Teams workflows
- **Status:** Roadmap
- **Last change:** 2026-12-26, rollout planned from late January to late February 2027 according to Message Center post MC1602122 of December 21 (Roadmap item 582104 shows January 2027); 2026-12-05, added to the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 582104](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582104)

Users can add Microsoft 365 Copilot steps to workflows in Teams, from templates or custom workflows, to summarize information, generate content and transform data. Human review steps can be added to keep people in control.

### Natural language workflow creation in the Workflows app
- **Status:** Roadmap
- **Last change:** 2026-12-12, added to the Microsoft 365 Roadmap (item 583104), planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 583104](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=583104)

When building a workflow from scratch in the Teams Workflows app, users describe what they want to automate and AI drafts the workflow steps. The user then reviews and adjusts the steps before saving.

### NDI switchboard for events and meetings
- **Status:** Rolling out
- **Last change:** 2026-12-31, listed in the Teams What's New post for October to December 2026
- **More info:** [Microsoft 365 Roadmap item 573453](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=573453)

Event producers send individual Teams video feeds as separate NDI (Network Device Interface) sources to their production software from one switchboard. It works in Teams events and structured meetings.

### New meeting controls
- **Status:** Rolling out
- **Last change:** 2026-11-21, becoming broadly available (announced 2026-11-19)
- **More info:** [New Teams meeting controls experience](https://adoption.microsoft.com/en-us/microsoft-teams/new-meeting-controls-experience/)

A redesigned meeting toolbar keeps common actions within reach and separates Leave from the other controls. End users can pin, unpin and rearrange controls to personalize the toolbar, and the full set of controls is easier to browse.

### New sharing panel in meetings
- **Status:** Roadmap
- **Last change:** 2026-12-03, on the Microsoft 365 Roadmap: preview January 2027, general availability February 2027, including GCC, GCC High and DoD
- **More info:** [Microsoft 365 Roadmap item 502520](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=502520)

A redesigned sharing panel in Teams meetings makes common tasks such as sharing a window simpler and makes the other sharing options and file sharing easier to find. It is the default place to find and share content in a meeting.

### Onboarding workflow for new team members
- **Status:** Rolling out
- **Last change:** 2026-12-01, rolling out (Microsoft 365 Roadmap status changed from in development); 2026-11-26, on the Microsoft 365 Roadmap, in development
- **More info:** [Microsoft 365 Roadmap item 573452](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=573452)

When people join a team, they are automatically added to the channels that are relevant to them. It helps team owners onboard new members without adding them to channels by hand.

### Open channels at last read message
- **Status:** Roadmap
- **Last change:** 2026-11-25, added to the Microsoft 365 Roadmap, planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 579890](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579890)

In Teams desktop, users can choose to open channels at the last message they read instead of the newest message. This makes it easier to catch up on busy channels without losing their place.

### Pause all notifications
- **Status:** Rolling out
- **Last change:** 2026-10-07, feature listed
- **More info:** [Release notes for Microsoft Teams](https://learn.microsoft.com/en-us/officeupdates/teams-admin)

Users can temporarily pause all notifications without changing saved notification settings.

### Pause and resume screen sharing
- **Status:** Roadmap
- **Last change:** 2026-12-09, roadmap item updated: preview January 2027, general availability moved from January to February 2027; 2026-12-03, added to the Microsoft 365 Roadmap
- **More info:** [Microsoft 365 Roadmap item 582049](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582049)

Presenters in a Teams meeting can pause their screen share, change the content privately and resume from the sharing toolbar, without stopping and restarting the share. Attendees keep seeing the last frame while sharing is paused. Available in Teams for Windows and Mac.

### Personal message reminders
- **Status:** Rolling out
- **Last change:** 2026-11-12, roadmap status changed to rolling out, November 2026
- **More info:** [Microsoft 365 Roadmap item 565869](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=565869)

Users set private reminders on chat and channel messages, manage them in a Reminders view and get a notification when they are due. Available on desktop, web, Mac, iOS and Android, in worldwide and government clouds.

### Phishing detection in Teams chats
- **Status:** Rolling out
- **Last change:** 2026-11-14, rolling out in November 2026
- **More info:** [Microsoft 365 Roadmap item 575288](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=575288)

AI-based detection uses the conversation context to find phishing and social engineering, mainly in first-contact chats with external people. Users see a warning when something suspicious is found. Microsoft says the analysis is used only for security protection.

### Pinch to zoom on shared screens
- **Status:** Rolling out
- **Last change:** 2026-11-12, roadmap status changed to rolling out, November 2026
- **More info:** [Microsoft 365 Roadmap item 576193](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=576193)

Users pinch on their touchpad to zoom in on content shared in Teams calls and meetings and zoom out again for the full view. Existing zoom controls stay available.

### Policy control over who can record and transcribe
- **Status:** GA
- **Last change:** 2026-12-30, listed in the Teams admin release notes; the roadmap item still shows rolling out; 2026-12-18, rolling out (December 2026); 2026-11-14, added to the Microsoft 365 Roadmap
- **More info:** [Release notes for Microsoft Teams admin features](https://learn.microsoft.com/en-us/officeupdates/teams-admin)

Admins use meeting policies to decide who can start recording and transcription: only organizers and co-organizers, or presenters as well. They can also decide whether organizers may change these settings or whether the policy enforces them.

### PowerPoint Live in webinars and structured meetings on Teams Rooms on Android
- **Status:** GA
- **Last change:** 2026-11-27, listed as launched on the Microsoft 365 Roadmap
- **More info:** [Microsoft 365 Roadmap item 576195](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=576195)

People who join webinars and structured meetings from a Teams Rooms on Android device can view and interact with PowerPoint Live presentations, so the room stays in step with the active slide.

### PowerPoint presentations from meetings with Facilitator
- **Status:** Roadmap
- **Last change:** 2026-12-17, on the Microsoft 365 Roadmap (item 571296), planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 571296](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=571296)

Users will be able to ask Facilitator to create a PowerPoint presentation from what was said in a meeting, the meeting chat and shared files, for example a project update or a readout for leadership. Facilitator can already draft Word documents from a meeting.

### Profanity filtering control for meeting transcripts
- **Status:** Rolling out
- **Last change:** 2026-11-04, new meeting policy setting
- **More info:** [Release notes for Microsoft Teams](https://learn.microsoft.com/en-us/officeupdates/teams-admin)

Admins use a meeting policy to decide whether profane words are masked in live transcription and saved meeting transcripts. Masking is on by default, and the meeting organizer's policy decides the behavior. Live captions keep following each participant's own profanity setting.

### QR code protection for external messages
- **Status:** GA
- **Last change:** 2026-12-31, Microsoft 365 Roadmap item 570439 is marked as launched
- **More info:** [Microsoft 365 Roadmap item 570439](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=570439)

Images with QR codes in messages from external senders are hidden by default. Users must choose to reveal the image before they can view or scan it, which lowers the risk of phishing.

### Raise hand and reactions in events with up to 100,000 attendees
- **Status:** Rolling out
- **Last change:** 2026-12-04, raise hand (item 581720) marked as rolling out, general availability December 2026; 2026-11-25, added to the Microsoft 365 Roadmap (items 581720 and 581719), planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 581720](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581720)

Attendees at Teams events with up to 100,000 people can send and see reactions and raise their hand. Organizers can let someone with a raised hand turn on their microphone and camera to ask a question.

### Real-time queue metrics in the Queues app on mobile
- **Status:** GA
- **Last change:** 2026-12-23, Microsoft 365 Roadmap item marked as launched; 2026-12-08, roadmap status changed to rolling out, December 2026; 2026-11-11, added to roadmap, planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 579859](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579859)

Call queue agents and supervisors see live call queue metrics in the Queues app on iOS and Android. They can check queue activity and decide on their availability without switching to the desktop app.

### Rearrange video tiles in meetings
- **Status:** Roadmap
- **Last change:** 2026-12-10, on the Microsoft 365 Roadmap: general availability March 2027
- **More info:** [Microsoft 365 Roadmap item 582831](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582831)

Meeting participants drag and drop video tiles on the meeting stage to change the order in which people appear, so the people most important to the conversation stay in view. The change applies only to the user's own view. Planned for Teams on Windows and Mac, including GCC.

### Refresh a PowerPoint Live deck without resharing
- **Status:** Roadmap
- **Last change:** 2026-12-12, added to the Microsoft 365 Roadmap (item 582951), planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 582951](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582951)

If someone edits a slide while it is being presented in PowerPoint Live, the presenter selects Refresh and the deck updates in place. The presenter keeps going without stopping and resharing the file.

### Refreshed Copilot experience in Teams
- **Status:** Rolling out
- **Last change:** 2026-12-22, the unified Copilot experience in chats, channels, calls and meetings is available in GCC, GCC High and DoD (announced 2026-12-21); 2026-12-02, listed in the Microsoft 365 Copilot release notes of 1 December 2026
- **More info:** [Microsoft 365 Copilot release notes](https://learn.microsoft.com/en-us/microsoft-365/copilot/release-notes)

Copilot in Teams moves to a chat-centered design that matches the refreshed Microsoft Copilot app, with simpler navigation, an improved chat experience and new ways to organize work. It applies to Teams on Windows, Mac, web, iOS and Android.

### Rename the Teams chat files folder in OneDrive
- **Status:** Roadmap
- **Last change:** 2026-12-31, general availability now March 2027, with preview in February 2027; 2026-12-23, added to the Microsoft 365 Roadmap, planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 582563](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582563)

Files that users share in Teams chats are stored in the Microsoft Teams chat files folder under My files in OneDrive. It becomes a special folder, so users can give it any name they want.

### Report suspicious guest invitations
- **Status:** Rolling out
- **Last change:** 2026-11-18, rolling out worldwide between early and mid-November 2026 (MC1530615)
- **More info:** [Coffee Corner: November 2026](https://techcommunity.microsoft.com/blog/microsoftmissioncriticalblog/coffee-corner-november-2026-%E2%80%93-ews-countdown-teams-versions-and-guest-invitation-/4574377)

End users who decline an unexpected or suspicious invitation to join another organization as a guest can report it to their IT admin and to Microsoft. It works in Teams on Windows, Mac and the web. Admins control it with the existing Report a security concern setting in Teams messaging policies, and reported invitations appear in the User reported security submissions report in the Teams admin center.

### Require consent before joining meetings
- **Status:** Rolling out
- **Last change:** 2026-11-04, new setting in the Teams admin center
- **More info:** [Release notes for Microsoft Teams](https://learn.microsoft.com/en-us/officeupdates/teams-admin)

Admins can require every participant to give explicit consent, for example to the organization's own terms and conditions, before joining any meeting hosted in the organization. The setting is configured in the Teams admin center.

### Schedule Teams channel meetings from classic Outlook
- **Status:** GA
- **Last change:** 2026-12-21, listed in the Teams admin release notes of December 16, 2026
- **More info:** [Release notes for Microsoft Teams](https://learn.microsoft.com/en-us/officeupdates/teams-admin)

Users can schedule a Teams channel meeting from classic Outlook for Windows instead of having to switch to Teams. Earlier, the Teams Meeting add-in in Outlook only supported meetings with named participants, and channel meetings had to be scheduled in Teams. It is aimed at end users who plan their meetings from the Outlook calendar.

### Shared call history, Copilot and call recap in the Queues app on mobile
- **Status:** GA
- **Last change:** 2026-12-23, Microsoft 365 Roadmap items 578858, 578859 and 578871 marked as launched; 2026-12-08, Microsoft 365 Roadmap items 578858, 578859 and 578871 rolling out, December 2026
- **More info:** [Microsoft 365 Roadmap item 578858](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=578858)

Call queue agents and supervisors can see the shared call history of their queues in the Queues app on iOS and Android, ask Copilot questions about a past call, and read the intelligent call recap with notes, key points and follow-up tasks. This lets them handle customer follow-up without the desktop app.

### Shared content on both room displays
- **Status:** Roadmap
- **Last change:** 2026-12-09, general availability moved from January to February 2027; 2026-11-26, added to the Microsoft 365 Roadmap
- **More info:** [Microsoft 365 Roadmap item 582052](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582052)

On Microsoft Teams Rooms on Android with two displays, content shared through HDMI, also outside a Teams meeting, can appear on both screens at once. People start or stop it from the room controls, and admins manage the behavior with room settings.

### SharePoint app in Teams opens page links
- **Status:** Rolling out
- **Last change:** 2026-11-12, roadmap status changed to rolling out, November 2026
- **More info:** [Microsoft 365 Roadmap item 567314](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=567314)

On mobile, a SharePoint page or news link selected in a Teams chat or channel opens in the SharePoint app in Teams, when the user has access to it, instead of the mobile browser.

### Side conversations during meetings
- **Status:** Rolling out
- **Last change:** 2026-12-05, rolling out broadly on desktop, web and mobile (Microsoft 365 Insider blog, December 2); 2026-12-02, listed on the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Chat with specific people during a Microsoft Teams meeting](https://techcommunity.microsoft.com/blog/microsoft365insiderblog/chat-with-specific-people-during-a-microsoft-teams-meeting/4570284)

Participants can start one-to-one or small-group conversations from inside a meeting to ask questions or coordinate next steps without interrupting the main discussion. Planned for desktop, web and mobile in commercial and government clouds.

### Silent network tests at 1080p for Teams events
- **Status:** Roadmap
- **Last change:** 2026-12-28, rollout planned from mid to late January 2027 (MC1603751); 2026-12-08, added to the Microsoft 365 Roadmap
- **More info:** [Microsoft 365 Roadmap item 582565](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582565)

When admins schedule a silent network test for a Teams event in the Teams admin center, they can choose 720p or 1080p (4 Mbps). This shows whether the network can handle the event at the planned resolution before it starts.

### Synthetic audio and video detection in meetings
- **Status:** Preview
- **Last change:** 2026-11-18, public preview documented
- **More info:** [Certified third-party synthetic audio and video detection in Microsoft Teams meetings](https://learn.microsoft.com/en-us/microsoftteams/third-party-synthetic-audio-video-detection-meetings)

Helps detect deepfake participants in Teams meetings. Admins pick a certified third-party detection provider, grant consent to its app and turn detection on in a meeting policy; the provider's bot then joins scheduled and recurring meetings to analyze audio and video. Organizers get an alert and can remove the flagged participant. Events, calls and end-to-end encrypted meetings are not supported, and the provider's own license is needed.

### Third-party voice agents for Teams Phone
- **Status:** GA
- **Last change:** 2026-12-31, AudioCodes, CentrePal, Heedify and NiCE are certified
- **More info:** [Teams Unify Integration Model for voice agents](https://learn.microsoft.com/en-us/microsoftteams/teams-voice-agents)

Organizations connect a certified voice agent from another provider to their Teams Phone lines. The agent answers calls, collects the caller's intent and passes the call with its context to an auto attendant, call queue or user. The provider has its own licensing, and Microsoft supports only certified solutions.

### Threaded replies, plans and HTML widgets for agents
- **Status:** GA
- **Last change:** 2026-12-05, listed as generally available in the Teams What's New roundup for October to December 2026; 2026-11-17, public preview announced at Ignite 2026
- **More info:** [What's New in Microsoft Teams | October - December 2026](https://techcommunity.microsoft.com/blog/microsoftteamsblog/whats-new-in-microsoft-teams--october---december-2026/4572650)

New building blocks for agents in Teams: each task in a one-on-one agent chat gets its own thread, agents can show plans and progress for multistep tasks, and responses can embed interactive HTML widgets. Extended Markdown with tables, code, checklists and citations is available now. Socket mode lets developers test an agent without a public HTTPS endpoint.

### Town hall optimization for VDI attendees
- **Status:** Rolling out
- **Last change:** 2026-10-07, feature listed
- **More info:** [Release notes for Microsoft Teams](https://learn.microsoft.com/en-us/officeupdates/teams-admin)

Town hall attendees on Windows virtual desktops such as Azure Virtual Desktop, Windows 365 and Citrix can offload audio and video to the local device.

### Transcript API access controls
- **Status:** GA
- **Last change:** 2026-12-31, listed in the Teams What's New post for October to December 2026
- **More info:** [Manage transcript API access for Teams meetings](https://learn.microsoft.com/en-us/microsoftteams/meeting-transcript-api-access)

Teams admins decide whether apps and agents can read meeting transcripts through Microsoft Graph, and whether speaker names are included. A separate setting controls access to real-time transcripts through Work IQ. All these settings are off by default and are found in the Teams admin center under Meeting settings, or in PowerShell.

### Two presenters sharing at the same time
- **Status:** Roadmap
- **Last change:** 2026-12-03, roadmap dates now preview January 2027 and general availability February 2027; 2026-11-14, roadmap date moved to January 2027
- **More info:** [Microsoft 365 Roadmap item 80239](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=80239)

Two presenters can share a screen or window at the same time in a Teams meeting, and participants see both streams side by side. This makes it easier to compare content from two people.

### Two shared screens side by side on Teams Rooms on Android
- **Status:** Roadmap
- **Last change:** 2026-12-09, general availability moved from January to February 2027; 2026-12-02, added to the Microsoft 365 Roadmap
- **More info:** [Microsoft 365 Roadmap item 582103](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582103)

Teams Rooms on Android can show up to two shared screens side by side, with an expanded view to focus on one and a label for who is presenting each screen. Layouts are tuned for rooms with one or two displays. Needs Teams Rooms Pro.

### Two shared screens side by side on Teams Rooms on Windows
- **Status:** Roadmap
- **Last change:** 2026-12-10, on the Microsoft 365 Roadmap: general availability February 2027
- **More info:** [Microsoft 365 Roadmap item 579184](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=579184)

Teams Rooms on Windows can show up to two shared screens side by side during meetings, with an expanded view, presenter labels and layouts for single or dual displays. It reduces interruptions from handing over the screen. Needs Teams Rooms Pro.

### Video sharing from OneDrive in events and meetings
- **Status:** Rolling out
- **Last change:** 2026-12-31, worldwide and GCC rollout to complete by end of December 2026 (MC1506734)
- **More info:** [Microsoft 365 Roadmap item 562340](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=562340)

Organizers and producers load a video from OneDrive and play it on stage with built-in controls, instead of sharing a screen. It works when an eligible organizer has turned on Manage what attendees see.

### View files and conversations side by side
- **Status:** Rolling out
- **Last change:** 2026-12-05, roadmap status changed to rolling out, general availability December 2026; 2026-11-25, announced: general availability from late December 2026 to early January 2027
- **More info:** [Microsoft 365 Roadmap item 574094](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=574094)

When a user opens a PDF, Markdown or HTML file from a chat or channel message, the conversation opens next to the file at the message where it was shared. Users can read and reply without closing the preview. Available in Teams for Windows, Mac and the web, including GCC, GCC High and DoD.

### Voice phishing detection for external calls
- **Status:** Roadmap
- **Last change:** 2026-12-17, preview moved from December 2026 to January 2027, general availability still February 2027; 2026-12-09, general availability moved from January to February 2027, preview still December 2026; 2026-11-25, added to the Microsoft 365 Roadmap
- **More info:** [Microsoft 365 Roadmap item 580443](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=580443)

During one-to-one Teams calls with people outside the organization, AI analyzes the conversation for signs of social engineering and alerts the user when something looks suspicious, so they can decide how to proceed.

## Retired / replaced

| Feature | Date | Successor | More info |
|---|---|---|---|
