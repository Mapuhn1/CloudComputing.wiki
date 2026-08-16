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

# Reflection Answers

### 1. For each operation, state whether it ran in **dom0** or in the **guest**, and why.

#### `lvcreate`
**Location:** dom0  
**Reason:** The logical volume is created on the host's storage subsystem. Dom0 manages LVM, volume groups, and physical disks, so storage must be created there first. 【1-645638】

#### Editing the Xen diskspec
**Location:** dom0  
**Reason:** The Xen configuration file belongs to the host. Dom0 controls which storage devices are presented to guest virtual machines. 【1-645638】

#### `fdisk`
**Location:** Guest  
**Reason:** After the volume is attached, the guest sees it as `/dev/xvdb`. The guest is responsible for partitioning the virtual disk it has been given. 【1-645638】

#### `mkfs.ext4`
**Location:** Guest  
**Reason:** Formatting creates a filesystem on the partition visible inside the guest. The guest decides how its storage is organized and used. 【1-645638】

#### `mount`
**Location:** Guest  
**Reason:** Mounting attaches the filesystem to the guest’s directory tree, making files accessible to applications running inside the guest. 【1-645638】

#### Editing `/etc/fstab`
**Location:** Guest  
**Reason:** `/etc/fstab` is an operating system configuration file that controls automatic mounting within the guest during boot. 【1-645638】

#### Summary
Dom0 manages **storage resources and device allocation**, while the guest manages **how the storage is partitioned, formatted, and accessed**. 【1-645638】

---

### 2. Draw the full stack for a single write to `/mnt/storage/test.txt`

```text
Application (e.g., echo, nano)
        ↓
Guest Operating System
        ↓
Mounted ext4 filesystem
        ↓
Partition (/dev/xvdb1)
        ↓
Virtual Disk (/dev/xvdb)
        ↓
Xen Disk Specification
('/dev/my-vg/storagevol,raw,xvdb,rw')
        ↓
LVM Logical Volume
(/dev/my-vg/storagevol)
        ↓
Volume Group (VG)
        ↓
Physical Disk Storage
```

#### How many layers of naming did the write pass through?

The write passes through approximately **eight naming layers**:

1. `/mnt/storage/test.txt`
2. ext4 filesystem
3. `/dev/xvdb1`
4. `/dev/xvdb`
5. Xen diskspec entry
6. `/dev/my-vg/storagevol`
7. Volume Group (VG)
8. Physical storage device

This demonstrates how virtualization abstracts physical storage through several software layers before reaching the hardware. 【1-645638】

---

### 3. Give one operational advantage and one new risk introduced by storage independence.

#### Operational Advantage
A storage volume can survive independently of any guest VM. If a guest fails or is replaced, the volume can simply be attached to another guest without losing data. This improves backup, recovery, and system maintenance processes. 【1-645638】

#### New Risk
Independent volumes can become orphaned or forgotten. Administrators may lose track of which volumes contain important data or which guests use them, increasing the risk of wasted resources, accidental deletion, or security issues. 【1-645638】



### When a cloud attaches a 100 GB volume to your instance, which parts are automated and which parts remain your responsibility?

The cloud provider automates:

- Creating the storage volume
- Allocating physical storage
- Attaching the volume to the virtual machine
- Updating the virtualization layer so the instance sees a new disk device

The user is still responsible for:

- Partitioning the disk (`fdisk`)
- Creating a filesystem (`mkfs.ext4`)
- Mounting the filesystem (`mount`)
- Configuring persistent mounts (`/etc/fstab`)【1-645638】

---

### Where did you see the separation of storage and compute today, and why is it useful?

The separation occurred when the **storage volume (`storagevol`)** existed independently from the **guest VM**. The volume could be detached from one guest and attached to another while retaining all stored data. 【1-645638】

This separation makes infrastructure easier to operate because:

- Failed VMs can be replaced without losing data.
- Storage can move between workloads.
- Maintenance becomes simpler.
- Data remains persistent even when compute resources are temporary.【1-645638】

---

### What does the “never mount ext4 twice” rule tell you about the difference between sharing a disk and sharing a filesystem?

**Sharing a disk** means multiple systems access the same block device directly. Filesystems such as ext4 assume exclusive ownership of the disk and maintain cached metadata in memory. If multiple guests write simultaneously, filesystem corruption can occur. 【1-645638】

**Sharing a filesystem** means access is coordinated by a service such as NFS. Clients work with files rather than raw disk blocks, and the server manages consistency and access control. 【1-645638】

Therefore:

- **Shared disk = unsafe** for standard ext4 read-write access by multiple hosts.
- **Shared filesystem (NFS) = safe** because file access is coordinated.
- NFS shares a **filesystem**, not a raw disk device. 【1-645638】
