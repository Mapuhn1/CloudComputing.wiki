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
