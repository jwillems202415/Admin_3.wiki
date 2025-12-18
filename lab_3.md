# Lab 3 : Active Directory

## I. Cleanup

✅ Empyting the local storage (at least, as muc as possible);

✅ Removal of ZFS storage:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-24-11-22-37-image.png)

✅ Creation of a new directory space:

- ✅ Creation of a directory on the hypervisor *hyps0701* itself;
  
  ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-24-12-53-44-image.png)

- ❓ Creation of a directory at the datacenter level. ⇒ Lacks detail!

## II. Creating two Windows virtual machines

✅ Downloading Windows server on the directory we created on *hyps0701*:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-24-13-56-35-image.png)

✅ Downloading virtIO drivers for Windows:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-24-15-32-42-image.png)

✅ Creation of two virtual machines, each of 20GB size:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-11-28-11-59-00-image.png)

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
  
  ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-10-12-37-41-image.png)

- winclient to h01r0702:
  
  ![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-10-12-38-26-image.png)

✅ Setting the correct time zone in *Control Panel* on both VMS:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-10-12-51-13-image.png)

✅ Giving the IP address `10.7.0.10/24` to the server:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-10-12-49-43-image.png)

✅ Configuring roles and services:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-10-13-02-21-image.png)

✅ Giving the server the `g07_hyps0701.lab` TLD:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-10-13-13-42-image.png)

✅ Installation and configuration seem ok:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-10-13-28-21-image.png)

## IV. Managing Active Directory (AD) with the Active Directory Users and Computer (ADUC) Console

✅ Creation of three new OU called *OU_Users* (because "users" is already taken and cannot be removed), *OU_Groups* and *OU_Computers*:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-18-15-58-23-image.png)

✅ Creation of a new user *Bastien Chevillard* in *OU_Users*:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-18-16-07-36-image.png)

✅ Creation of a new *students* group in *OU_Groups*:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-18-16-17-10-image.png)

✅ Addition of the new user to the *students* group:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-18-16-16-19-image.png)

✅ Setting up of the server as DNS server on the client:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-18-16-30-01-image.png)

✅ Joining the domain from the client:

Done.

✅ Connection to the new user from the client:

![](/home/he202415/.var/app/com.github.marktext.marktext/config/marktext/images/2025-12-18-16-50-59-image.png)

## V. Domain management

- Set up NTP settings

- Set up a password policy

- Allow RDP connections from all members in the *students* group

## VI. Questions

*What does the acronym "fsmo" stand for in this course? Briefly explain the
associated concept.*

*What is a GPO? What is it for?*

*In User Groups, what is the difference between a Security Group and a Distribution
Group? What are the possible scopes of a Security Group and what does each
scope mean?*

I just want to point out that this laboratory was one of the most painful and unpleasant experiences I ever had at school. The infrastructructure we had to work on was extremely unreliable. It took ages to complete this work because most of the time, when I tried to get the work done, the infrastructure was either faulty, or the jump server could not be reached, even within the school, or when it did work, the connection was extremely unstable and it kept crashing all the time. It really crippled my will to retry again the next time. I really hated every second of this laboratory 👎
