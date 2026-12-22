# Azure Governance Lab Design

> Status: design and scenario exercise completed with a mentor. It has not yet been executed in a live Azure subscription.

## Objective

Protect production resources from accidental deletion, organize resources with metadata, enforce governance rules, and receive cost alerts before spending exceeds the monthly budget.

## Scenario

- Resource group: `rg-prod-app`
- Critical resource: production database
- Requirements:
  - Prevent accidental deletion.
  - Identify each resource's environment, department, owner, and cost center.
  - Require an `Environment` tag on new resources.
  - Alert the team at 80% of the monthly budget.

## Design Decisions

### Protect against accidental deletion

Apply a **CanNotDelete** resource lock to the production database or resource group. It prevents deletion while allowing normal updates.

A **ReadOnly** lock is stronger because it also prevents modifications, but it can interfere with normal operations and should be used carefully.

### Organize resources with tags

Apply consistent tags such as:

| Tag | Example value | Purpose |
| --- | --- | --- |
| `Environment` | `Production` | Identify the deployment environment |
| `Department` | `IT` | Identify the owning department |
| `Owner` | `Support-Team` | Identify the responsible team |
| `CostCenter` | `1001` | Allocate and report costs |

Tags support organization, ownership, filtering, and cost reporting.

### Enforce tagging with Azure Policy

Assign an Azure Policy that requires the `Environment` tag. A deny effect prevents creation of resources that do not comply.

Resource locks protect existing resources from deletion or modification; Azure Policy enforces organizational rules during resource creation and updates.

### Monitor spending with a budget

Create a monthly budget in **Azure Cost Management** with an alert at 80% of the planned spend.

A budget alert notifies the team; by itself, it does not stop or delete resources. Automated action requires an action group and additional automation, which must be designed carefully to avoid shutting down production services unexpectedly.

## Verification Plan

1. Attempt to delete the protected database and confirm Azure blocks the operation.
2. Confirm that an allowed configuration update still works with the CanNotDelete lock.
3. List resources by `Environment`, `Department`, and `Owner` tags.
4. Attempt to create a resource without the `Environment` tag and confirm Azure Policy denies it.
5. Create a compliant resource with the required tag and confirm it succeeds.
6. Review policy compliance results.
7. Confirm the budget and 80% alert recipients are configured correctly.

## Cleanup Plan

After live execution:

1. Remove the test policy assignment.
2. Remove resource locks only after confirming the lab resources are no longer needed.
3. Delete lab resources and the resource group.
4. Remove or update the test budget alert.

## Concepts Learned

- CanNotDelete locks prevent accidental deletion while allowing updates.
- ReadOnly locks prevent both deletion and modification.
- Tags provide metadata for organization, ownership, and cost allocation.
- Azure Policy enforces governance rules and can deny noncompliant resources.
- Cost Management budgets provide spending visibility and alerts.
- A budget alert alone does not stop resources.
