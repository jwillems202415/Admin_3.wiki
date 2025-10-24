
# Admin_3 : Lab n°1

⛔ AI slop: No generative artificial intelligence tools were used in the writing of this page, thank you.

## I. Connection to the infrastructure

### Connect to the Jump server 2

Be sure you are on an EPHEC network. You can use EPHEC's VDI if necessary.

✔️ Install an RDP client like Remmina.

Now we will connect to jump server 2 using RDP as we are group n7.

✔️ In your client, enter the following:

- Server:
  
  ```
  193.190.65.82:33892
  ```

- Username:
  
  ```
  stu07
  ```

- Password:
  
  *provided*

You should now be greeted with a RDP session, on a XFCE desktop, on the Jump server 2.

<img alt="image" src="https://github.com/user-attachments/assets/3c419474-8c7a-4561-8ee6-42042942948e" />

### Connect to the Proxmox manager

ℹ️ You can only access this page when inside the EPHEC.

✔️ Open a web browser and go to:

```
https://hyp-02.lab.ephec-ti.be/
```

You will be greeted by a form:

<img alt="image" src="https://github.com/user-attachments/assets/a42ad929-dd13-41d0-81fe-ed2257974d3b" />

✔️ Enter the following details:

- User name:
  
  ```
  stu07
  ```

- Password:
  
  *provided*

- Realm:
  
  `Proxmox VE authentication server`

### Connect to pfSense's administration page

ℹ️ You can only connect to this page from the JS2.

✔️ Open a browser from JS2 and navigate to:

```
https://172.31.80.27/
```

You will be greeted by this form:

<img alt="image" src="https://github.com/user-attachments/assets/5ff7274c-4b21-43f4-8a0a-8f477a7cc6d9" />

✔️ Enter the following credentials:

- Username:
  
  ```
  stu07
  ```

- Password:
  
  *provided*

ℹ️ There is also an `admin` user, but this latter will not be used for safety reasons.

## II. pfSense

### Installation

#### Introduction

**Changing the password of the user**

User: (provided)

Change the password of the user:

```bash
passwd <new password>
```

**First connection and password change**

Aller sur [hyp-02 - Proxmox Virtual Environment](https://hyp-02.lab.ephec-ti.be/) (Si depuis la maison, d'abord se connecter sur un VDI de l'EPHEC)

Sur le formulaire, entrer l'user, le mot de passe fourni et bien sélectionner « Proxmox VE authentication server ».

Aller dans ce menu pour changer le mot de passe :

<img alt="image" src="https://github.com/user-attachments/assets/70968aba-e4cb-4994-bf24-c3058c4f0a7d" />

Et enfin remplir le formulaire présenté.

**Starting `fwns0701`**

<img alt="image" src="https://github.com/user-attachments/assets/245257f1-8391-45dd-b943-76247b617162" />

**Identifying the MAC address of `fwns0701`**

<img alt="image" src="https://github.com/user-attachments/assets/4e676389-ff9c-40d4-a4e4-559000d2d4dd" />

The MAC address is `BC:24:11:8E:46:1B`.

**Installation and setup of pfSense**

1) Setting the WAN interface:
   
   <img alt="image" src="https://github.com/user-attachments/assets/de8eda70-2baa-4d71-9595-a90e05bbb98f" />
2. Configuring the interface:
   
   <img alt="image" src="https://github.com/user-attachments/assets/27c98641-4e5c-44a6-b701-5008324553f6" />

3. Omitting the LAN interface for the installation process:
   
   <img alt="image" src="https://github.com/user-attachments/assets/eaed325d-e26d-44cc-bedd-dd92a66bf1e1" />

4. Successful installation of pfSense:
   
   <img alt="image" src="https://github.com/user-attachments/assets/f8df10a7-91db-4327-98a7-e3e35a950efc" />

5. Assigning the various interfaces:
   
   <img alt="image" src="https://github.com/user-attachments/assets/f0cb2988-9d17-4053-b2db-0fd06b86bf95" />

6. Configuring the WAN interface (vtnet0):
   
   <img alt="image" src="https://github.com/user-attachments/assets/2f69a7c4-ec0f-4994-8150-682af4d02b97" />

7. Configuring the LAN interface (vtnet1):
   
   <img alt="image" src="https://github.com/user-attachments/assets/ff82e89f-f169-4e78-8ce9-35d12a04d933" />

**Accessing the GUI through the jump server 2**

<img alt="image" src="https://github.com/user-attachments/assets/aeb077c1-45d0-412c-88d6-5224eb2ff448" />

**Configuring a second account for administration (good practice)**

<img alt="image" src="https://github.com/user-attachments/assets/5b3dcf56-7028-4134-b0e6-6d6903b0a1ae" />

(We also changed the password of the default `admin` account → This latter can not be deleted)

**Renaming the interfaces**

<img alt="image" src="https://github.com/user-attachments/assets/c29fe0da-772d-4087-a868-87cc85466b8c" />

### Configuration

✔️ Creation of the new VLAN 70 to connect the Proxmox VMs to the internet:

<img alt="image" src="https://github.com/user-attachments/assets/d3ef097a-48f2-4f3f-bce5-4d83a8dcbfe8" />

✔️ Assigning the new VLAN:

<img alt="image" src="https://github.com/user-attachments/assets/3b5ade3c-a8b4-4bb7-8e0b-727a5c69761d" />

✔️ Giving the IP address `10.7.0.254/24` to this new interface:

<img alt="image" src="https://github.com/user-attachments/assets/4f6faa1f-8d29-4e65-bf58-9c7a4e2dc585" />

✔️ Enable the interface:

<img alt="image" src="https://github.com/user-attachments/assets/1c94a3a8-0135-45c6-9b1d-bf126e236174" />

✔️ Adding a new rule:

<img alt="image" src="https://github.com/user-attachments/assets/73a4a268-9e6c-42f7-90b3-08a3e6a1707f" />

✔️ Testing the new firewall rule:

1. Reaching the management IP from the jump server:
   
   ```shell
   ping -c4 193.190.65.82
   ```
   
   Result: ✅ OK
   
   <img alt="image" src="https://github.com/user-attachments/assets/13b157ef-2468-4a24-b5a2-96eff1564786" />

2. Reaching the internet:
   
   ```shell
   ping -c4 1.1.1.1 # Regular connectivity
   ping -c4 example.com # Name resolution
   ```
   
   Result: ✅ OK
   
   <img alt="image" src="https://github.com/user-attachments/assets/5e3557b6-921b-41bc-a77b-295f87490952" />

3. Validation of the VLAN configuration:
   
   *⏳ Waiting*

✔️ Enabling a DHCP server on the interface `OPT2`:

<img alt="image" src="https://github.com/user-attachments/assets/681dfac9-e3cb-4495-993e-f52c1740d9e8" />

ℹ️ Note: pfSense has raised an alert stating that the ISC DHCP backend has reached end-of-life, and invited us to switch to a newer backend:

<img alt="image" src="https://github.com/user-attachments/assets/0937201d-274a-4759-851a-abdd581f80f8" />

## III. Proxmox

### Installation and configuration

1. Starting the `hyps0701` virtual machine:
   
   <img alt="image" src="https://github.com/user-attachments/assets/9f8c917f-5572-48e7-81f9-2615985cdd9b" />

2. Targeted disk for the installation:
   
   <img alt="image" src="https://github.com/user-attachments/assets/ac5de09e-902e-4ec4-bf2b-44371da42a45" />

3. Time zone and locale settings:
   
   <img alt="image" src="https://github.com/user-attachments/assets/e2afd464-8fab-4394-a101-6ba77af9a8d3" />

4. Setting a user, password and contact mail address:
   
   User:
   
   ```
   stu07
   ```
   
   Password:
   
   *provided*
   
   Contact mail:
   
   ```
   hyps0701.***********@simplelogin.com
   ```

5. IP addressing:
   
   The interface connected to stuMgm is `net0`, with the following MAC address: `BC:24:11:B9:1E:AF`.
   
   <img alt="image" src="https://github.com/user-attachments/assets/78909b6d-df32-4340-84f1-6986ed9db56e" />
   
   Configuring the connectivity on the virtual machine:
   
   <img alt="image" src="https://github.com/user-attachments/assets/c4a6f1bd-3e46-430e-89bd-ad4ba1315bf2" />

6. Successful installation:
   
   <img alt="image" src="https://github.com/user-attachments/assets/02df3c93-48c1-4123-8fc1-a37a7eaa6dfb" />

### Connecting to the virtual machine

To connect to this virtual machine, a web browser should be opened and needs to navigate to the following IP address:

```
172.31.80.7:8006
```

ℹ️ Please note that this address can only be reached from the jump server 2 RDP session.

<img alt="image" src="https://github.com/user-attachments/assets/b5f4338b-81bb-4fe2-8ab4-1d1c2bd09366" />

Once presented with this form, the following credentials should be used:

Please not that we encountered a critical error here during our setup process. Indeed, the user we had configurerd `stu07` is not working, we cannot use the web interface of this new virtual machine. Even today, we are unsure of the cause of this error, or even whether the person who configured the system hallucinated the request to create a non-root user. To solve this problem, we proceeded as follows:

#### Fixing the broken user

Open a console session to the virtual machine (right-click to show the dropdown menu).

<img alt="image" src="https://github.com/user-attachments/assets/913e3c1f-14b7-40d1-885d-6ea5bcb369dd" />

Once done, a console window will be shown to you. To login, the following credentials will work:

- User: `root` (this is dangerous and not recommended, but here it is the only user that works)

- Password: *provided* (it is the password that was initially assigned for the user `stu07` but it did not work because of course)

<img alt="image" src="https://github.com/user-attachments/assets/bfd2a0ec-6f35-4b07-81bd-85cdd8505224" />

ℹ️ The following commands were provided by Le Chat.

1. Enter the following command to create a new user:
   
   ```shell
   pveum user add <username>@<realm>
   ```
   
   In our case: `pveum user add stu07@pve`. `pve` is the Realm for local users.

2. This command will set a new password for the created user:
   
   ```shell
   pveum passwd <username>@<realm>
   ```
   
   In our case, this command was entered: `pveum passwd stu07@pve`. You will be then prompted to enter a password for the user.

3. Use the following command to assign a role to the user on a specific path (e.g., / for the entire system):
   
   ```shell
   pveum aclmod / -user <username>@<realm> -role <role>
   ```
   
   We entered this command for our user: `pveum aclmod / -user stu07@pve -role Administrator`.

4. Check that the user was added and has the correct permissions:
   
   ```shell
   pveum user list
   pveum acl list
   ```
   
   <img alt="image" src="https://github.com/user-attachments/assets/405f8a93-eee7-462d-9518-8ae450a76567" />

Great! You can now use the user and its credentials in the web interface. Open a browser, navigate to the IP address of the virtual machine and log in.

<img alt="image" src="https://github.com/user-attachments/assets/117a2fa7-a412-4afc-aacf-7c47dad76c1e" />

Creating a new Linux Bridge on int ens19 to join with StuVmNet
<img width="997" height="507" alt="image" src="https://github.com/user-attachments/assets/ea2c04bc-7d10-43b5-986d-9ba3c1ec1703" />

Going to HardDrive zone, into ZFS and putting both disks available in Mirror mode (raid1)
<img width="995" height="371" alt="image" src="https://github.com/user-attachments/assets/c9887a8a-d367-4f78-af7d-b402e0248ecc" />

Go into the iso image section of your hypervisor by clicking localtorage -> ISO
<img width="930" height="371" alt="image" src="https://github.com/user-attachments/assets/6fb83fe8-81c9-4890-8687-9ec29fe8ed75" />

Download the Vm via the following link : https://cdimage.debian.org/debian-cd/current/amd64/iso-ce/debian-13.1.0-amd64-netinst.iso

By entering the URL in the Download by URL tab, you should see the VM downloading herself into the hypervisor 
<img width="1125" height="713" alt="image" src="https://github.com/user-attachments/assets/fdd91dc8-442b-4787-81bc-f966c582c44e" />

To check if the infrastructure we just configure is working, create a Linux VLAN by going in the network tab of your hypervisor.
Create a new Linux Vlan as follow : 
<img width="845" height="421" alt="image" src="https://github.com/user-attachments/assets/6b559219-604a-4892-9e03-bd3879d2b079" />

Be careful , the name of the vlan should match the name of the bridge you created before. In the exemple screenshot, mistake was made on the name, it is supposed to be : vmnets


Finally, lets set up a VM using the tools we set up before to see if everything is running accordingly and to check internet connectivity.
Go to the ISO Images tab from before, Create a new VM following those steps : 

<img width="1038" height="718" alt="image" src="https://github.com/user-attachments/assets/7d95cac4-12d8-4cea-ae60-dab1013151f1" />
<img width="1052" height="757" alt="image" src="https://github.com/user-attachments/assets/8cb867c0-3cf4-46d8-989e-cfe2a0c20d23" />
<img width="993" height="727" alt="image" src="https://github.com/user-attachments/assets/39351357-2d0a-49e2-b507-6e89f84858b8" />

The important parameters to set for the VM are : 
- OS : use the debian image we downloaded 
- Disk : set BUS/Device on VirtIo Bloc and 8Go of storage 
- Network : link it to vmnets and disable Firewall

You should now have something similar to this summary :
<img width="901" height="677" alt="image" src="https://github.com/user-attachments/assets/a0dd12a5-d1c6-47f4-97ec-b30fb3500940" />

