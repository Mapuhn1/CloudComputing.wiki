# Part 1 - Create the backing storage in dom0

## Task 1: Create a logical volume for guest storage

Note the volume group name and free space

<img width="340" height="88" alt="image" src="https://github.com/user-attachments/assets/7f356b65-ff28-4fd5-90c1-f407f1257434" />

Confirm the existance of the guest storage

<img width="686" height="140" alt="image" src="https://github.com/user-attachments/assets/4ccbc2e5-9b6c-4943-945c-f89bdd737ed5" />

For Bytetrio:

<img width="679" height="194" alt="image" src="https://github.com/user-attachments/assets/65272e24-55fe-4098-b645-a5d359b7c6f8" />


# Part 2 – Attach the volume to the guest

## Task 2: Add a second disk to the diskspec

Changed config

Trio1
<img width="354" height="223" alt="image" src="https://github.com/user-attachments/assets/69488e9c-4d10-4fd3-b37e-111035049534" />

Bytetrio

<img width="349" height="223" alt="image" src="https://github.com/user-attachments/assets/c6c936b1-7e4f-41b5-be39-3930f1c7896f" />

Creating clone 1

<img width="579" height="120" alt="image" src="https://github.com/user-attachments/assets/513fdbde-dbe4-4cc5-a943-21b1276cfeb9" />

## Task 3: Restart the guest so it sees the new disk

When turning on Computer run `sudo xl reboot <guest-domain>`

Trio1 Shut down and turn on

<img width="559" height="146" alt="image" src="https://github.com/user-attachments/assets/920d28f9-9f0f-496e-869f-6f02287b1ea8" />

Checkpoint: Checked the disks in the guest console

<img width="398" height="178" alt="image" src="https://github.com/user-attachments/assets/649d8972-9977-4ef0-b9bd-fb85d5083629" />

# Part 3 - Partition the new volume

## Task 4: Create a partition with fdisk

Launch fdisck

Trio1

<img width="469" height="172" alt="image" src="https://github.com/user-attachments/assets/4d5ef46a-6ffc-4428-8e49-96f04896cbd0" />

Bytetrio
<img width="473" height="163" alt="image" src="https://github.com/user-attachments/assets/e7cd77c7-892c-4514-824f-aa99b5fce838" />

What is p

<img width="209" height="16" alt="image" src="https://github.com/user-attachments/assets/c5a35485-e801-4dbc-87cf-aa00beae0eef" />

Printed the current table

<img width="398" height="107" alt="image" src="https://github.com/user-attachments/assets/3cff240b-da0a-4f93-847a-071cc019a901" />

Create a new partition

Trio1

<img width="582" height="180" alt="image" src="https://github.com/user-attachments/assets/c7eb0468-c5c3-4ddd-8978-4a6fe0e016a7" />

Bytetrio

<img width="591" height="181" alt="image" src="https://github.com/user-attachments/assets/00d5a262-ee1c-4543-aac7-e8c149b612ae" />

Print to show its been made

<img width="395" height="178" alt="image" src="https://github.com/user-attachments/assets/dbc18f1d-5ce3-455c-8ba9-ea53a8ada60c" />

write the table to disk
<img width="308" height="108" alt="image" src="https://github.com/user-attachments/assets/642847a9-be3c-44c5-aaa3-00d5b530e2a5" />


# Part 4 – Create a filesystem

## Task 5: Format the partition as ext4

Trio1

<img width="453" height="208" alt="image" src="https://github.com/user-attachments/assets/30675982-1f9f-4a09-8609-b9045c38cb15" />

Bytetrio

<img width="466" height="211" alt="image" src="https://github.com/user-attachments/assets/f5833019-ecfa-4dbb-a94c-19fe75402cb8" />


# Part 5 – Mount and use the volume

## Task 6: Mount the filesystem

Trio1

<img width="362" height="88" alt="image" src="https://github.com/user-attachments/assets/bcfcf045-e85a-4531-888b-a0f9e5bab296" />


Bytetrio

<img width="373" height="90" alt="image" src="https://github.com/user-attachments/assets/cacfc6d4-ada9-43cf-9817-3083dd580e05" />

Create a file to prove it works

Trio1

<img width="379" height="99" alt="image" src="https://github.com/user-attachments/assets/51d9f888-11fe-4903-9693-cdff02929801" />

Bytetrio

<img width="373" height="108" alt="image" src="https://github.com/user-attachments/assets/cb6bd8ff-5fee-4435-a500-006d30c551c2" />

## Task 7: Make the mount persistent (optional but recommended)

Mount the volumn automatically

Trio1

<img width="559" height="362" alt="image" src="https://github.com/user-attachments/assets/a8b79646-3a2d-437d-a88b-0f0c4061d60f" />


Bytetrio

<img width="553" height="360" alt="image" src="https://github.com/user-attachments/assets/40de72ff-d35c-426a-bf9f-5737aa041e76" />

Test (always test before trusting)

<img width="362" height="106" alt="image" src="https://github.com/user-attachments/assets/4cce197b-8d79-45fe-b337-25ca8d7aca55" />


# Part 6 - Moving the volume to another guest

## Task 8: Hand the volume off, cleanly

In first guest

<img width="556" height="112" alt="image" src="https://github.com/user-attachments/assets/53d052b5-e916-4e8e-bfad-2c260ddc2cff" />

shutdown clone1

<img width="315" height="159" alt="image" src="https://github.com/user-attachments/assets/a46925ab-cb56-40f8-b7a8-5191a1a05999" />

