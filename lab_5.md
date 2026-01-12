# Laboratory 5 : SNMP

Author : Julien Willems

---

# I. Creating a new virtual machine for the monitoring server

- This Debian image was downloaded in the storage we previously created to store Windows Server 25's ISO file and VirtIO Drivers ;
  
  <img alt="image" src="https://github.com/user-attachments/assets/52bf4c13-5f92-463f-98e0-4a6b532804ed" />

- Creation of a new virtual machine ms0701 using the Debian operation system ;

- IP address for this virtual machine is 10.7.0.250/24 ;

- All packages were updated after successful installation of Debian ;

- Docker was installed on this host following [this tutorial](https://docs.docker.com/engine/install/debian/).
  
  <img alt="image" src="https://github.com/user-attachments/assets/4dc29c46-7a7d-4f2a-afc2-a74f72f87eda" />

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
  
  <img alt="image" src="https://github.com/user-attachments/assets/c2592424-b8bf-457a-877f-1f96e91188a0" />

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

<img alt="image" src="https://github.com/user-attachments/assets/73005dbb-2c7d-4eb6-9b6b-43516c6a829f" />


