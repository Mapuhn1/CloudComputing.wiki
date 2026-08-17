Part B

made directory for qemu guests:

`sudo mkdir -p /var/lib/xen/images`

Created a qemu image of 10G

<img width="903" height="49" alt="image" src="https://github.com/user-attachments/assets/8d66cbab-a523-40e4-9f0a-7939393fcc7a" />

checked the image so Listed the image info 

<img width="480" height="189" alt="image" src="https://github.com/user-attachments/assets/d6181de2-3751-42ef-814d-96faa66cf112" />

with the other ls -lh comand 

<img width="532" height="242" alt="image" src="https://github.com/user-attachments/assets/6dac5aa3-82f2-451d-80be-e58b793aaf97" />


qcow2- this stands for QEMU COPY on WRITE version 2
and since i created it with 10G, doesn't mean that Dom0 consumes 10GB of physical storage
And i chose 10G since i was considering the installs ill need to later on don the lab


Task2: Create the image and install an operating system

Install the OS into the QEMU image

1.getting a pre made ubuntu image downloaded 

<img width="923" height="256" alt="image" src="https://github.com/user-attachments/assets/0440a604-d63b-42b2-b31e-3b3a2e35a927" />

then renamed it to my image quest toveride with teh real ubuntu image

<img width="908" height="61" alt="image" src="https://github.com/user-attachments/assets/22b51eb4-d48d-4080-8ef0-43a9e6a6524f" />


and amde sure to resize it back to 10G

<img width="664" height="29" alt="image" src="https://github.com/user-attachments/assets/0c21b2ee-2735-461d-ab3f-a5825d13fb25" />

made sure it was changed 

<img width="481" height="190" alt="image" src="https://github.com/user-attachments/assets/4adfe63f-61f2-498e-96d1-40d7a35c1fc5" />


created script fo ruser data 

<img width="369" height="269" alt="image" src="https://github.com/user-attachments/assets/fdd7d427-2353-4d53-acbf-5052e6d05f44" />

```bash

#cloud-config
growpart:
  mode: auto
  devices: ['/']
resize_rootfs: true
hostname: guest1
users:
  - name: hazel
    sudo: ALL=(ALL) NOPASSWD:ALL
    shell: /bin/bash
    lock_passwd: false
    plain_text_passwd: 'changeme123'
chpasswd:
  expire: false
ssh_pwauth: true

```

Installed cloud image utils 

<img width="833" height="388" alt="image" src="https://github.com/user-attachments/assets/6418fb33-121a-4772-924d-c4f111968c93" />

Built the seed ISO

<img width="493" height="47" alt="image" src="https://github.com/user-attachments/assets/e2610f50-0d77-44d6-aecb-c64ece68c347" />

Wrote the guest config file 

<img width="800" height="189" alt="image" src="https://github.com/user-attachments/assets/e808408d-a13b-460b-92ea-a9ac547629cd" />

```bash

name = 'guest1'
builder = 'hvm'
memory = 1024
vcpus = 1
disk = [ 'file:/var/lib/xen/images/guest1.qcow2,xvda,w', 'file:/var/lib/xen/images/seed.img,xvdb:cdrom,r' ]
vif = [ 'bridge=xenbr0' ]
boot = 'c'
serial = 'pty'
on_reboot = 'restart'`

```
Launching it, and cosnoled into it 

-


<img width="591" height="111" alt="image" src="https://github.com/user-attachments/assets/f0ea1721-f645-4f94-a9ad-36f8e60670f2" />

Trouble shooting

when running the create command, no outpuit was returned due to wrong disk formt which was previously this:

<img width="800" height="189" alt="image" src="https://github.com/user-attachments/assets/792e499e-e661-4f40-9b7c-e9a55e8dd8c4" />

Then cahnged it to this 

<img width="468" height="69" alt="image" src="https://github.com/user-attachments/assets/d93a1ad0-f735-4443-9bcb-1bc98815dccc" />

<img width="519" height="480" alt="image" src="https://github.com/user-attachments/assets/caa9d433-a979-4efa-b505-330fb5557605" />


Login + df -h / command executed on guest 

<img width="352" height="66" alt="image" src="https://github.com/user-attachments/assets/7ce1362c-d136-4990-8148-eb1c860e5215" />

checked it was still running 

<img width="575" height="123" alt="image" src="https://github.com/user-attachments/assets/117de814-3e16-494e-9e41-f2e793bf8ea7" />


shut down my guest1

<img width="347" height="44" alt="image" src="https://github.com/user-attachments/assets/34f6ac18-1170-4c84-a2f1-e5b0d40ab44f" />

Part C – Automation: a guest-provisioning script

amde the script in the home directory 

<img width="295" height="69" alt="image" src="https://github.com/user-attachments/assets/6c1b6a8b-d157-4f72-8cf6-aab52fe0f9e0" />

 copied it and made it executable 
<img width="672" height="63" alt="image" src="https://github.com/user-attachments/assets/40e59c6a-2cc0-4f0d-a2ac-7709ebb5edaf" />


from all the steps i did in part b

<img width="961" height="1000" alt="image" src="https://github.com/user-attachments/assets/b0c06ae0-362d-498c-b1a1-0872857b387f" />
 
```bash
#!/usr/bin/env bash
#
# provision.sh — automated Xen guest provisioning
# Usage: ./provision.sh <guest-name>
#
set -euo pipefail



# --- input handling ---
if [ $# -ne 1 ]; then
    echo "Usage: $0 <guest-name>"
    exit 1
fi



NAME="$1"
BASE_IMAGE="/var/lib/xen/images/jammy-base.qcow2"
DISK="/var/lib/xen/images/${NAME}.qcow2"
SEED="/var/lib/xen/images/${NAME}-seed.img"
CFG="/etc/xen/${NAME}.cfg"



# --- refuse to clobber an existing guest ---
if sudo xl list | awk '{print $1}' | grep -qx "$NAME"; then
    echo "Error: '$NAME' is already running." >&2
    exit 1
fi
if [ -f "$CFG" ] || [ -f "$DISK" ]; then
    echo "Error: config or disk for '$NAME' already exists." >&2
    exit 1
fi



# --- create storage from the base image ---
echo "Creating disk for $NAME..."
sudo cp "$BASE_IMAGE" "$DISK"
sudo qemu-img resize "$DISK" 10G



# --- unique MAC in Xen's locally-administered range ---
MAC="00:16:3e:$(printf '%02x:%02x:%02x' $((RANDOM%256)) $((RANDOM%256)) $((RANDOM%256)))"



# --- build cloud-init seed from a template ---
echo "Building cloud-init seed for $NAME..."
cat > /tmp/user-data << EOF
#cloud-config
growpart:
  mode: auto
  devices: ['/']
resize_rootfs: true
hostname: ${NAME}
users:
  - name: hazel
    sudo: ALL=(ALL) NOPASSWD:ALL
    shell: /bin/bash
    lock_passwd: false
    plain_text_passwd: 'changeme123'
chpasswd:
  expire: false
EOF
cat > /tmp/meta-data << EOF
instance-id: ${NAME}
local-hostname: ${NAME}
EOF
cloud-localds "$SEED" /tmp/user-data /tmp/meta-data
rm -f /tmp/user-data /tmp/meta-data



# --- template the guest config ---
echo "Writing config to $CFG..."
sudo tee "$CFG" > /dev/null << EOF
name = '${NAME}'
builder = 'hvm'
memory = 1024
vcpus = 1
disk = [ 'file:${DISK},xvda,w,format=qcow2', 'file:${SEED},xvdb:cdrom,r' ]
vif = [ 'mac=${MAC},bridge=xenbr0' ]
boot = 'c'
serial = 'pty'
console = 'hvc0'


on_reboot = 'restart'
EOF



# --- start the guest and report success/failure ---
if sudo xl create "$CFG" && sudo xl list | awk '{print $1}' | grep -qx "$NAME"; then
    echo "SUCCESS: '$NAME' is running. Connect with: sudo xl console $NAME"
else
    echo "FAILURE: '$NAME' did not start. Cleaning up..." >&2
    sudo rm -f "$DISK" "$SEED" "$CFG"
    exit 1
fi
```

executed teh script 

<img width="501" height="136" alt="image" src="https://github.com/user-attachments/assets/94c395cb-003e-40a5-8a17-e26ff1ab4542" />

