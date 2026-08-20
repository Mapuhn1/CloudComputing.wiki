# Part 1 – Install Xen-Tools

## Task 1: Confirm your prerequisites

Trio1:

<img width="348" height="92" alt="image" src="https://github.com/user-attachments/assets/292ecd7f-6c97-403d-a7ca-3f0df248e3bf" />

ByteTrio:

<img width="343" height="77" alt="image" src="https://github.com/user-attachments/assets/4e120136-bb91-4597-9f9c-286a23b0eb69" />

## Task 2: Install the xen-tools package

<img width="955" height="1023" alt="image" src="https://github.com/user-attachments/assets/6a532a70-8759-4b9a-ad17-9d4090c78abd" />

# Part 2 – Create Your First Guest Image

## Task 3: Run xen-create-image

same on both

<img width="761" height="384" alt="image" src="https://github.com/user-attachments/assets/bc59ea33-0ef0-4578-be75-374faa2ce982" />
<img width="953" height="1030" alt="image" src="https://github.com/user-attachments/assets/37c86727-a800-4b74-b283-25154760a7fb" />

# Part 3 – Review What Was Created

## Task 4: Verify the disk: LVM volumes

Trio1

<img width="718" height="161" alt="image" src="https://github.com/user-attachments/assets/ab296fa7-0343-4e1c-a578-19a8475c055a" />

ByteTrio

<img width="700" height="150" alt="image" src="https://github.com/user-attachments/assets/03e22e9c-805c-4f5c-97af-94c4c3f30487" />

## Task 5: Verify the configuration: the guest’s .cfg file

<img width="954" height="1079" alt="image" src="https://github.com/user-attachments/assets/93235e31-143c-43f7-9767-a20fa654a935" />

## Task 6: Verify the OS: boot the guest and log in

same for both

<img width="956" height="1031" alt="image" src="https://github.com/user-attachments/assets/3060fddb-1258-40c8-889e-2a2edcf2eed3" />

cat /etc/os-release :after installed 👍 

<img width="955" height="1032" alt="image" src="https://github.com/user-attachments/assets/c0a3bb91-6315-46e9-914e-9f4e6aab80af" />

## Task 7: Review the build log

<img width="942" height="1032" alt="image" src="https://github.com/user-attachments/assets/ac963856-9979-4140-8f95-49be4b6f6761" />

# Part 4 – Where the Defaults Come From

## Task 8: Inspect the Xen-Tools configuration file

for trio1: 

<img width="749" height="123" alt="image" src="https://github.com/user-attachments/assets/2c4e65e4-b030-4708-b49e-0f8ffa6f2e3c" />

for bytetrio:

<img width="772" height="99" alt="image" src="https://github.com/user-attachments/assets/c6d1718d-dfca-4876-abbd-c786f844018e" />

## Task 9: See which distributions are available

for trio1: 

<img width="825" height="155" alt="image" src="https://github.com/user-attachments/assets/1bf2dd1d-1b90-403e-8352-5e8a109e27e7" />

for bytetrio: 

<img width="827" height="152" alt="image" src="https://github.com/user-attachments/assets/4cd9b8b3-548c-4c4a-b203-1556fca1915a" />

# Part 5 – Build a Second Image with a Different Distribution

## Task 10: Build a Debian-based guest

<img width="818" height="378" alt="image" src="https://github.com/user-attachments/assets/aa3d6bf6-990c-483b-89b9-e2d4964b43ef" />

<img width="760" height="214" alt="image" src="https://github.com/user-attachments/assets/056e06f8-0a73-43fe-a536-bb784d21387d" />

sudo xl create -c /etc/xen/lab42img-deb.cfg

Logged into guest:

<img width="938" height="1024" alt="image" src="https://github.com/user-attachments/assets/4bcfa5f7-be14-4b57-853c-2e6f2336e414" />

# Part 6 – Manage the Guest Lifecycle

## Task 11: List every Xen-Tools-managed image

sudo xen-list-images

<img width="245" height="1010" alt="image" src="https://github.com/user-attachments/assets/65a8eb4d-63bf-4a24-80b7-f024a58a0f6f" />

## Task 12: Update an offline guest

sudo xen-update-image --lvm=ubuntu-vg lab42img

<img width="940" height="510" alt="image" src="https://github.com/user-attachments/assets/68310bb6-3199-4629-a434-4d6c94269241" />

<img width="933" height="1030" alt="image" src="https://github.com/user-attachments/assets/9e8b1f5b-c9d8-4656-b8c4-aee54dece981" />

sudo xl create -c /etc/xen/lab42img.cfg

apt list --upgradable

<img width="935" height="1028" alt="image" src="https://github.com/user-attachments/assets/bc8399c1-5de2-4c41-baf5-bc2c50a7ced5" />

## Task 13: Delete a guest image

<img width="939" height="900" alt="image" src="https://github.com/user-attachments/assets/6f606e7f-3afd-477b-85d1-2ff5acec1f1f" />
