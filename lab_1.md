# Lab 1 Remake

## I. Setup of *fwns0701*

✅ Identification of the MAC address connected to the stuWan bridge:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-08-39-image.png)

### 1. Installation of pfSense

✅ Selection of the right interface, connected to stuWan, as WAN interface:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-11-15-image.png)

✅ Configuration of the WAN interface:

1. ✅ Setup of `172.31.90.7/24` as static IP address;

2. ✅ Set of `172.31.90.254` as gateway;

3. ✅ Set of `172.31.90.254` as DNS server.

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-14-59-image.png)

✅ Successful installation of pfSense:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-20-37-image.png)

### 2. Configuration of the interfaces

✅ Assignment of the various interfaces:

1. ✅ Interface attached to *stuWan* as the WAN interface;

2. ✅ Interface attached to *stuMgm* as the LAN interface;

3. ✅ Remaining interface as OPT1 interface.

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-22-49-image.png)

✅ Assignment of IP addresses to the interfaces:

- ✅ `172.31.90.7/24` as IP address for the WAN interface (vtnet0):
  
  ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-24-08-image.png)

- ✅ `172.31.80.27/24` as IP address for the LAN interface (vtnet1):
  
  ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-25-14-image.png)

✅ Successful connection to the GUI from a web browser navigating to `172.31.80.27`:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-26-09-image.png)

### 3. Configuration of basic connectivity

#### 3.a. Creation of a new interface

✅ Creation of a new VLAN `70`:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-31-56-image.png)

✅ Attachment of VLAN 70 to VMnet (interface OPT1) and assignment to a new interface:

> Totally not confusing at all 👍

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-34-40-image.png)

✅ Assigning the IP address ``10.7.0.254/24`` to the new interface:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-36-41-image.png)

#### 3.b. Creation of a new firewall rule

✅ Creation of a rule to allow trafic:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-38-09-image.png)

#### 3.c. Connectivity testing

✅ Reaching the management IP from the jump server:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-40-35-image.png)

✅ Reaching the internet:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-40-44-image.png)

✅ Validation of the VLAN configuration:

> I guess this was validated in lab 2.

### 4. Configuration of a DHCP server

✅ Creation of a DHCP service:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-41-27-image.png)

## II. Setup of *hyps0701*

### 1. Installing Promox

✅ Choice of the 8GB disks as target for the installation:

![image](https://private-user-images.githubusercontent.com/187996006/500423945-ac5de09e-902e-4ec4-bf2b-44371da42a45.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjM5MTI0MTQsIm5iZiI6MTc2MzkxMjExNCwicGF0aCI6Ii8xODc5OTYwMDYvNTAwNDIzOTQ1LWFjNWRlMDllLTkwMmUtNGVjNC1iZjJiLTQ0MzcxZGE0MmE0NS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMTIzJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTEyM1QxNTM1MTRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iZmVlOTEyZTc4MWE1MTFkMmU2ODI5YzFkODYzMWU5MjgzNjA0N2ZhODAwMjYxZGZlZDU4NzNjMDQyZTI4ZGYyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.A4YdaLlSP_FCKe6DItSESTg7PAVM_tde42kDmDpWI3E)

✅ Configuration of the network connection:

1. ✅ IP address `172.31.80.7/24` ;

2. ✅ Gateway is at `172.31.80.254` ;

3. ✅ DNS at `172.31.80.7` ;

4. ✅ FQDN is `hyps0701.lab.ephec-ti.be` ;

5. ✅ Choosing the correct interface, connected to the stuMgm bridge.

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-16-42-27-image.png)

✅ Successful boot and access from a web browser to the new machine:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-16-44-29-image.png)

### 2. Configuration

✅ Creation of a new Linux Bridge called vmnets:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-16-33-26-image.png)

✅ Creation of a new ZFS storage:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-16-32-37-image.png)

✅ Download and setup of an OS image for future virtual machines:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-16-47-59-image.png)

### 3. Validation of the configuration

✅ Creation of a new VLAN *vmnets.70*:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-16-50-26-image.png)

✅ Pinging of `10.7.0.254` from an *hyps0701* shell to test connectivity:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-16-53-19-image.png)

## III. Deployment of a first virtual machine in *hyps0701*

✅ Creation of a new *deb1* virtual machine:

1. ✅ Usage of the previously downloaded ISO image;

2. ✅ Disk size set at 4GB (instead of 8 to save storage);

3. ✅ VirtIO set as BUS/device;

4. ✅ Firewall disabled for the network and VLAN tag value set at 70.

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-16-57-38-image.png)

✅ Successful boot and login into the new *deb1* virtual machine:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-16-18-image.png)

✅ Working connectivity for *deb1*:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-23-17-17-28-image.png)
