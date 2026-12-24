# Hardware Assessment and Virtualization Planning

## Objective
Assess available hardware resources and select an appropriate virtualization platform for the enterprise IT homelab.

## Host System Specifications

| Component | Specification |
|---|---|
| Processor | AMD Ryzen 5 5600X - 6 cores, 12 threads |
| Memory | 16 GB DDR4 |
| GPU | NVIDIA RTX 3060 - 12 GB |
| Total Storage | 2 TB |
| Available Storage | 1.3 TB |
| Operating System | Windows 11 Pro |
| CPU Virtualization | Enabled |

## Virtualization Platform Selection
Microsoft Hyper-V was selected because it is supported by Windows 11 Pro and provides experience with enterprise-relevant virtualization technology without requiring additional hardware.

## Resource Allocation Plan

| System | RAM | vCPUs | Virtual Disk |
|---|---|---|---|
| DC01 - Domain Controller | 4 GB | 2 | 80 GB |
| WS01 - Employee Workstation | 4 GB | 2 | 80 GB |

## Identified Constraints
- Physical memory is the primary resource limitation.
- Additional virtual machines will be introduced incrementally.
- Dynamically expanding virtual disks are planned to optimize storage usage.
- The lab network will be isolated from the physical home network to prevent DHCP conflicts.

## Assessment Results
The available hardware is sufficient for the initial deployment. No additional hardware purchases are required at this stage.

## Next Steps
- Enable Microsoft Hyper-V.
- Verify successful installation.
- Design an isolated virtual network.
- Deploy the initial virtual machines.

## Status
Hardware assessment complete. Hyper-V installation pending.
