# IT Home Lab

My hands-on lab for practicing IT support skills while studying for CompTIA A+.

## Lab Setup

| Item | Details |
| --- | --- |
| Host PC | Windows, AMD Ryzen 5 5500, 16 GB RAM, ASUS PRIME B550M-A WIFI II |
| Hypervisor | VirtualBox 7.2.22 |
| VM 1 | Ubuntu 26.04.1 LTS (4 GB RAM, 2 CPUs, 25 GB disk) |

## Guide 1: Setting up an Ubuntu VM (and fixing a BIOS error)

### Goal
Set up an Ubuntu Linux virtual machine on my Windows PC so I can practice IT support and Linux skills safely.

### Steps
1. Installed VirtualBox 7.2.22 for Windows.
2. Created a new VM with 4 GB RAM, 2 CPUs and a 25 GB virtual disk.
3. Attached the Ubuntu 26.04.1 LTS ISO and turned off unattended install to install it manually.

### Problem
The VM wouldn't start. VirtualBox showed this error:

`AMD-V is disabled in the BIOS (VERR_SVM_DISABLED)`

### Troubleshooting
1. The error said AMD-V was disabled, which meant my CPU's virtualization feature was turned off in the BIOS. VirtualBox needs it to run virtual machines.
2. Ran `msinfo32` to find my motherboard model (ASUS PRIME B550M-A WIFI II).
3. Entered the BIOS (Delete key at boot), switched to Advanced Mode (F7).
4. Went to Advanced → CPU Configuration and set **SVM Mode** to **Enabled**.
5. Saved with F10 and rebooted.

### Result
The VM booted and Ubuntu installed. I updated it with:

`sudo apt update && sudo apt upgrade -y`

Then confirmed the reboot worked with `uptime`.

### What I learned
- AMD CPUs call hardware virtualization "SVM Mode," and it's often turned off by default in the BIOS.
- Reading the full error message pointed me straight to the fix.
- Small typos matter in Linux. I typed `sudp` instead of `sudo`, and the terminal suggested the correct command.
