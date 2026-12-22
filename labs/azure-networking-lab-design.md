# Azure Networking Lab Design

> Status: design and scenario exercise completed with a mentor after studying the concepts. It has not yet been executed in a live Azure subscription.

## Objective

Design a segmented three-tier Azure virtual network for a web application while limiting database and administrative access.

## Network Design

- Virtual network: `vnet-app`
- Address space: `10.0.0.0/16`

| Tier | Subnet | Address range | Purpose |
| --- | --- | --- | --- |
| Web | `subnet-web` | `10.0.1.0/24` | Receive HTTPS traffic from users |
| Application | `subnet-app` | `10.0.2.0/24` | Run application logic |
| Database | `subnet-db` | `10.0.3.0/24` | Host the database |

Subnet segmentation improves organization, reduces risk, and allows different network security rules for each tier.

## Network Security Group Rules

### Web tier

- Allow inbound TCP **443** from the internet for HTTPS.
- Do not expose administrative ports to the internet.

### Application tier

- Allow application traffic only from the web tier on the application's required port.
- Deny direct internet access to application servers unless a documented requirement exists.

### Database tier

- Allow inbound TCP **1433** only from `subnet-app` for SQL Server.
- Deny database access from the internet.
- Deny direct database access from `subnet-web`.

This creates a controlled path:

`Internet -> Web tier -> Application tier -> Database tier`

If the web tier is compromised, the attacker still cannot connect directly to the database because only the application tier is allowed.

## Secure Administration

Use **Azure Bastion** for administrative access to virtual machines.

Opening SSH port 22 or RDP port 3389 to the entire internet exposes servers to scanning and password attacks. Azure Bastion provides secure administrative access through Azure without exposing those management ports publicly.

## Verification Plan

1. Confirm HTTPS access to the web tier on port 443 succeeds.
2. Confirm direct internet access to the application and database tiers fails.
3. Confirm the web tier can reach the application tier on the required application port.
4. Confirm the application tier can reach SQL Server on port 1433.
5. Confirm the web tier cannot connect directly to SQL Server.
6. Confirm SSH/RDP are not open to the internet.
7. Confirm an authorized administrator can connect through Azure Bastion.
8. Review effective NSG rules for each network interface or subnet.

## Cleanup Plan

After live execution:

1. Remove test virtual machines and disks.
2. Remove Azure Bastion and its public IP address if created for the lab.
3. Remove network security groups and the virtual network.
4. Delete the lab resource group and confirm no resources remain.

## Concepts Learned

- A VNet provides a private network boundary in Azure.
- Subnets divide a VNet into smaller, controlled segments.
- NSGs filter traffic by source, destination, port, and protocol.
- HTTPS uses TCP port 443.
- SQL Server commonly uses TCP port 1433.
- Databases should not be directly reachable from the internet or web tier.
- Azure Bastion provides safer administrative access than exposing SSH/RDP publicly.
