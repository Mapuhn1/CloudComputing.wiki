## Installed the Hypervisor

Installed Xen and its supporting tools:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y xen-hypervisor-4.11-amd64 xen-tools xen-utils-4.11 bridge-utils
```

This installs the Xen hypervisor binary, the Dom0 kernel modules/toolstack (`xl`, `xenstored`), and the `xen-tools` provisioning scripts. The package's GRUB integration sets "Ubuntu, with Xen hypervisor" as the default boot entry, so the next reboot loads Xen before Linux.

## Verified the Inversion

Rebooted and confirmed Dom0 was now running as guest #0 under Xen using:

```bash
sudo xl list
sudo xl info | head -n 25
```

![xl list and xl info output](https://github.com/user-attachments/assets/b3ca208c-5a0c-45d6-9ea0-552ec1fd7f8a)

Checked the Xen version with:

```bash
sudo xl dmesg | grep -i "Xen version"
```

![Xen version check](https://github.com/user-attachments/assets/1f3ee1ac-0f63-4a6f-a58b-ac675f392e46)

## Creating xenbr0

Identified the NIC name (`enp0s31f6`) using:

```bash
ip a
```

Replaced the Netplan config with the following:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s31f6:
      dhcp4: no        # NIC must NOT hold an IP — see annotation below
  bridges:
    xenbr0:
      interfaces: [enp0s31f6]
      dhcp4: true      # Bridge IS the network endpoint — see annotation below
```

**Summary:** DHCP is disabled on the NIC because it's now just a bridge port (Layer 2 only), and enabled on `xenbr0` because the bridge is the new Layer 3 endpoint that must hold the host's IP.

Applied the config with:

```bash
sudo netplan apply
```

![netplan apply output](<img alt="image" src="https://github.com/user-attachments/assets/7191c3e5-8751-417e-8ea0-2a5c4d5a77da" />)

