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

### Connect to the Proxmox manager

ℹ️ You can only access this page when inside the EPHEC.

✔️ Open a web browser on the RDP session from the JS2 and go to:

```
https://hyp-02.lab.ephec-ti.be/
```

You will be greeted by a form:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-06-15-16-20-image.png)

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

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-06-15-20-01-image.png)

✔️ Enter the following credentials:

- Username:
  
  ```
  stu07
  ```

- Password:
  
  *provided*

ℹ️ There is also an `admin` user, but this latter will not be used for safety reasons.

## Installation of pfSense

### Configuration

✔️ Creation of the new VLAN 70 to connect the Proxmox VMs to the internet:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-06-15-34-52-image.png)

✔️ Assigning the new VLAN:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-06-15-39-19-image.png)

✔️ Giving the IP address `10.7.0.254/24` to this new interface:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-06-15-42-12-image.png)

✔️ Enable the interface:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-06-16-04-12-image.png)

✔️ Adding a new rule:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-06-16-05-42-image.png)

✔️ Testing the new firewall rule:

1. Reaching the management IP from the jump server:
   
   ```shell
   ping -c4 193.190.65.82
   ```
   
   Result: ✅ OK
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-06-15-50-47-image.png)

2. Reaching the internet:
   
   ```shell
   ping -c4 1.1.1.1 # Regular connectivity
   ping -c4 example.com # Name resolution
   ```
   
   Result: ✅ OK
   
   ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-06-15-53-38-image.png)

3. Validation of the VLAN configuration:
   
   *⏳ Waiting*

✔️ Enabling a DHCP server on the interface `OPT2`:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-06-16-09-12-image.png)

ℹ️ Note: pfSense has raised an alert stating that the ISC DHCP backend has reached end-of-life, and invited us to switch to a newer backend:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-06-16-02-14-image.png)
