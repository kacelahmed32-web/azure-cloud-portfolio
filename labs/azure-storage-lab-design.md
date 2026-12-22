# Azure Storage Lab Design

> Status: concept study, design, and scenario exercise completed with a mentor. It has not yet been executed in a live Azure subscription.

## Objective

Choose the correct Azure Storage services, access tiers, redundancy, and access controls for website media, backups, shared employee files, and private user images.

## Concepts Studied

- **Blob Storage** stores unstructured objects such as images, videos, backups, and website files.
- **Azure Files** provides shared file storage that multiple systems can mount like a network share.
- **Queue Storage** stores messages between application components.
- **Table Storage** stores simple structured data without a full relational database.

Access tiers match storage cost to access frequency:

- **Hot** for frequently accessed data.
- **Cool** for infrequently accessed data.
- **Cold/Archive** for rarely accessed data where slower retrieval is acceptable.

Redundancy options include:

- **LRS** — copies within one data center.
- **ZRS** — copies across availability zones in one region.
- **GRS** — copies to another Azure region.

Private data should remain private. A **Shared Access Signature (SAS)** can provide temporary, limited access when required.

## Scenario Decisions

| Requirement | Selection | Reason |
| --- | --- | --- |
| Website images used daily | Blob Storage, Hot tier | Frequent access and fast delivery |
| Monthly backups rarely restored | Blob Storage, Cool tier | Lower storage cost for infrequent access |
| Employee files shared across devices | Azure Files | Shared file-system access |
| Private user images | Private Blob container with temporary SAS when needed | Prevents public access and limits temporary permissions |

## Security Design

- Disable public access for private containers.
- Use Microsoft Entra ID and Azure RBAC where supported.
- Use short-lived, least-privilege SAS tokens only when temporary access is required.
- Enable soft delete and versioning for important blobs where appropriate.
- Use lifecycle management to move older backups from Hot to Cool or Archive.
- Monitor storage capacity, transactions, availability, and unusual access.

## Verification Plan

1. Upload a website image to the Hot Blob container and confirm authorized access.
2. Upload a monthly backup to the Cool tier.
3. Mount the Azure Files share from two test systems and confirm shared access.
4. Attempt anonymous access to a private user image and confirm it is denied.
5. Generate a short-lived read-only SAS and confirm it works only until expiration.
6. Confirm lifecycle rules move old backups to the intended tier.
7. Review redundancy, soft-delete, and versioning settings.

## Cleanup Plan

After live execution:

1. Remove SAS tokens and test access assignments.
2. Delete test blobs, containers, and file shares.
3. Delete the storage account.
4. Delete the lab resource group and confirm no resources remain.

## Concepts Learned

- Storage service selection depends on how data is accessed.
- Hot, Cool, and Archive tiers balance access frequency, retrieval speed, and cost.
- Redundancy protects against different levels of infrastructure failure.
- Private containers and temporary SAS access protect sensitive files.
- Lifecycle management automates movement to cheaper tiers.
