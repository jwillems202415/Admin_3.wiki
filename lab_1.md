# Lab 1 Remake

Author: Julien Willems

> ⛔ AI slop: No AI was used in the writing of this page.

Why the rewrite?

> Lab 2 was broken, the whole infrastructure was not working as it should and errors were everywhere.
> 
> <img alt="image" src="https://github.com/user-attachments/assets/105db6b9-8403-46b5-a5f0-f320c9c2f62b" />
> 
> <img alt="image" src="https://github.com/user-attachments/assets/930fc0b2-d69f-4e56-b93b-4dc28e2f6a96" />
> 
> I spent hours trying to solve the problem. At one point, it was like trying to reanimate a dead corpse. I decided to give up and restart from scratch, and reinstalled our nodes.
> 
> To do this, I had to use lab 1's documentation. I found it way too complicated and saturated and decided to rewrite it too since I love pain.

## I. Setup of *fwns0701*

✅ Identification of the MAC address connected to the stuWan bridge:

<img alt="image" src="https://github.com/user-attachments/assets/c89e3b34-b92c-4436-b1a4-52946b74fb07" />

### 1. Installation of pfSense

✅ Selection of the right interface, connected to stuWan, as WAN interface:

<img alt="image" src="https://github.com/user-attachments/assets/99a45e68-d4f1-4e7d-8229-c15ab0be9382" />

✅ Configuration of the WAN interface:

1. ✅ Setup of `172.31.90.7/24` as static IP address;

2. ✅ Set of `172.31.90.254` as gateway;

3. ✅ Set of `172.31.90.254` as DNS server.

<img alt="image" src="https://github.com/user-attachments/assets/74a14c1a-c1bf-4113-930b-3a8b4424ad16" />

✅ Successful installation of pfSense:

<img alt="image" src="https://github.com/user-attachments/assets/b89869e3-01e2-4d7d-b7b9-6441a93b1166" />

### 2. Configuration of the interfaces

✅ Assignment of the various interfaces:

1. ✅ Interface attached to *stuWan* as the WAN interface;

2. ✅ Interface attached to *stuMgm* as the LAN interface;

3. ✅ Remaining interface as OPT1 interface.

<img alt="image" src="https://github.com/user-attachments/assets/8d806f0f-deca-4dee-8454-d614f9286d74" />

✅ Assignment of IP addresses to the interfaces:

- ✅ `172.31.90.7/24` as IP address for the WAN interface (vtnet0):
  
  <img alt="image" src="https://github.com/user-attachments/assets/eb620aca-e12c-4da4-8192-69a57559fd51" />

- ✅ `172.31.80.27/24` as IP address for the LAN interface (vtnet1):
  
  <img alt="image" src="https://github.com/user-attachments/assets/8b9d3598-8cbe-4759-8145-91ec3c673e5a" />

✅ Successful connection to the GUI from a web browser navigating to `172.31.80.27`:

<img alt="image" src="https://github.com/user-attachments/assets/110795e2-4f48-4546-a1dc-8926de5966ed" />

### 3. Configuration of basic connectivity

#### 3.a. Creation of a new interface

✅ Creation of a new VLAN `70`:

<img alt="image" src="https://github.com/user-attachments/assets/d757c7e5-0a30-49e4-a74e-212e318d2686" />

✅ Attachment of VLAN 70 to VMnet (interface OPT1) and assignment to a new interface:

> Totally not confusing at all 👍

<img alt="image" src="https://github.com/user-attachments/assets/125897d6-ec2a-41f5-a6ed-b5f91763e436" />

✅ Assigning the IP address ``10.7.0.254/24`` to the new interface:

<img alt="image" src="https://github.com/user-attachments/assets/a109a240-be15-4ccf-ac78-735f02655495" />

> Note: Do not forget to ENABLE the interface.

#### 3.b. Creation of a new firewall rule

✅ Creation of a rule to allow trafic:

<img alt="image" src="https://github.com/user-attachments/assets/058dbeb1-d3cd-4a0d-9dd8-c9b77fcdd58a" />

> Note: Do not forget to set the correct subnet mask and to allow any protocol (not just TCP).

#### 3.c. Connectivity testing

✅ Reaching the management IP from the jump server:

<img alt="image" src="https://github.com/user-attachments/assets/e307474d-b632-4d52-bd5c-143dcce8f883" />

✅ Reaching the internet:

<img alt="image" src="https://github.com/user-attachments/assets/ab471cf4-57be-4c47-9ab7-f35ec50ebce2" />

✅ Validation of the VLAN configuration:

> I guess this was validated in lab 2.

### 4. Configuration of a DHCP server

✅ Creation of a DHCP service:

<img alt="image" src="https://github.com/user-attachments/assets/75b14462-00fd-4622-a70a-0f7a074a37f6" />

## II. Setup of *hyps0701*

### 1. Installing Promox

✅ Choice of the 8GB disks as target for the installation:

<img alt="image" src="https://github.com/user-attachments/assets/7a369ddc-65e5-4462-8cc9-fbbbc2af7483" />

✅ Configuration of the network connection:

1. ✅ IP address `172.31.80.7/24` ;

2. ✅ Gateway is at `172.31.80.254` ;

3. ✅ DNS at `172.31.80.7` ;

4. ✅ FQDN is `hyps0701.lab.ephec-ti.be` ;

5. ✅ Choosing the correct interface, connected to the stuMgm bridge.

<img alt="image" src="https://github.com/user-attachments/assets/82d1d4f1-eaa3-477a-9e32-a352c7f88123" />

✅ Successful boot and access from a web browser to the new machine:

<img alt="image" src="https://github.com/user-attachments/assets/fe9a44c3-a769-4801-956f-a580a116a0ef" />

### 2. Configuration

✅ Creation of a new Linux Bridge called vmnets:

<img alt="image" src="https://github.com/user-attachments/assets/f0a694f9-22eb-4c92-89f4-c5c2579ef57d" />

✅ Creation of a new ZFS storage:

<img alt="image" src="https://github.com/user-attachments/assets/13d1e2a0-5214-4443-bc37-f913c5c639bc" />

✅ Download and setup of an OS image for future virtual machines:

<img alt="image" src="https://github.com/user-attachments/assets/4e4a0363-ae1c-4cba-8596-b0bc0f0e4343" />

### 3. Validation of the configuration

✅ Creation of a new VLAN *vmnets.70*:

<img alt="image" src="https://github.com/user-attachments/assets/004583b1-1a02-4f38-9f65-455f10528390" />

✅ Pinging of `10.7.0.254` from an *hyps0701* shell to test connectivity:

<img alt="image" src="https://github.com/user-attachments/assets/d4389d70-ab5b-4c80-9a88-24356e30e4ea" />

## III. Deployment of a first virtual machine in *hyps0701*

✅ Creation of a new *deb1* virtual machine:

1. ✅ Usage of the previously downloaded ISO image;

2. ✅ Disk size set at 4GB (instead of 8 to save storage);

3. ✅ VirtIO set as BUS/device;

4. ✅ Firewall disabled for the network and VLAN tag value set at 70.

<img alt="image" src="https://github.com/user-attachments/assets/b0e6abcc-d03a-4402-905b-f16b63231bf1" />

✅ Successful boot and login into the new *deb1* virtual machine:

<img alt="image" src="https://github.com/user-attachments/assets/9a64a888-60aa-40ae-ae9c-2d49282d09d1" />

✅ Working connectivity for *deb1*:

<img alt="image" src="https://github.com/user-attachments/assets/d24dba5c-c6ec-48ca-84b5-56e06203d9bb" />
