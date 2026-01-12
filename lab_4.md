# Laboratory 4 : Active Directory & FSMO

Author : Julien Willems

---

For lab 4, I had once again to redo everything from scratch.

I decided to include both DCs and clients within the same subnet for simplicity but I know it is bad practice.

The new domain is called *group07.lab*.

The new machines are *dc0701*, *dc0702* and *wc0701*.

<img alt="image" src="https://github.com/user-attachments/assets/d17c1eea-4223-4608-86d8-0e6250308f9d" />

---

## I. Deploying a second domain controler

- The machine *dc0702* has received the IP `10.7.0.11/24`, *dc0701* was set as it DNS resolver and it has joined the domain *group07.lab*.

- The roles Active Directory <u>Domain Services</u> and <u>DNS Server</u> were then added, then the machine got promoted to Domain Controler of an existing domain, our case *group07.lab*. The credentials for Aministrator@group07.lab and the DSRM password were provided.

- The success of the operation was verified when checking whether dc0702 was present in the domain controlers panel.
  
  <img alt="image" src="https://github.com/user-attachments/assets/c615106e-1a0a-4324-ab88-3472b27aa68a" />

## II. Failure tests

### FSMO - Schema Master

dc0701 currently holds all FSMO roles. This is very bad because if this latter fails, all operations tied to these roles become unavailable for any other DC. Executing the following command will prove this:

```powershell
netdom query fsmo
```

<img alt="image" src="https://github.com/user-attachments/assets/410edde0-5040-408a-b5f7-0f2abe286b7d" />

- dc0701 was shut down. We then tried to perform an operation using ADSI Edit tied to the Schema Master role:
  
  <img alt="image" src="https://github.com/user-attachments/assets/f95d2b1e-ff35-4f97-90fa-b69d71a49fa5" />  

- The following error showed up:
  
  <img alt="image" src="https://github.com/user-attachments/assets/e49fc895-c46f-462a-8fb9-faae25059240" />

### Domain Naming Master

dc0701 is still shut down, so any operation tied to the D.N.M. role (that dc0701 holds) is unavailable.

- Opening the Active Directory Domains and Trust console alredy showed an error:
  
  <img alt="image" src="https://github.com/user-attachments/assets/5f4a50b9-3757-45e0-943d-29ec08725b51" />

- Trying to reach the Operation Master within the console showed another error:
  
  <img alt="image" src="https://github.com/user-attachments/assets/eb7cba2a-03a3-4652-99d1-76dcbeb1fb20" />

### RID Master

This test did not fail despite dc0701 being down because each DC has its own RID pool. This means that as long as this pools has available entries, the DC this pool belongs to will not need to request an additionnal entry to the RID Master.

### PDC Emulator

dc0701 remains unavailable. For this test, the *Active Directory Users and Computers* console was opened. We tried to edit, remove or add GPOs, but an error kept appearing stating that the DC holding the PDC role is unavailable.

<img alt="image" src="https://github.com/user-attachments/assets/127fa10a-754a-4fc7-82d8-a97b6cdf37d2" />

### Infrastructure Master

- A new subdomain of group07.lab was created : `temp.group07.lab` ;

- A new user member of this domain was created : Temp User ;

- As long as dc0701 is down, the secondary DC can no longer resolve the username "Temp User". It will instead show a raw SID.

## III. Role Migration

Using the PowerShell, it is possible to migrate veru quickly the roles between several servers. The following command allows this:

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "dcss070x" -OperationMasterRole 0,1,2,3,4
```

The numbers at the end mean the following:

| Number | Role                 |
| ------ | -------------------- |
| 0      | PDCEmulator          |
| 1      | RIDMaster            |
| 2      | InfrastructureMaster |
| 3      | SchemaMaster         |
| 4      | DomainNamingMaster   |
