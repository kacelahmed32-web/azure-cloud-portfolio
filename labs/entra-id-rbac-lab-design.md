# Microsoft Entra ID and Azure RBAC Lab Design

> Status: design and scenario exercise completed with a mentor. It has not yet been executed in a live Azure subscription because Microsoft Learn sandbox environments are no longer available and an Azure subscription is required for the guided project.

## Objective

Give a new support analyst read-only access to a development resource group without granting unnecessary permissions.

## Scenario

- Security group: `Support-Analysts`
- Test user: `support.analyst`
- Resource group: `rg-dev-support`
- Required access: view resources and configuration
- Restricted actions: create, modify, delete, or assign access to other users

## Design Decisions

### Use a security group

Assign access to `Support-Analysts` instead of individual users. New analysts receive the same access when added to the group, and access is removed when they leave the group. This reduces forgotten individual role assignments and makes auditing easier.

### Assign Reader

The support analyst only needs to view resources, so **Reader** is the correct built-in role. Contributor would allow resource changes, and Owner would also allow access management. Neither is necessary.

### Limit the scope

Assign Reader at the `rg-dev-support` resource-group scope, not at subscription scope. Reader cannot modify resources, but subscription-level Reader would expose every resource and configuration in the subscription, violating least privilege.

### Contributor comparison

A development team that must create and modify virtual machines inside `rg-dev-support`, without granting access to others, should receive **Contributor** at the resource-group scope.

## Verification Plan

List the group's role assignments with Azure CLI:

```bash
az role assignment list \
  --assignee "<Support-Analysts-object-id>" \
  --resource-group "rg-dev-support" \
  --output table
```

Then sign in as the test user and verify:

1. The user can open `rg-dev-support` and view its resources.
2. The user cannot create a resource in the resource group.
3. The user cannot modify or delete an existing resource.
4. The user cannot assign roles to another user.
5. The user cannot view unrelated resource groups unless another role assignment grants access.

## Cleanup Plan

After live execution:

1. Remove the Reader role assignment.
2. Remove the test user from `Support-Analysts`.
3. Delete the test user and security group if they were created only for the lab.
4. Delete `rg-dev-support` and any lab resources.
5. Confirm that no lab role assignments remain.

## Concepts Learned

- Authentication proves identity; authorization controls permitted actions.
- Azure RBAC combines a security principal, a role definition, and a scope.
- Reader provides view-only access.
- Contributor can manage resources but cannot assign access.
- Owner has full access, including access management.
- Group-based assignments are easier to manage and audit than individual assignments.
- Least privilege requires both the smallest role and the narrowest practical scope.
