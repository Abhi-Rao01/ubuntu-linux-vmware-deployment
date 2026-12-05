# Ubuntu Linux Deployment on VMware Workstation Pro

![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04.5_LTS-E95420) ![VMware](https://img.shields.io/badge/VMware-Workstation_Pro_26H1-607078) ![Status](https://img.shields.io/badge/Installation-Completed-success)

## Project overview
A hands-on home lab demonstrating the deployment of an Ubuntu Desktop virtual machine for IT support and foundational Linux administration practice. The objective is to provision a functional Linux workstation in a virtualized environment and document the installation with reproducible evidence.

## Lab configuration

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro 26H1 |
| Guest OS | Ubuntu Desktop 24.04.5 LTS (Noble) |
| VM name | Ubuntu-ITSupport-Lab |
| CPU | 2 vCPUs |
| Memory | 4 GB |
| Virtual disk | 30 GB, single file selected |
| Network | NAT |
| Root filesystem | ext4 |
| Hostname | itadmin-lab |
| Local account | itadmin |
| Timezone | Asia/Kolkata |
| Installation | Interactive, default applications |

## Architecture
```mermaid
flowchart TD
    A[Windows host] --> B[VMware Workstation Pro]
    B --> C[Ubuntu Desktop VM]
    C --> D[2 vCPUs / 4 GB RAM / 30 GB disk]
    C --> E[NAT networking]
```

## Implementation
1. Provision a new virtual machine using the Typical wizard.
2. Select Ubuntu 64-bit, configure resources and attach the installation ISO.
3. Boot the installer and configure language, keyboard and wired networking.
4. Select interactive installation, default applications and optional drivers/codecs.
5. Partition the dedicated virtual disk, create a local account and configure the timezone.
6. Complete installation, restart and log in to the desktop.
7. Review package upgrades and verify the installed release using the terminal.

**Safety:** Erase disk was selected for the dedicated virtual disk only. Do not select this option on a physical disk containing data you need.

## Deployment evidence

### Review final VM configuration
![Review final VM configuration](screenshots/09-review-final-vm-configuration.png)

### Review installation and ext4 partition
![Review installation and ext4 partition](screenshots/22-review-installation-and-ext4-partition.png)

### Confirm installation completion and restart
![Confirm installation completion and restart](screenshots/23-confirm-installation-completion-and-restart.png)

### Confirm Ubuntu welcome screen
![Confirm Ubuntu welcome screen](screenshots/26-confirm-ubuntu-welcome-screen.png)

### Verify Ubuntu release in terminal
![Verify Ubuntu release in terminal](screenshots/29-verify-ubuntu-release-in-terminal.png)

## Validation results

| Check | Result |
|---|---|
| VM configuration | Confirmed by VMware summary |
| Installation completion | Confirmed |
| Local login and desktop | Confirmed |
| Ubuntu release | Confirmed: 24.04.5 LTS |
| APT package upgrade | Prompt shown; completion not evidenced |
| Network connectivity test | Not yet documented |

## Troubleshooting and lessons learned
- A mistyped APT command produced an invalid option error. The correct syntax is `sudo apt update` followed by `sudo apt upgrade`.
- A mistyped release command produced a file-not-found error. Running `lsb_release -a` successfully identified the installed release.
- NAT networking and dedicated virtual storage provide a convenient lab environment without repartitioning the host disk.
- Disk encryption was not selected; this lab is not a production-hardened deployment.

## Skills demonstrated
Virtual machine provisioning, Ubuntu installation, resource allocation, virtual disk configuration, NAT configuration, local account setup, Linux terminal fundamentals and technical documentation.

## Documentation
- [Full installation walkthrough (29 screenshots)](docs/installation.md)
- [Post-installation validation checklist](docs/validation.md)

## Future improvements
Complete package updates, verify network and DNS connectivity, check VMware guest tools, practice permissions and user management, configure firewall rules, and create a recovery snapshot. These are planned activities, not completed claims.

## Outcome
A successfully installed Ubuntu Desktop VM suitable for further Linux administration and IT support practice.
