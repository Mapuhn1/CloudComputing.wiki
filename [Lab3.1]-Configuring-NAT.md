# Part 1 - Remove bridged networking from dom0

## Task 1: Switch dom0’s Netplan from a bridge back to a plain interface

Edited trio1 netplan config

<img width="369" height="223" alt="image" src="https://github.com/user-attachments/assets/14d42e89-9dbb-4850-ab91-09e8743a9a18" />

Edited bytetrio netpna config

<img width="374" height="309" alt="image" src="https://github.com/user-attachments/assets/a90c338a-7fb2-4dd7-8539-28e2692c4c22" />

Ran `sudo netplan apply` and `sudo reboot` on both machines

# Part 2 - Turn dom0 into a router

## Task 2: Enable IP forwarding persistently

Uncomment the next line to enable packet forwarding for IPv4

<img width="449" height="73" alt="image" src="https://github.com/user-attachments/assets/e4b6ce33-5e3a-485b-9253-b97ee809a4de" />

Applied ip forwarding on both machines

<img width="323" height="33" alt="image" src="https://github.com/user-attachments/assets/3ec046e7-3d09-41dc-9e5a-46abab4772f0" />

# Part 3 - Set up NAT with iptables

## Task 3: Add the masquerade rule

trio1 applied rule and confirmed it was present

<img width="599" height="76" alt="image" src="https://github.com/user-attachments/assets/5ca02f41-4609-49dd-9996-6f1fa9935a00" />

bytetrio applied rule and confirmed it was present

<img width="585" height="88" alt="image" src="https://github.com/user-attachments/assets/ab823e02-ff29-4afa-a5d4-91f22afbffff" />

## Task 4: Make the rule survive a reboot

<img alt="image" src="https://github.com/user-attachments/assets/ee01991e-48b8-4da4-93e9-22c68b713708" />

What we have added above is a firewall boundary. A masquerading router that only permits established,
outbound-initiated connections

# Part 4 - Point the guest at NAT

Our custom NAT script

<img width="956" height="512" alt="image" src="https://github.com/user-attachments/assets/9e219a49-ee7d-4452-9932-9457ce372eb9" />

Made the script executable

<img width="399" height="47" alt="image" src="https://github.com/user-attachments/assets/925bc342-c93a-4e52-b01e-d4c526d149f7" />

## Task 5: Update the guest’s vif line

Shut the guest down, edit its configuration, and change the vif specification on **Trio1**
 
<img width="577" height="256" alt="image" src="https://github.com/user-attachments/assets/c6118d54-2382-4965-b258-f81c75882884" />


Started the guest :  `sudo xl create -c /etc/xen/clone1.cfg`

<img width="598" height="401" alt="image" src="https://github.com/user-attachments/assets/8f0e5731-e3ee-4aad-97b5-b21839941393" />`

# Part 5 - Configure static networking inside the guest

## Task 6: Set a static address in the guest

<img width="296" height="245" alt="image" src="https://github.com/user-attachments/assets/400bea85-b71a-4a97-adaf-d6a3d591dcd2" />

# Part 6 - Verify and test

## Task 7: Prove the path works, layer by layer

on trio1

<img width="478" height="414" alt="image" src="https://github.com/user-attachments/assets/61e76d57-3185-4d40-9281-4303e1240812" />

After including OP DNS (10.50.1.80)

<img width="640" height="182" alt="image" src="https://github.com/user-attachments/assets/688fcf22-61bf-471c-af37-35f5aa618d25" />


on bytetrio

<img width="454" height="421" alt="image" src="https://github.com/user-attachments/assets/383c51f8-bd1e-48cd-96b0-284d5d7f117f" />


# Part 7 – Restore bridged networking

## Task 8: Revert the changes

On trio1

<img width="571" height="175" alt="image" src="https://github.com/user-attachments/assets/55a1c5f2-edfd-4089-9036-699745b83d7a" />

On bytetrio

<img width="570" height="175" alt="image" src="https://github.com/user-attachments/assets/da7369a7-39e5-4f51-978e-174e54cd79a9" />

