# Dataverse

Last updated: 2027-01-02

## Current features

### Column-based record security
- **Status:** Roadmap
- **Last change:** 2026-11-14, added to the Microsoft 365 Roadmap, preview from October 2026 and GA planned for January 2027
- **More info:** [Microsoft 365 Roadmap item 577860](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=577860)

Security admins can secure Dataverse records based on column values, such as region or department, instead of record ownership. This suits data without a natural owner, such as reporting and aggregated tables, and avoids artificial ownership or complex sharing setups.

### Customer-managed key in sovereign clouds
- **Status:** Roadmap
- **Last change:** 2026-12-16, added to the Microsoft 365 Roadmap, preview January 2027, general availability June 2027
- **More info:** [Microsoft 365 Roadmap item 580463](https://www.microsoft.com/microsoft-365/roadmap?filters=&searchterms=580463)

Admins in GCC and DoD will be able to encrypt Dataverse and Power Platform environment data with their own key in Azure Key Vault and control rotation and revocation. Brings customer-managed key support, already available in commercial clouds, to sovereign clouds.

### Dataverse agent users with Microsoft Entra Agent ID
- **Status:** Preview
- **Last change:** 2026-12-16, Microsoft 365 Roadmap item 581894 added for GCC, GCC High and DoD, listed for March 2027
- **More info:** [Create users (Agent users)](https://learn.microsoft.com/en-us/power-platform/admin/create-users#agent-users-preview)

Admins can add AI agents that have a Microsoft Entra agent identity to a Dataverse environment as agent users with their own least-privilege security roles. Agents then access data only as far as their role allows, and their actions are audited like those of human users.

### Dataverse Ask API
- **Status:** Preview
- **Last change:** 2026-10-31, announced at PPCC 2026
- **More info:** [Dataverse Ask API](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/ask/)

Lets developers define semantic models over Dataverse data and ask natural-language questions through the Web API or the Dataverse connector. It has several modes that trade performance against answer quality.

### Dataverse for Teams environment creation ends
- **Status:** Retiring
- **Last change:** 2026-11-15, creation of new environments ends; suspension 2027-09-15, decommissioning 2027-10-30
- **More info:** [Important changes (deprecations) coming in Power Platform](https://learn.microsoft.com/en-us/power-platform/important-changes-coming)

New Dataverse for Teams environments cannot be created from 15 November 2026. Environments not upgraded to Dataverse are suspended on 15 September 2027 and decommissioned on 30 October 2027. Admins upgrade needed environments to Dataverse, which needs enough capacity and Power Apps, Power Automate or Copilot Studio licenses for users.

### Dataverse governance policies
- **Status:** GA
- **Last change:** 2026-11-16, announced in the October/November 2026 Power Platform feature update
- **More info:** [Manage data with governance policies in Dataverse](https://learn.microsoft.com/en-us/power-platform/admin/dataverse-governance-policies)

Admins review Dataverse storage in the Power Platform admin center under Manage, Dataverse, and then choose bulk deletion for data with no remaining value or long-term retention for inactive data that must be kept read-only. Cleanup recommendations come from the storage advisor (preview). Long-term retention policies need a Managed Environment.

### Dataverse storage validation
- **Status:** Roadmap
- **Last change:** 2026-12-16, phased rollout by region starts on 2027-01-13 (Message Center post MC1483519)
- **More info:** [Dataverse capacity-based storage details](https://learn.microsoft.com/en-us/power-platform/admin/capacity-storage#storage-overage-lifecycle)

Restricts tenants that use more Dataverse database, file or log storage than they are entitled to. Creating, copying, restoring, recovering and converting environments is blocked immediately; sandbox environments without pay-as-you-go become admin-only after 30 days and are disabled after 90 days. Production environments stay accessible, and tenants with Dynamics 365 Finance and Operations are excluded. Admins resolve an overage by freeing storage, adding capacity or turning on pay-as-you-go.

### Filter-based security
- **Status:** Preview
- **Last change:** 2026-11-26, managing filters in the Power Platform maker portal added to the Microsoft 365 Roadmap (item 581895), planned for March 2027; 2026-11-16, public preview announced in the October/November 2026 Power Platform feature update
- **More info:** [Filter-based security in Microsoft Dataverse (preview)](https://learn.microsoft.com/en-us/power-platform/admin/filter-based-security)

Admins grant row-level access based on record data, such as a territory or city, instead of ownership. FetchXML record filters linked to a table create filter privileges that are assigned through security roles. A new Filtered ownership type uses only these filters, and on user, team or organization owned tables they add access on top of the existing model. A simplified experience in the Power Platform maker portal will let admins and makers create and manage the filters.

### Link to Fabric monitoring dashboard
- **Status:** Preview
- **Last change:** 2026-12-11, public preview announced on the Power Platform blog on 7 December 2026
- **More info:** [Link to Fabric monitoring dashboard](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/fabric-link-monitoring-dashboard)

A dashboard on the Link data page in Power Apps shows the sync health of a low-latency Link to Fabric connection: which tables are healthy, delayed or failed, whether Fabric shortcuts are available, detailed errors and seven days of daily health snapshots. It is for admins and IT teams. Record counts are point-in-time estimates. Only low-latency links are supported in the preview.

### Link to Microsoft Fabric
- **Status:** GA
- **Last change:** 2026-11-24, cross-region links generally available; Update connection rolling out to all regions by end of November 2026
- **More info:** [Configure your environment and link to Microsoft Fabric](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/fabric-link-to-data-platform)

Makers and admins link a Dataverse environment to Microsoft Fabric so Dataverse data is available in OneLake for analytics without copying it with separate pipelines. The Fabric capacity and workspace can be in a different region or Azure geography than the environment. The connection of an existing link can be changed with Update connection, without unlinking and recreating it; Microsoft recommends workspace identity.

### Power Platform dataflows in Dataverse for Teams
- **Status:** Retiring
- **Last change:** 2026-11-02, creation disabled 2026-09-01, refresh stops 2026-12-01, entry points removed from 2027-01-01
- **More info:** [Power Platform dataflows in Microsoft Teams (deprecated)](https://learn.microsoft.com/en-us/power-query/dataflows/dataflows-teams)

The preview dataflows integration with Dataverse for Teams is retiring in phases. New dataflows can no longer be created, refresh of existing dataflows stops on 1 December 2026, and the entry points in Teams and Power Apps are removed from 1 January 2027. Existing dataflows are not deleted. Dataflows in Power BI, Power Automate, Dynamics 365 and Power Apps outside Dataverse for Teams are not affected.

### Restore deleted records
- **Status:** GA
- **Last change:** 2026-10, documented for environments with Keep deleted Dataverse records turned on
- **More info:** [Restore deleted Microsoft Dataverse table records](https://learn.microsoft.com/power-platform/admin/restore-deleted-table-records)

Admins can turn on Keep deleted Dataverse records in an environment and keep deleted rows for 1 to 90 days. Deleted rows can then be restored from the Power Platform admin center or the Environment Settings app. Kept rows count toward storage until removed, and only rows deleted after the setting is on can be restored.

### Users without licenses in activity recipient fields
- **Status:** Preview
- **Last change:** 2026-12-03, general availability on the Microsoft 365 Roadmap for January 2027 (item 574121)
- **More info:** [Add users without licenses to activity recipient fields (preview)](https://learn.microsoft.com/en-us/power-platform/admin/add-unlicensed-users-activities)

Admins can let any active Microsoft Entra user be added to activity recipient fields, such as email To and Cc or appointment attendees, in model-driven and Dynamics 365 apps without a Dataverse or Power Apps license. Dataverse creates a disabled user record, so the person gets no app access. A Power Platform admin turns it on per environment under Settings, Product, Features, after users get read access to the Microsoft Entra ID table.

## Retired / replaced

| Feature | Date | Successor | More info |
|---|---|---|---|
