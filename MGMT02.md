## Table of Content / RVTM
1. [MGMT02 box setup - RVTM 3](#Setup)
2. [Ansible setup - RVTM 3](#Ansible)
3. [Install Packages Playbook - RVTM 11/12](#Install-Packages-Playbook)
4. [Create Local Linux User - RVTM 13](#Create-Local-Linux-User)
5. [Create Windows Domain User - RVTM 14](#Create-Windows-Domain-User)


***

# Setup

<img width="960" height="435" alt="image" src="https://github.com/user-attachments/assets/9f98adb9-ae18-43f6-8d48-9816033b5268" />


<img width="930" height="236" alt="image" src="https://github.com/user-attachments/assets/b271f424-d6fa-44b8-b8cf-4f27b76f999a" />


Create local admin, set hostname, set password

<img width="425" height="223" alt="image" src="https://github.com/user-attachments/assets/97bbe23e-93c7-4118-968f-6a054697af58" />

# Ansible

Make Deployer Acc, no password

<img width="579" height="127" alt="image" src="https://github.com/user-attachments/assets/0a66f939-7f79-472d-a09f-d16484836fe3" />


Run ssh-copy-id deployer@172.16.1.x on every machine we will manage

<img width="378" height="309" alt="image" src="https://github.com/user-attachments/assets/262b9011-57f4-4f69-aafb-ce4df7bf1dde" />

<img width="744" height="581" alt="image" src="https://github.com/user-attachments/assets/a6e831b5-7157-49a6-bbae-15fd9b3189ce" />

### Disable SSH Root Login
<img width="1105" height="708" alt="{EDEF5B37-ECED-451C-B58F-132EC1892619}" src="https://github.com/user-attachments/assets/75b2c702-30be-46bf-a649-cf8f35823680" />


# Install Packages Playbook

### Make Playbook
<img width="269" height="278" alt="image" src="https://github.com/user-attachments/assets/53dbaae6-cb95-4271-8b0c-1afa65fc20b8" />

### Run Playbook
<img width="1028" height="419" alt="image" src="https://github.com/user-attachments/assets/c51663bc-1805-4b1d-a6a9-e5504f492f29" />

# Create Local Linux User

This playbook creates the local user "guest: on all linux machines, and the user must change their password on their initial login.

### Make Playbook
<img width="773" height="326" alt="image" src="https://github.com/user-attachments/assets/3cb34037-e69b-40df-8bcb-ff5690a9ea24" />


### Run Playbook
<img width="956" height="469" alt="image" src="https://github.com/user-attachments/assets/879ef824-fac3-49db-a073-ec47b7622c76" />

### Verify

<img width="483" height="166" alt="image" src="https://github.com/user-attachments/assets/502df1c3-3226-45e9-a83e-0494732b49c1" />


# Create Windows Domain User

````
# Make Sure collection is installed
ansible-galaxy collection install microsoft.ad
````

### Make Playbook
<img width="778" height="201" alt="image" src="https://github.com/user-attachments/assets/fef6a4ba-a4a3-42b6-986c-23c9147dceb7" />


### Run Playbook
<img width="931" height="219" alt="image" src="https://github.com/user-attachments/assets/576c3002-6f94-473b-a901-a1b72bfcaf9e" />

### Verify
<img width="708" height="249" alt="image" src="https://github.com/user-attachments/assets/47b0c713-3d47-4200-977c-b75f3b7ad8f2" />






