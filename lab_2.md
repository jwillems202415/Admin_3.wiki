# Lab 2 : Clustering

Author: Julien Willems

> ⛔ AI slop: No AI was used in the writing of this page.

## I. Setup of the prerequisites

✅ Setup of a second virtual machine:

<img alt="image" src="https://github.com/user-attachments/assets/7812d5f0-74f5-4ffa-abbe-2311e09403ae" />

✅ Setup of a second Promox

<img alt="image" src="https://github.com/user-attachments/assets/277a7a17-1cf8-44c4-99ad-7dbf60e241d8" />

<img alt="image" src="https://github.com/user-attachments/assets/f60a08e4-0a02-4e37-b528-f78582e6d396" />

✅ Set up of the free and community-driven repositories instead of the paid ones:

- ✅ On *hyps0701*:
  
  <img alt="image" src="https://github.com/user-attachments/assets/50ae3de5-59cb-4db5-a247-5a90daeaa472" />  

- ✅ On *hyps0702*:
  
  <img alt="image" src="https://github.com/user-attachments/assets/29c35e66-9591-4c11-972a-2a2e01cd37c0" />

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

<img alt="image" src="https://github.com/user-attachments/assets/5fc8054a-0e18-42c6-9c8c-d0bd810c6b16" />

#### Setup on *hyps0702*

✅ Creation of new Linux bridges on *hyps0701*:

- ✅ *san*, with IP address `10.250.0.17/24`, associated with the interface *ens21* and with a MTU value set to `9000`; (the MTU value was also adjusted on the associated interface *ens21*);

- ✅ *migration*, with IP address `10.250.1.17/24`, associated with the interface *ens20*;

- ✅ *vmNet* (now called *vmnets*), without IP address, associated with the interface *ens19*.

<img alt="image" src="https://github.com/user-attachments/assets/495c4181-3d92-40cc-918c-800ff2af522f" />

## III. Configuring *cluster-07*

✅ Creation of *cluster-07*:

<img alt="image" src="https://github.com/user-attachments/assets/7d5197ed-3ad0-431a-9602-2b61bcfefaf2" />

> 🚨 WARNING: Gathering the Join information will give us the IP address on the wrong network:
> 
> <img alt="image" src="https://github.com/user-attachments/assets/a3d33d73-c766-47c4-ba0b-06e2bc6ee95d" />
> 
> Why is that? → In lab 1, section II.1, we gave Proxmox a hostname and an IP address:
> 
> <img alt="image" src="https://github.com/user-attachments/assets/947a54aa-d568-401b-8d62-0598e11311e9" />
> 
> This means this hostname resolves to this IP and vice versa. Nice --not! When Proxmox gathers the join information, it translates its own hostname into an IP, and bad luck, in our case, it's the wrong one.
> 
> 🚧 New content of the `/etc/hosts` file to solve the issue:
> 
> <img alt="image" src="https://github.com/user-attachments/assets/1194f26b-1b60-4936-bac3-617cbd05af24" />
> 
> (The previous IP address was removed in favor of this one)
> 
> 🚨 Apply the same changes to EACH NODE that should join the cluster.

✅ Retrieval of the Join Information

<img alt="image" src="https://github.com/user-attachments/assets/540ab460-1ba4-42b9-8cce-0234bde264a1" />

> (Yay, it's using the good IP address!)

✅ Connection of *hyps0702* to *cluster-07*:

<img alt="image" src="https://github.com/user-attachments/assets/f280a2d1-c2cb-48b2-b0f9-d4f268168448" />

## IV. Configuring the SAN

✅ Creation of the new iSCSI:

1. ✅ Portal set to `10.250.0.202`;

2. ✅ Nodes set to all;

3. ✅ Target chosen corresponding to group 7.

<img alt="image" src="https://github.com/user-attachments/assets/df66b9d6-ec6d-4820-949b-89f3b922567b" />

<img alt="image" src="https://github.com/user-attachments/assets/78fa6660-283d-4542-b7a2-c0c231f4d430" />

✅ Creation of the new LVM:

1. ✅ iSCSI previously created as target;

2. ✅ Base volume chosen with group number 07;

3. ✅ Shared options enabled;

4. ✅ Nodes set to "All".

<img alt="image" src="https://github.com/user-attachments/assets/8d7bca71-b5d2-42b7-b496-46192304f873" />

## V. Validation

| Machine | IP address     |
| ------- | -------------- |
| deb1    | `10.7.0.52/24` |
| deb2    | `10.7.0.53/24` |

✅ Machines can ping each other: (*deb1* to *deb2*)

<img alt="image" src="https://github.com/user-attachments/assets/2738999c-1f68-4c0a-9ab6-a70a1cd50c22" />

✅ Migration of one VM to the other node:

<img alt="image" src="https://github.com/user-attachments/assets/f6b337b7-5c27-409f-8d6a-cb65dc7bd458" />

✅ Machines can still ping each other:

<img alt="image" src="https://github.com/user-attachments/assets/6a51ea18-3f83-4b74-80a1-e8ad4a6dfc6b" />
