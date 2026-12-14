# Lab 01 – Workstation Setup and System Inspection

## Why I did this lab

I'm working toward a career in IT and wanted to get more comfortable with Windows and Linux outside of just studying for certifications. For this first lab, I set up a Windows 11 virtual machine on my Intel MacBook and used my existing Ubuntu VM to practice finding system information from the command line.

My goal was to understand what the commands actually tell me and when I would use them in an IT support role.

## Lab environment

| Configuration | Windows | Ubuntu |
|---|---|---|
| Virtualization software | UTM / QEMU | VirtualBox |
| Operating system | Windows 11 Home 25H2 | Ubuntu 24.04.4 LTS |
| Architecture | x64 | x86_64 |
| Virtual CPUs | Not verified | 2 |
| RAM | 8 GB | 7.8 GiB usable |
| Virtual disk | Approximately 100 GB | 64 GiB |
| IPv4 address | 192.168.64.3 | 10.0.2.15 |
| IP assignment | DHCP | DHCP |

## 1. Setting up Windows

Before downloading Windows, I checked my Mac's processor architecture using `uname -m`. The result was `x86_64`, so I chose the x64 installation ISO rather than ARM64. I learned why matching the guest and host architecture allows virtualization without translating CPU instructions between architectures.

I also learned why I shouldn't allocate all of my host's RAM to a VM. The host still needs memory to run its own operating system and applications.

I installed Windows 11 and verified the installation through Windows Settings. I didn't take screenshots during the installation itself, so the screenshots below show the system after installation.

![Windows edition](screenshots/windows-edition.png)
![Windows device specifications](screenshots/windows-device-specs.png)

## 2. Inspecting Windows

I started with Command Prompt and then moved to PowerShell to get familiar with both tools.

| Command | What I used it for |
|---|---|
| `hostname` | Identify the computer |
| `whoami` | Identify the current user |
| `systeminfo` | View OS, hardware and network information |
| `Get-ComputerInfo` | Retrieve system information |
| `Select-Object` | Select specific properties from command output |
| `Get-LocalUser` | Check local accounts and whether they are enabled |
| `Get-LocalGroupMember -Group "Administrators"` | Check administrative group membership |
| `Get-NetAdapter` | Inspect network adapter status and link speed |
| `Get-Volume` | Check filesystem capacity and available storage |
| `Get-Partition` | Inspect disk partitions |

One thing I found interesting was that the built-in Administrator account was disabled, but my own account was still a member of the Administrators group. This helped me understand the difference between an account and a group that grants privileges.

The C: drive had 99.02 GB of capacity and 74.12 GB available. I also identified the system, reserved and recovery partitions. The Ethernet adapter reported an Up status and a 1 Gbps virtual link speed, which does not necessarily represent internet speed.

![Local users](screenshots/powershell-local-users.png)
![Storage volumes](screenshots/powershell-volumes.png)
![Disk partitions](screenshots/powershell-partitions.png)

## 3. Troubleshooting an OS reporting discrepancy

While reviewing the PowerShell output, I noticed that `Get-ComputerInfo` reported Windows 10 Home even though I had installed Windows 11.

```powershell
Get-ComputerInfo | Select-Object CsName, WindowsProductName, OsArchitecture, CsTotalPhysicalMemory
```

![Initial PowerShell output](screenshots/powershell-computer-info.png)

I checked the operating system using a different PowerShell command:

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber
```

![OS verification](screenshots/powershell-os-verification.png)

The second command reported Microsoft Windows 11 Home, build 26200, which agreed with Windows Settings and `systeminfo`. I confirmed the installed OS without changing anything. I did not verify the exact underlying cause of the reporting discrepancy.

My takeaway was that I shouldn't assume a system is broken based on one command's output. Comparing information from different sources can help avoid unnecessary changes.

## 4. Inspecting Ubuntu

I repeated the workstation inspection in Ubuntu to see how the same concepts apply in Linux.

| Command | What I used it for |
|---|---|
| `hostname` | Identify the computer |
| `whoami` | Identify the current user |
| `hostnamectl` | Check OS, kernel and architecture |
| `lscpu` | Inspect CPU information |
| `free -h` | Check RAM and swap usage |
| `df -h` | Check filesystem storage usage |
| `lsblk` | List disks and partitions |
| `ip addr` | View network interfaces and IP addresses |
| `ip route` | View routes and the default gateway |

Ubuntu reported 7.8 GiB of usable RAM, 6.7 GiB available and 4 GiB of unused swap. The root filesystem was 21% used. I found it helpful to compare `df -h`, which shows filesystem usage, with `lsblk`, which shows the underlying devices and partitions.

![Ubuntu memory](screenshots/ubuntu-memory.png)
![Ubuntu storage](screenshots/ubuntu-filesystem-usage.png)
![Ubuntu block devices](screenshots/ubuntu-block-devices.png)

I also found that Ubuntu had an IP address of `10.0.2.15/24` and a default gateway of `10.0.2.2`. Windows and Ubuntu were on different subnets. I haven't tested communication between the two VMs yet.

![Ubuntu routing table](screenshots/ubuntu-routing-table.png)

## What I learned

The biggest takeaway from this lab was that Windows and Linux have different commands, but many of the concepts are the same. Both have user accounts, memory, storage, network interfaces and ways to inspect system information.

Storage terminology took me a little longer to understand. I found it easier to think of a disk as a filing cabinet, a partition as a drawer, and a filesystem as the way the documents are organized inside it. I'm also continuing to review virtual memory and the boot process.

For my next lab, I want to move beyond inspecting systems and practice creating user accounts, managing groups and troubleshooting access issues.

## Screenshots

Additional command outputs are available in the [screenshots folder](screenshots/). Personal identifiers have been covered with opaque redactions. Private lab IPv4 addresses are retained for learning purposes.
