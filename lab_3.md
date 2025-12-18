# Lab 3 : Active Directory

## I. Cleanup

✅ Empyting the local storage (at least, as muc as possible);

✅ Removal of ZFS storage:

<img alt="image" src="https://github.com/user-attachments/assets/b64b79ca-3250-46e5-ba2d-dcc2f6d404f0" />

✅ Creation of a new directory space:

- ✅ Creation of a directory on the hypervisor *hyps0701* itself;
  
  <img alt="image" src="https://github.com/user-attachments/assets/e9abd734-fa05-49e1-aaa0-e6accb205a54" />

- ❓ Creation of a directory at the datacenter level. ⇒ Lacks detail!

## II. Creating two Windows virtual machines

✅ Downloading Windows server on the directory we created on *hyps0701*:

<img alt="image" src="https://github.com/user-attachments/assets/2bc6a5a3-a210-44b0-94c9-06e612a40a39" />

✅ Downloading virtIO drivers for Windows:

<img alt="image" src="https://github.com/user-attachments/assets/0a638c67-1038-4229-8f6d-02065537fbcb" />

✅ Creation of two virtual machines, each of 20GB size:

<img alt="image" src="https://github.com/user-attachments/assets/a56f4a77-3f43-42e6-abfb-b6fb9de80891" />

✅ Assigning each machine in a separate subnet:

- winserver → 

## III. Configuration of the domain

This is the naming convention that will be used for our machines:

| Description of the node | Owner of the machine | GID | Serial |
| ----------------------- | -------------------- | --- | ------ |
| LLL                     | L                    | NN  | NN     |

3 lettre pour decrire la node, 1 lettre a qui la machine est , 2 chiffre GID, puis 2 chiffre un serial

Our two machines have been renamed as follows:

winserver → `h01r0701`

winclient → `h01r0702`

✅ Renaming both machines to conventional names.

- winserver to h01r0701:
  
  <img alt="image" src="https://github.com/user-attachments/assets/4c6c33ce-e5c9-4366-9a3e-b71cb125c614" />

- winclient to h01r0702:
  
  <img alt="image" src="https://github.com/user-attachments/assets/c5e86d13-a984-4777-ae2b-a6bea8000624" />

✅ Setting the correct time zone in *Control Panel* on both VMS:

<img alt="image" src="https://github.com/user-attachments/assets/3b0330e5-bc64-4365-8aca-399fec4df64d" />

✅ Giving the IP address `10.7.0.10/24` to the server:

<img alt="image" src="https://github.com/user-attachments/assets/2280b71b-1ea1-4755-bd50-3c8c88f88b51" />

✅ Configuring roles and services:

<img alt="image" src="https://github.com/user-attachments/assets/b6c0685e-bbec-4387-9212-409de5998dd4" />

✅ Giving the server the `g07_hyps0701.lab` TLD:

<img alt="image" src="https://github.com/user-attachments/assets/2963723e-96a4-4139-a44b-cacb89f97517" />

✅ Installation and configuration seem ok:

<img alt="image" src="https://github.com/user-attachments/assets/9a45e683-75ed-4fc1-8a04-a0aebdfcff01" />

## IV. Managing Active Directory (AD) with the Active Directory Users and Computer (ADUC) Console

✅ Creation of three new OU called *OU_Users* (because "users" is already taken and cannot be removed), *OU_Groups* and *OU_Computers*:

<img alt="image" src="https://github.com/user-attachments/assets/b5d68e31-24ef-4d15-aa74-b5b7cb638879" />

✅ Creation of a new user *Bastien Chevillard* in *OU_Users*:

<img alt="image" src="https://github.com/user-attachments/assets/76b5b795-22f2-40f4-ae7d-7aff1e0bfdbd" />

✅ Creation of a new *students* group in *OU_Groups*:

<img alt="image" src="https://github.com/user-attachments/assets/de1694db-dba5-407f-9e96-7f5abb878bd0" />

✅ Addition of the new user to the *students* group:

<img alt="image" src="https://github.com/user-attachments/assets/ddd36b1c-2768-4e42-9cd5-99b3d2ab25e9" />

✅ Setting up of the server as DNS server on the client:

<img alt="image" src="https://github.com/user-attachments/assets/bc5eb80b-f210-45ae-a798-121b9f884ed5" />

✅ Joining the domain from the client:

Done.

✅ Connection to the new user from the client:

<img alt="image" src="https://github.com/user-attachments/assets/8653a2ef-a9cc-4ae1-83ee-2e2ab9a01895" />

## V. Domain management

✅ Set up NTP settings

![](file:///home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-18-17-21-41-image.png?msec=1766074901177)

❎ Set up a password policy

![](file:///home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-18-17-23-30-image.png?msec=1766075010795)

I am too lazy to do it because of how painful the connection to the infrastructure is today, but this is where this policy has to be configured.

✅ Allow RDP connections from all members in the *students* group

![](file:///home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-18-17-26-49-image.png?msec=1766075209261)

Sorry not sorry but the students group is not showing and I am fed up with this. But basically you'd have to select the group, right-click, click new then navigate througout all the menus to add a policy that would allow RDP.

## VI. Questions

*What does the acronym "fsmo" stand for in this course? Briefly explain the
associated concept.* (answered by Le Chat 🐱)

Flexible Single Master Operations → FSMO roles are specialized, single-master tasks performed by specific domain controllers (DCs) in an Active Directory forest or domain. These roles ensure consistency and prevent conflicts in multi-master environments.

*What is a GPO? What is it for?*

It's a group policy, vulgarly said a "rule" applied to a "group" or object within the hierarchy.

*In User Groups, what is the difference between a Security Group and a Distribution
Group? What are the possible scopes of a Security Group and what does each
scope mean?*

Don't know.


