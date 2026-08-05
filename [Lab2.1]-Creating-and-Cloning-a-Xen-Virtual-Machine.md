## Part 1: Creating a disk partition & Create a guest in domU

Found the name of our volume group with the command : vgs

<img width="367" height="83" alt="image" src="https://github.com/user-attachments/assets/61bc61f5-afcb-4d2b-84a3-dfd59ef1ca43" />


Created a new volume for our guest with the command:
 `sudo lvcreate -L 10G -n lab2_1_vol /dev/ubuntu-vg`

<img width="520" height="32" alt="image" src="https://github.com/user-attachments/assets/b1487ea9-09eb-4715-a025-c237b1cf4554" />

Confirmed it exists

<img width="669" height="77" alt="image" src="https://github.com/user-attachments/assets/4b3fea22-499e-4bab-92a8-2affd9b48cf7" />

Ran this command  ls -l /dev/ubuntu-vg/lab2_1_vol

<img width="525" height="44" alt="image" src="https://github.com/user-attachments/assets/d9203d60-fbe1-4b7c-a758-6553d68ec088" />

## Task 2 Get the Ubuntu installer kernel and initrd

`Ran the command `ls -l ` and found vmlinuz and initrd.gz present

<img alt="image" src="https://github.com/user-attachments/assets/961e8a3b-8ac2-4a68-9b1c-8a922b2f021f" />


## 1.3 Write the installer configuration file
ran the following: 
```bash
cd /etc/xen
cp xlexample.pvlinux lab2_1vm.cfg
```

<img width="456" height="76" alt="image" src="https://github.com/user-attachments/assets/06481221-397a-4615-af1d-1f9382862c92" />

Created /etc/xen/lab1 2-install.cfg for bytetrio

<img width="603" height="742" alt="image" src="https://github.com/user-attachments/assets/1da42875-62fb-4bc5-bfbc-7b69d4e8532a" />

Created /etc/xen/lab1 2-install.cfg for trio1

<img width="578" height="749" alt="image" src="https://github.com/user-attachments/assets/fef21168-4ecf-4b09-a201-1b83908ca4ea" />

## Task 4: Ran the installer as a guest domain
Started the guest and attached to its console using the following command:
`sudo xl create -c /etc/xen/lab2_1vm.cfg`

Made trio1 username:Clone0

Made bytetrio username:Clone1

## Task 5: Write the real configuration file

Updated the configuration 

<img width="933" height="485" alt="image" src="https://github.com/user-attachments/assets/6bc93aed-0fc0-43c2-bf3f-b3c635d041d6" />

Updated Config
<img width="938" height="482" alt="image" src="https://github.com/user-attachments/assets/e4fa907f-54a4-4147-b21e-1921beb8dbe9" />

## Task 6: Started it and logged in

`sudo xl console lab2_1vm`

<img width="769" height="123" alt="image" src="https://github.com/user-attachments/assets/c02ef743-1f6a-4d61-8fad-848907d7947a" />

Task 6, how to get to the User:
<img width="590" height="191" alt="image" src="https://github.com/user-attachments/assets/5fe8a152-9cc3-4d31-b096-3ed40b468dee" />

Confirming its a healthy domain

<img width="317" height="51" alt="image" src="https://github.com/user-attachments/assets/9f8d2a9b-b075-4ae6-83f3-b524fab5d73a" />

`lsblk``

<img width="308" height="85" alt="image" src="https://github.com/user-attachments/assets/f6408e58-70cc-4a62-9fc8-cc8b0fb4f3f6" />

`lspci` : Was empty to show no emulated hardware 


<img width="254" height="45" alt="image" src="https://github.com/user-attachments/assets/067c4144-8769-4d6f-96a4-bc98372a2149" />


networking works, via the xenbr0 bridge

<img width="733" height="311" alt="image" src="https://github.com/user-attachments/assets/92aae75c-5b02-4c63-927a-13ea05c2730b" />

## Task 7: Update, then cleanly shut down the base guest

To exit the Users: type 'exit' to get to the logout screen. Hold ctrl and press ]

Inside the guest apply updates
<img width="500" height="178" alt="image" src="https://github.com/user-attachments/assets/289248ef-a753-41d7-bf7c-53a74d336e3f" />

Logout of guest and shutdown lab2_1vm
<img width="561" height="183" alt="image" src="https://github.com/user-attachments/assets/58ab95ee-a0e1-41da-a669-bb8792ed7ff3" />


## Task 8: Snapshot the base volume twice
Creating clones
<img width="684" height="245" alt="image" src="https://github.com/user-attachments/assets/fd5bdf3b-cfc2-4920-aec8-9e380de28cd3" />
<img width="673" height="250" alt="image" src="https://github.com/user-attachments/assets/94342c9d-b770-4079-a6c5-f5065c630da8" />


## Task 9: Write per-clone config files
Name, Memory, Disk, MAC
<img width="937" height="491" alt="image" src="https://github.com/user-attachments/assets/07bfe446-81b7-4c2a-b54c-252e5c84c3f1" />
<img width="933" height="509" alt="image" src="https://github.com/user-attachments/assets/7f46afd2-ba47-477c-a275-4ef668c8d0e8" />


## Task 10: Launch Clones
<img width="365" height="73" alt="image" src="https://github.com/user-attachments/assets/fdcad4de-71b3-4db4-9e91-826a6f83a0ca" />
<img width="566" height="105" alt="image" src="https://github.com/user-attachments/assets/45190043-d67b-40fa-97d4-418f0479f99f" />
<img width="563" height="82" alt="image" src="https://github.com/user-attachments/assets/6150da88-9ec9-4b3a-b32b-2d2c88cf58fe" />

log into the clones and look at root filesystem
<img width="475" height="233" alt="image" src="https://github.com/user-attachments/assets/96e12d7d-9e5b-4029-9d66-d3f076eb5eba" />


## Task 11: Individualise each clone

Regenerated a unique machine ID

<img width="505" height="104" alt="image" src="https://github.com/user-attachments/assets/d50b5629-a03e-4a24-baca-946fc25cce7a" />

 Regenerated unique SH host keys 

<img width="540" height="139" alt="image" src="https://github.com/user-attachments/assets/e9a55fed-6b88-47f2-8ca1-700ecb5f075c" />

Rebooted 

<img width="396" height="368" alt="image" src="https://github.com/user-attachments/assets/280736d8-46d2-404c-8187-1ed5d9c961b9" />

Confirmed the clones are distinct 

Clone 1

<img width="705" height="411" alt="image" src="https://github.com/user-attachments/assets/c3299d98-3eed-474e-ac25-aabddc4a622e" />

Clone 2

<img width="701" height="416" alt="image" src="https://github.com/user-attachments/assets/992ac693-fec3-4ee5-805b-f631b2a5e234" />


## Task 12: Wrote a clone and launch script

```bash

#!/bin/bash

NAME=$1
MAC=$2

VG="ubuntu-vg"

lvcreate -s -L 1G -n $NAME /dev/$VG/lab2_1_vol

cat > /etc/xen/$NAME.cfg << EOF
name = "$NAME"
memory = 512
vcpus = 1

bootloader = "/usr/lib/xen-4.11/bin/pygrub"

disk = [ 'phy:/dev/$VG/$NAME,xvda,w' ]

vif = [ 'mac=00:16:3e:00:00:$MAC,bridge=xenbr0' ]

on_poweroff = 'destroy'
on_reboot = 'restart'
on_crash = 'restart'
EOF

xl create /etc/xen/$NAME.cfg

```
<img width="750" height="464" alt="image" src="https://github.com/user-attachments/assets/53c5cb61-218d-4a8d-979c-b1da4bcb400e" />

Ran the script on trio1

<img width="736" height="438" alt="image" src="https://github.com/user-attachments/assets/46f92567-d9a6-4f15-868b-f9632106479d" />

Ran the script on bytetrio

<img width="587" height="157" alt="image" src="https://github.com/user-attachments/assets/4be7b117-9914-4fb5-902c-05d93b475318" />


Cleaned up the clones on trio1

<img width="674" height="379" alt="image" src="https://github.com/user-attachments/assets/2025fe13-f6cf-4901-8b9c-b6b2ea26bd4c" />



