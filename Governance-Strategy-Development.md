# Governance
The term governance describes the general process of establishing rules and policies. Governance ensures those rules and policies are enforced.

A good governance strategy helps you maintain control over the applications and resources that you manage in the cloud. Maintaining control over your environment ensures that you stay compliant with:

* Industry standards, such as information security management.
* Corporate or organizational standards, such as ensuring that network data is encrypted.

Governance is most beneficial when you have:

* Multiple engineering teams working in Azure.
* Multiple subscriptions to manage.
* Regulatory requirements that must be enforced.
* Standards that must be followed for all cloud resources.

## Design for Governance
[Governance](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/govern/guides/) provides mechanisms and processes to maintain control over your applications and resources in Azure. Governance involves determining your requirements, planning your initiatives, and setting strategic priorities.

To effectively apply your governance strategies, you must first create a hierarchical structure for your organizational environment. This structure lets you apply governance strategies exactly where they're needed. The governance strategies we cover in this module are Azure policy and resource tags.

![](https://learn.microsoft.com/en-us/training/wwl-azure/design-governance/media/governance-strategies.png)

A typical Azure hierarchy has four levels: management groups, subscriptions, resource groups, and resources. We examine the details of these levels later in this module.

* **Management Groups** help you manage access, policy, and compliance for multiple subscriptions.
* **Subscriptions** are logical containers that serve as units of management and scale. Subscriptions are also billing boundaries.
* **Resource Groups** are logical containers into which Azure resources are deployed and managed.
* **Resources** are instances of services that you create. For example, virtual machines, storage, and SQL databases.

The **Tenant Root Group** contains all the management groups and subscriptions. This group allows global policies and Azure role assignments to be applied at the directory level. 

## Design for Management Groups
Management groups are containers that help you manage access, policy, and compliance across multiple subscriptions. You can use management groups to:

* Limit the regions where virtual machines can be created, across subscriptions.
* Provide user access to multiple subscriptions by creating one role assignment inherited by other subscriptions.
* Monitor and audit role and policy assignments, across subscriptions.

Consider these characteristics of management group when planning governance strategy:
* Management groups can be used to aggregate policy and initiative assignments via Azure Policy.
* A management group tree can support up to [six levels of depth](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview). This limit doesn't include the tenant root level or the subscription level.
* Azure role-based access control authorization for management group operations isn't enabled by default.
* By default, all new subscriptions are placed under the root management group.

### Creating Management Groups Example
Consider a fictional company named Tailwind Traders, which has Sales, Corporate, and Information Technology (IT) departments. The Sales department manages offices in the West and in the East. The Corporate main office includes Human Resources (HR) and Legal. The IT department handles research, development, and production. There are currently two applications hosted in Azure.

Here's a proposed management group hierarchy for your organization:

![](https://learn.microsoft.com/en-us/training/wwl-azure/design-governance/media/management-groups.png)

* Design management groups with governance in mind. Use Azure policies at the management group level for all workloads that require the same security, compliance, connectivity, and feature settings.
* Keep the management group hierarchy reasonably flat. Plan the Tailwind Traders hierarchy to have no more than three or four levels of management groups. A flat hierarchy has less flexibility and complexity for large organizations. A hierarchy with too many levels can be difficult to manage.
* Consider a top-level management group. Implement a top-level management group to support common platform policy and Azure role assignments across the entire organization. A Tailwind Traders management group can be a top-level management group for all organizational-wide policies.
* Consider an organizational or departmental structure. Design your management groups based on your organization's structure. Separate the management groups for each Tailwind Traders department like Sales, Corporate, and IT.
* Consider a geographical structure. Build your management groups by using a geographical structure to allow for compliance policies in different regions. Allocate unique management groups for governance in the West and East sales regions for Tailwind Traders.
* Consider a production management group. Institute a production management group to create policies that apply to all corporate products. A production management group for Tailwind Traders can provide product-specific policies for corporate applications.
* Consider a sandbox management group. Offer a sandbox management group for users to experiment with Azure. The sandbox provides isolation from your development, test, and production environments. Users can experiment with resources that might not yet be allowed in official Tailwind Traders production environments.
* Consider isolating sensitive information in a separate management group. Secure sensitive data by using a corporate management group for Tailwind Traders. The separate management group provides both standard and enhanced compliance policies for the main office.

## Design for Subscriptions
Azure Subscriptions are logical containers that serve as units of management and scale and billing boundaries. Limits and quotas can be applied, and each organization can use subscriptions to manage costs and resources by group.

To use Azure, you must have an Azure subscription. A subscription provides you with a logical container to create and pay for Azure products and services. There are [several types of subscriptions](https://azure.microsoft.com/support/legal/offer-details/), such as Enterprise Agreement and Pay-As-You-Go.

![](https://learn.microsoft.com/en-us/training/wwl-azure/design-governance/media/azure-active-directory-subscriptions.png)

Consider these characteristics of subscriptions when planning the governance strategy:
* Subscriptions can provide separate billing environments, such as development, test, and production.
* Policies for individual subscriptions can help satisfy different compliance standards.
* You can organize specialized workloads to scale beyond the limits of an existing subscription.
* By using subscriptions, you can manage and track costs for your organizational structure.

### Creating Subscriptions Example
Consider the same fictional company named Tailwind Traders in the previous example. Here's on possible solution: 

![](https://learn.microsoft.com/en-us/training/wwl-azure/design-governance/media/subscriptions-example.png)

* Treat subscriptions as a democratized unit of management. Align your subscriptions to meet specific Tailwind Traders business needs and priorities.
* Group subscriptions together under management groups. Group together subscriptions that have the same set of policies and Azure role assignments to inherit these settings from the same management group. For Tailwind Traders, both the West and East subscriptions can inherit policy settings from the Sales management group.
* Consider a dedicated shared services subscription. Use a shared services subscription to ensure all common network resources are billed together and isolated from other workloads. Examples of shared services subscriptions include Azure ExpressRoute and Virtual WAN.
* Consider subscription scale limits. Subscriptions serve as a scale unit for component workloads. Large, specialized workloads like high-performance computing, IoT, and SAP are all better suited to use separate subscriptions. By having separate subscriptions for different Tailwind Traders groups or tasks, you can avoid [resource limits](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits) (such as a limit of 50 Azure Data Factory integrations).
* Consider administrative management. Subscriptions provide a management boundary, which allows for a clear separation of concerns. Does Tailwind Traders require separate administrators for each subscription? The Corporate management group could have a single subscription for both the HR and Legal departments.
* Consider how to assign Azure policies. Both management groups and subscriptions serve as a boundary for the assignment of Azure policies. Workloads like those for the Payment Card Industry (PCI) typically require extra policies to achieve compliance. Rather than using a management group to group workloads that require PCI compliance, you can achieve the same isolation with a subscription. These types of decisions ensure you don't have too many Tailwind Traders management groups with only a few subscriptions.
* Consider network topologies. Virtual networks can't be shared across subscriptions. Resources can connect across subscriptions with different technologies, such as virtual network peering or Virtual Private Networks (VPNs). Consider which Tailwind Traders workloads must communicate with each other when you decide if a new subscription is required.
* Consider making subscription owners aware of their roles and responsibilities. Conduct a quarterly or biannual access review by using Microsoft Entra Privileged Identity Management. Access reviews ensure privileges don't proliferate as users move within the Tailwind Traders customer organization.

## Design for Resource Groups
Resource groups are logical containers into which Azure resources are deployed and managed. These resources can include web apps, databases, and storage accounts. You can use resource groups to:

* Place resources of similar usage, type, or location in logical groups.
* Organize resources by life cycle so all the resources can be created or deleted at the same time.
* Apply role permissions to a group of resources or give a group access to administer a group of resources.
* Use resource locks to protect individual resources from deletion or change.

Consider these characteristics of resource groups when planning the governance strategy:
* Resource groups have their own location (region) assigned. This region is where the metadata is stored.
* If the resource group's region is temporarily unavailable, you can't update resources in the resource group because the metadata is unavailable. The resources in other regions still function as expected, but you can't update them.
* Resources in the resource group can be in different regions.
* A resource can connect to resources in other resource groups. You can have a web application that connects to a database in a different resource group.
* Resources can be [moved between resource groups](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription) with some exceptions.
* You can add a resource to or remove a resource from a resource group at any time.
* Resource groups can't be nested.
* Each resource must be in one, and only one, resource group.
* Resource groups can't be renamed.

### Creating Subscriptions Example
Consider the same fictional company named Tailwind Traders in the previous examples.  If Tailwind Traders has two Azure-based applications (App1 and App2) and each application has a web service with SQL database, virtual machines, and storage, you'll need to decide how to organize the resource groups.

![](https://learn.microsoft.com/en-us/training/wwl-azure/design-governance/media/resource-groups.png)

* Consider group by type. Group resources by type for on-demand services that aren't associated with an app. For Tailwind Traders, you can have a resource group for the SQL databases (SQL-RG) and a separate resource group (WEB-RG) for the web services.

![](https://learn.microsoft.com/en-us/training/wwl-azure/design-governance/media/group-type.png)

* Consider group by app. Group resources by app when all resources have the same policies and life cycle. This method can also be applied to test or prototype environments. For Tailwind Traders, App1 and App2 can have separate resource groups. Each group can have all the resources for the specific application.

![](https://learn.microsoft.com/en-us/training/wwl-azure/design-governance/media/group-app.png)

* Consider group by department, group by location (region), and group by billing (cost center). Review other grouping strategies that aren't common but might be useful in your situation.
* Consider a combination of organizational strategies. Don't restrict your Tailwind Traders strategy to using only a single resource group option. A combination of options is best.
* Consider resource life cycle. Design your resource groups according to life cycle requirements. Do you want to deploy, update, and delete certain resources at the same time? If so, place these resources in the same resource group.
* Consider administration overhead. Include overhead planning in your strategy. How many resource groups would you like to manage? Does Tailwind Traders use centralized or decentralized Azure administrators?
* Consider resource access control. Implement access control for your resource groups. At the resource group level, you can assign Azure policies, Azure roles, and resource locks. [Resource locks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources?tabs=json) prevent unexpected changes to critical resources.
* Consider compliance requirements. Plan to build in support for compliance in your Tailwind Traders strategy. Do you need to ensure your resource group metadata is stored in a particular region?

## Design for Resource Tags
[Resource tags](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources?tabs=json) are another way to organize resources. Tags provide extra information, or metadata, about your resources.

Consider these characteristics of resource tags when planning the governance strategy:
* A resource tag consists of a name-value pair. For example, env = production or env = dev, test.
* You can assign one or more tags to each Azure resource, resource group, or subscription.
* Resource tags can be added, modified, and deleted. These actions can be done with PowerShell, the Azure CLI, Azure Resource Manager (ARM) templates, the REST API, or the Azure portal.
* [Tags can be applied](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources) to a resource group. However, tags applied to a resource group aren't inherited by the resources in the group.

### Creating Resource Tags Example
Consider the fictious Tailwind Traders company. Here is a solution for determining which resource tags to apply.

![](https://learn.microsoft.com/en-us/training/wwl-azure/design-governance/media/resource-tags.png)

* Consider your organization's taxonomy. Align your resource tags with accepted department nomenclature to make it easier to understand. Are there recognized terms for compliance or cost reporting for the Tailwind Traders organization? Add tags for office locations, confidentiality levels, or other defined policies.
* Consider whether you need IT-aligned or business-aligned tagging. Implement IT-aligned tagging or business-aligned tagging, or a combination of these approaches to be most effective. The **IT-aligned option** is useful for tracking workload, application, function, or environment criteria. This option can reduce the complexity of monitoring assets. IT-aligned tagging simplifies making management decisions based on operational requirements. The **Business-aligned option** helps to focus on accounting, business ownership, cost responsibility, and business criticality. This option provides improved accounting for costs and value of IT assets to the overall business. You can use Business-aligned tagging to shift the focus from an asset's operational cost to an asset's business value.
* Consider the type of tagging required. Plan to use different types of resource tags to support the Tailwind Traders organization. Resource tags generally fall into five categories: functional, classification, accounting, partnership, and purpose. **Functional Tags** categorize resources according to their purpose within a workload. This tag shows the deployed environment for a resource, or other functionality and operational details. **Classification Tags** identify a resource by how it's used and what policies apply to it. **Accounting Tags** allow a resource to be associated with specific groups within an organization for billing purposes. **Partnership Tags** provide information about the people (other than IT members) who are associated with a resource, or otherwise affected by the resource. **Purpose Tags** align resources to business functions to better support investment decisions.
* Consider starting with a few tags and then scale out. The resource tagging approach you choose can be simple or complex. Rather than identify all the possible tags required by the Tailwind Traders organization, prototype with just a few important or critical tags. Determine how effective the tagging scheme is before you add more resource tags.
* Consider using Azure policy to apply tags and enforce tagging rules and conventions. Resource tagging is only effective if used consistently across an organization. You can use Azure policy to require that certain tags be added to new resources as they're created. You can also define rules that reapply tags when deleted.
* Consider which resources require tagging. Keep in mind that you don't need to enforce that a specific tag is present on all Tailwind Traders resources. You might decide that only mission-critical resources have the Impact tag. All nontagged resources would then not be considered as mission critical.


