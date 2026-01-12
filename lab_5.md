# Laboratory 5 : SNMP

Author : Julien Willems

---

# I. Creating a new virtual machine for the monitoring server

- This Debian image was downloaded in the storage we previously created to store Windows Server 25's ISO file and VirtIO Drivers ;
  
  ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2026-01-12-15-58-41-image.png)

- Creation of a new virtual machine ms0701 using the Debian operation system ;

- IP address for this virtual machine is 10.7.0.250/24 ;

- All packages were updated after successful installation of Debian ;

- Docker was installed on this host following [this tutorial](https://docs.docker.com/engine/install/debian/).
  
  ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2026-01-12-16-50-47-image.png)

## II. Installation of LibreNMS on ms0701

- The following commands were executed to clone the official project to ms0701 and setting it up: ([source](https://docs.librenms.org/Installation/Docker/))
  
  ```shell
  mkdir librenms
  cd librenms
  wget https://github.com/librenms/docker/archive/refs/heads/master.zip
  unzip master.zip
  cd docker-master/examples/compose
  ```

- The .env file was edited to replace the MYSQL_PASSWORD with our own secret (check the password manager to retrieve it) ;

- The application was then launched with the following command:
  
  ```shell
  sudo docker compose -f compose.yml up -d
  ```

- Using a browser, we navigated to `localhost:8000` and set up an administrator user ;
  
  ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2026-01-12-18-10-35-image.png)

## III. Setting up the Proxmox nodes

- The `snmpd` package was installed on both nodes:
  
  ```shell
  apt update && apt install snmpd
  ```

- The service was configured by editing the `/etc/snmp/snmpd.conf` file: (don't forget to .bak it before)
  
  ```
  rocommunity public 10.7.0.250
  sysLocation "EPHEC - Network Lab"
  sysContact  j***@***.be
  ```

- The service was then restarted:
  
  ```shell
  systemctl restart snmpd && systemctl status snmpd
  ```

## IV. Adding the nodes into LibreNMS

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2026-01-12-18-34-00-image.png)


