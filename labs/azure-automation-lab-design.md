# Azure Automation and Infrastructure as Code Lab Design

> Status: concept study, design, and scenario exercise completed with a mentor. It has not yet been executed in a live Azure subscription.

## Objective

Use Azure CLI for quick administration and Bicep to repeatedly deploy the same Azure environment without manual configuration errors.

## Concepts Studied

- **Azure CLI** manages Azure resources from the command line, for example `az vm list`.
- **Azure PowerShell** manages Azure resources with PowerShell cmdlets.
- **ARM templates** describe Azure resources in JSON.
- **Bicep** is a simpler language for describing Azure resources and compiles to ARM templates.
- **Infrastructure as Code (IaC)** stores infrastructure definitions in files so environments can be recreated consistently.
- **What-if** previews deployment changes before applying them.

Bicep is like a saved recipe: it contains the settings for resources such as a virtual network, subnets, storage account, and virtual machine. Running the recipe again creates the same environment with the same configuration.

## Scenario Decisions

| Requirement | Selection | Reason |
| --- | --- | --- |
| Quickly list virtual machines | Azure CLI | Direct command-line administration |
| Create the same development environment three times | Bicep | Repeatable, consistent, and reviewable infrastructure |
| Preview changes before deployment | What-if | Shows creates, updates, and deletions without applying them |

## Example Commands

List virtual machines:

```bash
az vm list --output table
```

Preview a Bicep deployment:

```bash
az deployment group what-if \
  --resource-group "rg-dev-app" \
  --template-file "main.bicep"
```

Deploy after reviewing the preview:

```bash
az deployment group create \
  --resource-group "rg-dev-app" \
  --template-file "main.bicep"
```

## Example Bicep Structure

```bicep
param location string = resourceGroup().location
param environment string = 'dev'

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'stapp${environment}001'
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    allowBlobPublicAccess: false
    minimumTlsVersion: 'TLS1_2'
  }
  tags: {
    Environment: environment
    Owner: 'Support-Team'
  }
}
```

## Safety Practices

- Store Bicep files in Git and review changes before deployment.
- Use parameters for environment-specific values.
- Run what-if before production deployments.
- Use separate resource groups or subscriptions for development and production.
- Never store passwords or secrets directly in templates.
- Use least-privilege deployment identities.
- Test in development before production.

## Verification Plan

1. Run `az vm list` and confirm the expected virtual machines appear.
2. Validate the Bicep file.
3. Run what-if and review every planned create, update, and delete.
4. Deploy to a development resource group.
5. Confirm resources, tags, and security settings match the design.
6. Deploy again and confirm the result remains consistent.
7. Change one parameter and confirm what-if shows only the intended change.

## Cleanup Plan

After live execution:

1. Delete the development resource group.
2. Confirm all lab resources are removed.
3. Keep the Bicep file in Git for future redeployment.

## Concepts Learned

- Azure CLI is useful for quick commands and scripting.
- Bicep describes infrastructure as reusable code.
- Infrastructure as Code improves consistency, review, and repeatability.
- What-if previews changes before deployment.
- Automation still requires security, testing, and change review.
