# Planner

Last updated: 2026-12-26

## Current features

### Capacity view
- **Status:** GA
- **Last change:** 2026-11-27, listed as launched on the Microsoft 365 Roadmap (Targeted Release and general availability)
- **More info:** [Microsoft 365 Roadmap item 569733](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=569733)

Capacity view shows a timeline of who is working on what in a plan. Plan owners and team members use it to see how work is spread across the team and spot people who are overloaded or have room for more work.

### Completion (%) column and Blocked status
- **Status:** Roadmap
- **Last change:** 2026-12-26, editable Completion (%) column (Roadmap ID 569610) and new Blocked status announced for mid-January 2027 in Message Center post MC1603756 of December 23; the roadmap item still shows October 2026
- **More info:** [Microsoft 365 Roadmap item 569610](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=569610)

Users can view and edit how far a task is as a percentage, and mark a task as Blocked next to Not started, In progress and Completed. The two are independent, so a task can be Blocked at 60%, but Completed always means 100%. It applies to unified plans only, not to To Do or premium plans. Older clients do not know the Blocked status and derive the status from the percentage, so users may see different statuses.

### Custom templates in shared and private channels
- **Status:** Roadmap
- **Last change:** 2026-12-02, added to the Microsoft 365 Roadmap, planned for February 2027
- **More info:** [Microsoft 365 Roadmap item 582255](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582255)

Users can create, publish and reuse custom Planner templates in shared and private channels in Microsoft Teams, not only in standard channels. This helps teams start new plans in a consistent way.

### Custom views for plans
- **Status:** Roadmap
- **Last change:** 2026-12-22, planned for January 2027, including GCC, GCC High and DoD
- **More info:** [Microsoft 365 Roadmap item 576275](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=576275)

Users can save a view of a plan with its filters, sorting, grouping and other settings, and return to it later without setting it up again. Teams can reuse saved views for triage, prioritization and work tracking.

### Keyword search across task details
- **Status:** Roadmap
- **Last change:** 2026-12-02, added to the Microsoft 365 Roadmap, planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 582252](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=582252)

The keyword filter in Planner will search beyond task titles, including labels, bucket, dates, priority, custom fields, notes, checklists and attachments, and highlight the matches. It also works in My Day and My Tasks.

### Manual task dependencies in unified plans
- **Status:** Roadmap
- **Last change:** 2026-12-16, added to the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 581738](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581738)

Users can link tasks in unified plans with Finish-to-Start, Start-to-Start, Start-to-Finish and Finish-to-Finish dependencies and see them in the Timeline view. Planner highlights tasks that break their dependencies and blocks circular or unsupported links. In this first release dates do not shift automatically when a predecessor moves; automatic date shifting is planned later.

### Measurable goals
- **Status:** Roadmap
- **Last change:** 2026-12-08, added to the Microsoft 365 Roadmap, planned for December 2026
- **More info:** [Microsoft 365 Roadmap item 581741](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581741)

Users can give goals in Planner measurable outcomes with initial, target, current and aspirational values, and record progress updates in Notes. Current values show in the Goals grid, and the new fields are included when goals are exported to Excel.

### Planner Agent
- **Status:** Rolling out
- **Last change:** 2026-12-06, saving AI-generated filters from Planner Agent chat added to the Microsoft 365 Roadmap (ID 566314), planned for March 2027; 2026-12-02, Planner Agent chat added to basic plans (Copilot release notes of 1 December 2026); 2026-11-12, AI-generated status reports rolling out (Roadmap ID 567886); 2026-09, Planner Agent chat added; 2026-08, Planner Agent in group-based basic plans
- **More info:** [Turn off or restrict access to Planner Agent and Planner Agent chat in Planner](https://learn.microsoft.com/planner/turn-off-planner-agent)

Planner Agent automates plan creation, task execution and status reporting for teams, and is available in basic and premium group-based plans. Planner Agent chat, now in basic as well as premium plans, lets users ask questions and update tasks in natural language; users will be able to save the filters it generates for later use on their plans. Users can ask Planner Agent for a status report on overall status, progress, risks and next steps, and set the audience, tone, length and sections. Users need a Microsoft Copilot license, and admins control access with Set-PlannerConfiguration -AllowPlannerCopilot. Replaces Copilot in Planner.

### Planner Plugin for Copilot Cowork
- **Status:** GA
- **Last change:** 2026-11-17, generally available
- **More info:** [What is the Planner Plugin?](https://support.microsoft.com/planner/planner-plugin-overview)

The Planner Plugin connects Planner to Copilot Cowork so users can manage plans and tasks in one conversation. Cowork can list assigned tasks, build plan reports, turn goals, Excel sheets, Word documents or meeting notes into plans, and update or complete tasks after the user approves. Users need a Microsoft 365 Copilot license and Cowork access, and an admin must make the plugin available.

### Sprints and backlogs in unified plans
- **Status:** Roadmap
- **Last change:** 2026-11-25, added to the Microsoft 365 Roadmap, planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 581629](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=581629)

Teams keep a product backlog, plan time-boxed sprints and focus on the current sprint inside a unified plan. Sprint planning is separate from buckets, so buckets can still be used to organize work.

### Task hierarchy in unified plans
- **Status:** Roadmap
- **Last change:** 2026-11-25, added to the Microsoft 365 Roadmap, planned for March 2027
- **More info:** [Microsoft 365 Roadmap item 580879](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=580879)

Users can nest tasks under other tasks in unified plans to break down complex work and make the plan structure clearer.

### Undo and redo in unified plans
- **Status:** Roadmap
- **Last change:** 2026-12-23, added to the Microsoft 365 Roadmap, planned for January 2027, including GCC and GCC High
- **More info:** [Microsoft 365 Roadmap item 583108](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=583108)

Users can undo and redo changes in unified plans in Planner on the web and desktop, such as edited task details, moved tasks or deletions. It lets them correct mistakes without restoring the information by hand.

### Unified plans
- **Status:** GA
- **Last change:** 2026-11-18, Microsoft confirmed unified plans as the single foundation for To Do, basic and premium features; conditional coloring and task history rolling out; To Do apps retire June 30, 2027
- **More info:** [Microsoft Planner for admins](https://learn.microsoft.com/planner/planner-for-admins)

Unified plans are one plan type that brings together personal tasks, basic plans and premium capabilities, available in Planner, Teams, Outlook, Loop, Copilot and Cowork. Basic plans are now unified plans, and the features each user gets depend on their own license (Microsoft 365, Microsoft Copilot, Planner Plan 1 or Planner and Project Plan 3), so plan members do not need the same license. New Planner features ship only to unified plans, while premium plans stay supported on Dataverse during the transition. Private tasks move to a private plan in Planner.

## Retired / replaced

| Feature | Date | Successor | More info |
|---|---|---|---|
