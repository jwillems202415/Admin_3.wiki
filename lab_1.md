# Admin_3 : Lab n°1

# Connection to the infrastructure

### Connect to the Jump server 2

Be sure you are on an EPHEC network. You can use EPHEC's VDI if necessary.

Install an RDP client like Remmina.

Now we will connect to jump server 2 using RDP as we are group n7.

In your client, enter the following:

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

Open a web browser on the RDP session from the JS2 and go to:

```
https://hyp-02.lab.ephec-ti.be/
```

You will be greeted by a form:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-06-15-16-20-image.png)

Enter the following details:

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

Open a browser from JS2 and navigate to:

```
https://172.31.80.27/
```

You will be greeted by this form:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-10-06-15-20-01-image.png)

Enter the following credentials:

- Password:

- d

- d

## Installation of pfSense
