# Lab 2 : Clustering & SAN

Author: Julien Willems

> ⛔ AI slop: No generative AI was used in the writing of this page.

## Prerequisites

✅ Two VMs (deb1 and deb2):

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-22-16-06-02-image.png)

✅ A second Promox (hyps0702):

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-22-16-07-14-image.png)

✅ Proxmox repositories: [[1](https://std.rocks/virtualization-proxmox9-install.html)]

- hyps0701:
  
  ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-22-16-34-28-image.png)

- hyps0702:    ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-22-16-32-00-image.png)

## Network preparation

### Mapping before the changes

#### hyps0701

| MAC address         | Name                     | Associated bridge | Proxmox device |
| ------------------- | ------------------------ | ----------------- | -------------- |
| `BC:24:11:B9:1E:AF` | ens18 → vmbr0            | stuMgm            | net0           |
| `BC:24:11:AC:BE:6D` | ens19 → vmnets.70@vmnets | stuVmNet          | net1           |
| `BC:24:11:26:43:AC` | ens20                    | stuMig            | net2           |
| `BC:24:11:CA:95:26` | ens21                    | stuSan            | net3           |

#### hyps0702

| MAC address         | Name                     | Associated bridge | Proxmox device |
| ------------------- | ------------------------ | ----------------- | -------------- |
| `BC:24:11:30:B5:F7` | ens18 → vmbr0            | stuMgm            | net0           |
| `BC:24:11:D3:00:91` | ens19 → vmnets.70@vmnets | stuVmNet          | net1           |
| `BC:24:11:13:B4:77` | ens20                    | stuMig            | net2           |
| `BC:24:11:A1:4A:F3` | ens21                    | stuSan            | net3           |

### Creation of the new Linux bridges

These are the changes made here:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-22-17-57-01-image.png)

(vmnet was already configured in lab 1)

#### hyps0701

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-22-17-53-34-image.png)

#### hyps0702

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-22-18-01-15-image.png)

### Creation of the cluster

> You need to be logged in as root on the web interface in order to have the necessary permissions to do the various operations listed below.

✅ Create a cluster on hyps0701:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-22-18-10-05-image.png)

✅ Retrieving information to join the datacenter:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-22-18-17-46-image.png)

✅ Joining cluster-7 from hyps0702 with the joining information we just gathered:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-22-18-19-50-image.png)

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-22-18-25-25-image.png)

> A reboot of both nodes was performed here. It was loading forever.

✅ Configuring the cluster to user the network "migration" when it migrates datacenter machines:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-22-18-36-46-image.png)

### Configuring the SAN





## Sources

1. [How to Install Proxmox VE 9 – Step-by-Step Guide](https://std.rocks/virtualization-proxmox9-install.html)