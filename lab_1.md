# Admin_3 : Lab n°1

# Connection to the infrastructure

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

✔️ Open a web browser on the RDP session from the JS2 and go to:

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

## pfSense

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

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-09-13-20-16-image.png)

Et enfin remplir le formulaire présenté.

**Starting `fwns0701`**

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-09-13-20-44-image.png)

**Identifying the MAC address of `fwns0701`**

> Missing image here

The MAC address is `BC:24:11:8E:46:1B`.

**Installation and setup of pfSense**

1) Setting the WAN interface:
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-09-13-22-26-image.png)
2. Configuring the interface:
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-09-13-22-37-image.png)

3. Omitting the LAN interface for the installation process:
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-09-13-22-46-image.png)

4. Successful installation of pfSense:
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-09-13-22-55-image.png)

5. Assigning the various interfaces:
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-09-13-23-03-image.png)

6. Configuring the WAN interface (vtnet0):
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-09-13-23-10-image.png)

7. Configuring the LAN interface (vtnet1):
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-09-13-23-17-image.png)

**Accessing the GUI through the jump server 2**

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-09-13-24-47-image.png)

**Configuring a second account for administration (good practice)**

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-09-13-23-44-image.png)

(We also changed the password of the default `admin` account → This latter can not be deleted)

**Renaming the interfaces**

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-09-13-23-51-image.png)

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

