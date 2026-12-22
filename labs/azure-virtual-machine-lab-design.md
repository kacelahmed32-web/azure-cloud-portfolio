# Azure Virtual Machine Lab Design

> Status: concept study, design, and scenario exercise completed with a mentor. It has not yet been executed in a live Azure subscription.

## Objective

Design a small, secure, monitored, and recoverable Azure virtual machine for a lightweight website.

## Concepts Studied

An Azure Virtual Machine is a virtual computer hosted by Microsoft. It includes virtual CPU, memory, disks, networking, and an operating system without requiring the customer to buy or maintain physical hardware.

Key components:

- **Image** — the operating system template, such as Ubuntu or Windows Server.
- **Size** — the VM's CPU and memory capacity.
- **OS disk** — stores the operating system.
- **Data disk** — optional additional storage for application data.
- **Network interface** — connects the VM to a subnet.
- **Availability** — design choices that reduce downtime during failures or maintenance.
- **Backup** — recovery points used to restore the VM or its disks.
- **Monitoring** — metrics, logs, and alerts for health and performance.

## Scenario

A small company needs a lightweight web server. The team knows Linux and wants secure administration, recovery protection, and early warning when performance degrades.

## Design Decisions

| Decision | Selection | Reason |
| --- | --- | --- |
| Image | Ubuntu | The team knows Linux and the workload is a lightweight website |
| Size | Small burstable/general-purpose size | Matches the workload and controls cost |
| Network | Web subnet | Separates the public web tier from application and database tiers |
| Public access | HTTPS on TCP 443 | Serves website visitors securely |
| Administration | Azure Bastion | Avoids exposing SSH to the internet |
| Protection | Azure Backup | Allows recovery after disk failure, corruption, or accidental deletion |
| Monitoring | Azure Monitor metrics and alerts | Detects high CPU, memory pressure, disk problems, and availability issues |

## Cost Control

Shutting down the operating system from inside the VM does not necessarily stop compute charges. The VM must be **Stopped (Deallocated)** in Azure to stop compute billing. Managed disks and other attached resources may still incur charges.

For a lab VM, deallocate it when not in use and delete the resource group when the lab is complete.

## Verification Plan

1. Confirm the VM reaches the Running state.
2. Confirm the website responds over HTTPS on port 443.
3. Confirm SSH is not open to the internet.
4. Connect for administration through Azure Bastion.
5. Confirm Azure Backup has a successful recovery point.
6. Confirm CPU, memory, disk, and availability metrics are visible in Azure Monitor.
7. Create a test alert for sustained high CPU.
8. Deallocate the VM and confirm its state is Stopped (Deallocated).

## Cleanup Plan

After live execution:

1. Remove backup items according to the retention policy.
2. Delete the VM, disks, network interface, and public IP address.
3. Remove Azure Bastion if it was created only for the lab.
4. Delete the lab resource group.
5. Confirm no billable lab resources remain.

## Concepts Learned

- A VM is a rented virtual computer in Azure.
- Image, size, disks, and networking are separate design choices.
- Right-sizing controls performance and cost.
- Azure Bastion is safer than exposing SSH/RDP publicly.
- Backup supports recovery; monitoring provides early warning.
- Deallocation, not only operating-system shutdown, stops compute charges.
