## Launched VM Instance 

<img width="981" height="339" alt="image" src="https://github.com/user-attachments/assets/27420c67-5e19-4555-b45a-c15ec3f183f9" />

## Task 8: Initialise and mount the volume, inside the instance

<img width="558" height="367" alt="image" src="https://github.com/user-attachments/assets/6b3f3225-0a2d-4bb7-935b-923b04a08409" />

Make the directory then mounted the volume to the new folder and confirmed that it had mounted 

<img width="461" height="243" alt="image" src="https://github.com/user-attachments/assets/cd160271-0a9d-4b7f-9bbc-21d8147be93e" />

Showed the volume mounted with its expected size 

<img width="343" height="49" alt="image" src="https://github.com/user-attachments/assets/4f44f27a-360a-4120-ad28-2c9ec3f9b8b4" />

** Part 5 – Setting Up the OpenStack CLI **

> Important
Run every command from here on inside the VM you just built, over the SSH session
from Part 3 - not on your own laptop. Two more notes before you start: if you deleted your
key pair after an earlier attempt at this lab, generate a new one and keep it for future use;
and prepend

## Task 9: Create and activate a Python virtual environment

```bash
sudo apt update
sudo apt install -y python3-virtualenv
virtualenv id720
source id720/bin/activate
```

<img width="1172" height="99" alt="image" src="https://github.com/user-attachments/assets/fab584c5-1095-44ed-81dd-58f0c7716d9c" />

Confirmed that my shell prompt was prefixed with id720

<img width="294" height="31" alt="image" src="https://github.com/user-attachments/assets/bb4a93ca-1b23-4407-bfad-3b1056e162f5" />


## Task 10: Install the OpenStack client tools

<img width="1174" height="477" alt="image" src="https://github.com/user-attachments/assets/509e6261-0fb8-48f4-b1d9-14061601c1ca" />


Checked OpenStack version

<img width="303" height="45" alt="image" src="https://github.com/user-attachments/assets/20473517-69a7-4709-9e0d-f8bebf23bd2b" />

## Task 11: Download and source your credentials (RC file)

<img width="549" height="101" alt="image" src="https://github.com/user-attachments/assets/57f1d054-76a2-4376-9c53-07fef038c00d" />

> Important
These settings do not persist across login sessions. If you log out and log back in, both
of the following are needed again before any openstack command will work:
```bash
source id720/bin/activate
source <project>-openrc.sh
```

## Task 12: Find a free subnet range

<img width="839" height="139" alt="image" src="https://github.com/user-attachments/assets/bbc016ab-9084-4db9-ace5-9c7df1713727" />

## Task 13: Create your network, subnet, and router

<img width="488" height="473" alt="image" src="https://github.com/user-attachments/assets/b2d4f55f-68a7-49ff-b727-82466167906a" />

<img width="784" height="394" alt="image" src="https://github.com/user-attachments/assets/82d20464-6511-4110-bb5a-886c0e206eb7" />

Confirmed the name of the external network

<img width="1181" height="108" alt="image" src="https://github.com/user-attachments/assets/c611903a-c346-43b0-9ed6-c897c7d1cce9" />

Created router 

<img width="478" height="332" alt="image" src="https://github.com/user-attachments/assets/5ed2aba4-e36e-4110-80f3-f370f458e360" />

## Task 14: Launch your VM

```bash
openstack server create --image ubuntu-20.04-x86_64 \
--security-group lab6-secgrp \
--key-name hazel-key \
--flavor c1.c1r1 \
--network hazel-net \
hazel-server
```
<img width="1096" height="257" alt="image" src="https://github.com/user-attachments/assets/3afaca59-6234-45e5-b242-f734c5c1facf" />


### Flag Meaning
--image Which OS image to boot from — the CLI equivalent of the Source tab.
--security-group Which firewall ruleset to attach — the Security Groups tab.
--key-name Which key pair to install for SSH access — the Key Pair tab.
--flavor Which vCPU/RAM/disk bundle to request — the Flavor tab.
--network Which network to attach the instance’s port to — the Networks tab.

## Task 15: Verify the instance came up

Ran the command : `openstack server show hazel-server`

<img width="1102" height="464" alt="image" src="https://github.com/user-attachments/assets/88ca95ba-5f01-4418-9587-7f2fdaa837be" />

## Task 16: Allocate and associate a floating IP

Created it first 

<img width="451" height="353" alt="image" src="https://github.com/user-attachments/assets/9f67ebae-68be-44ea-9e06-de58033f63f7" />

Attached it and verified

<img width="1183" height="129" alt="image" src="https://github.com/user-attachments/assets/bcafebef-6ca2-4825-befa-8a6453a9573a" />

## Task 17: Log in to your CLI-created VM

`ssh -i openstack.key ubuntu@103.250.343.47`

<img width="203" height="66" alt="image" src="https://github.com/user-attachments/assets/27372611-5d28-48e1-a9f4-0d7af56f6ab1" />

## Task 18: Create a working directory

<img width="285" height="47" alt="image" src="https://github.com/user-attachments/assets/7da7141a-761e-49e6-a121-73a8cd18d9fa" />

## Task 19: Download a clouds.yaml file

<img width="247" height="39" alt="image" src="https://github.com/user-attachments/assets/26372d13-952e-4774-81eb-411e4731a04e" />


Set permission since i added my password 

<img width="390" height="28" alt="image" src="https://github.com/user-attachments/assets/58eabf73-ec59-49ea-a05e-6f94f3f51c42" />


## Task 20: Write a first connection script

Created the connect.py file 

<img width="665" height="113" alt="image" src="https://github.com/user-attachments/assets/108f2edd-a3b6-4eac-961b-19e5ab855216" />

Ran the script and saw the instances that were created

<img width="382" height="139" alt="image" src="https://github.com/user-attachments/assets/0afdd0f5-93d6-4508-86e1-ba871a7d3c11" />

## Task 21: Search for one specific server by name

```bash
import openstack

conn = openstack.connect(cloud='catalystcloud') # match the name from your clouds.yaml
target_server_name = "hazel-server"

for server in conn.compute.servers():
    if server.name == target_server_name:
       print(server)
       break
else:
   print(f"Server '{target_server_name}' not found.")
```

The script updated

<img width="673" height="216" alt="image" src="https://github.com/user-attachments/assets/2b3f84b4-da25-4d4a-8b94-180f1e0a1af6" />

Ran the script 

<img width="1174" height="205" alt="image" src="https://github.com/user-attachments/assets/e70fcd85-752e-44bd-aa38-f5069e047d4d" />


## Task 22: Find your server and read its addresses

```bash
  GNU nano 4.8                                                                   connect.py
import openstack

conn = openstack.connect(cloud='catalystcloud')
server = conn.compute.find_server('hazel-server')

if server:
   full = conn.compute.get_server(server.id) # fetch full record
   print(full.name, full.status)
   print(full.addresses)
else:
   print("No matching server found.")

```
Script updated

<img width="695" height="231" alt="image" src="https://github.com/user-attachments/assets/82d84b30-7183-4fe0-84a4-c8afe5df453e" />

Ran the script 

<img width="1184" height="96" alt="image" src="https://github.com/user-attachments/assets/a7550d4d-0fcb-405b-afca-63d6afc5255e" />

## Task 23: Delete the CLI-created resources, in dependency order

<img width="645" height="138" alt="image" src="https://github.com/user-attachments/assets/da658838-f447-4e9f-bb2e-1a6bdcefa621" />
