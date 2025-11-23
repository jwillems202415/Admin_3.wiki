# Lab 2 : Clustering

## I. Setup of the prerequisites

✅ Setup of a second virtual machine:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-20-02-07-image.png)

✅ Setup of a second Promox

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-20-19-31-image.png)

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-20-20-17-image.png)

✅ Set up of the free and community-driven repositories instead of the paid ones:

- ✅ On *hyps0701*:
  
  ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-20-22-03-image.png)

- ✅ On *hyps0702*:
  
  ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-20-23-50-image.png)

## II. Creation of three new Linux bridges on each hypervisor

#### Information gathering

***hyps0701***

| MAC address         | Name                     | Associated bridge | Proxmox device |
| ------------------- | ------------------------ | ----------------- | -------------- |
| `BC:24:11:B9:1E:AF` | ens18 → vmbr0            | stuMgm            | net0           |
| `BC:24:11:AC:BE:6D` | ens19 → vmnets.70@vmnets | stuVmNet          | net1           |
| `BC:24:11:26:43:AC` | ens20                    | stuMig            | net2           |
| `BC:24:11:CA:95:26` | ens21                    | stuSan            | net3           |

***hyps0702***

| MAC address         | Name                     | Associated bridge | Proxmox device |
| ------------------- | ------------------------ | ----------------- | -------------- |
| `BC:24:11:30:B5:F7` | ens18 → vmbr0            | stuMgm            | net0           |
| `BC:24:11:D3:00:91` | ens19 → vmnets.70@vmnets | stuVmNet          | net1           |
| `BC:24:11:13:B4:77` | ens20                    | stuMig            | net2           |
| `BC:24:11:A1:4A:F3` | ens21                    | stuSan            | net3           |

#### Setup on *hyps0701*

✅ Creation of new Linux bridges on *hyps0701*:

- ✅ *san*, with IP address `10.250.0.7/24`, associated with the interface *ens21* and with a MTU value set to `9000`; (the MTU value was also adjusted on the associated interface *ens21*)

- ✅ *migration*, with IP address `10.250.1.7/24`, associated with the interface *ens20*;

- ✅ *vmNet* (now called *vmnets*), without IP address, associated with the interface *ens19*.

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-20-36-15-image.png)

#### Setup on *hyps0702*

✅ Creation of new Linux bridges on *hyps0701*:

- ✅ *san*, with IP address `10.250.0.17/24`, associated with the interface *ens21* and with a MTU value set to `9000`; (the MTU value was also adjusted on the associated interface *ens21*);

- ✅ *migration*, with IP address `10.250.1.17/24`, associated with the interface *ens20*;

- ✅ *vmNet* (now called *vmnets*), without IP address, associated with the interface *ens19*.

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-20-48-50-image.png)

## III. Configuring *cluster-07*

✅ Creation of *cluster-07*:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-21-08-33-image.png)

> 🚨 WARNING: Gathering the Join information will give us the IP address on the wrong network:
> 
> ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-21-10-09-image.png)
> 
> Why is that? → In lab 1, section II.1, we gave Proxmox a hostname and an IP address:
> 
> ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-21-11-54-image.png)
> 
> This means this hostname resolves to this IP and vice versa. Nice --not! When Proxmox gathers the join information, it translates its own hostname into an IP, and bad luck, in our case, it's the wrong one.
> 
> 🚧 New content of the `/etc/hosts` file to solve the issue:
> 
> ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-21-21-57-image.png)
> 
> (The previous IP address was removed in favor of this one)
> 
> 🚨 Apply the same changes to EACH NODE that should join the cluster.

✅ Retrieval of the Join Information

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-21-26-40-image.png)

> (Yay, it's using the good IP address!)

✅ Connection of *hyps0702* to *cluster-07*:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-21-37-14-image.png)

## IV. Configuring the SAN

✅ Creation of the new iSCSI:

1. ✅ Portal set to `10.250.0.202`;

2. ✅ Nodes set to all;

3. ✅ Target chosen corresponding to group 7.

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-21-52-26-image.png)

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-21-43-55-image.png)

✅ Creation of the new LVM:

1. ✅ iSCSI previously created as target;

2. ✅ Base volume chosen with group number 07;

3. ✅ Shared options enabled;

4. ✅ Nodes set to "All".

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-21-55-32-image.png)

## V. Validation

| Machine | IP address     |
| ------- | -------------- |
| deb1    | `10.7.0.52/24` |
| deb2    | `10.7.0.53/24` |

✅ Machines can ping each other: (*deb1* to *deb2*)

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-22-06-16-image.png)

✅ Migration of one VM to the other node:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-22-13-47-image.png)

✅ Machines can still ping each other:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-22-14-12-image.png)
