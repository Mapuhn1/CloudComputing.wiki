## Overview

Manages OpenStack resources (network, router, floating IP, three servers) via the OpenStack Python SDK. Five operations: create, run, stop, destroy, status.

## Connection Setup

Reads credentials from environment variables instead of hardcoding them:

```python
def get_connection():
    return openstack.connect()
```

Set up each terminal session with:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
. .\envvars.ps1
```

## create()

Network, subnet, router, three servers, floating IP, bound to the web server only. Checks each resource exists before creating it, so rerunning is safe.

```python
network = conn.network.find_network(net_name)
if not network:
    network = conn.network.create_network(name=net_name)
    conn.network.create_subnet(
        name=f'{USERNAME}-subnet',
        network_id=network.id,
        ip_version=4,
        cidr='192.168.50.0/24',
    )
```

**Note:** floating IP attachment originally used `conn.compute.add_floating_ip_to_server()`, which needs a deprecated Nova API extension not supported on Catalyst Cloud. Switched to binding the floating IP directly to the server's Neutron port:

```python
floating_ip = conn.network.create_ip(floating_network_id=public_net.id)
web_port = next(conn.network.ports(device_id=web_server.id))
conn.network.update_ip(floating_ip, port_id=web_port.id)
```

## run() and stop()

For each server: error if missing, skip if already in the target state, otherwise start/stop it.

```python
server = conn.compute.get_server(server.id)
if server.status == 'ACTIVE':
    print(f'{name} is already running, skipping')
else:
    conn.compute.start_server(server)
```

## status()

Prints each server's state and IPs (including the floating IP on web). Reports missing servers instead of erroring.

```python
for name in server_names:
    server = conn.compute.find_server(name)
    if not server:
        print(f'{name}: does not exist')
        continue
    print(f'{name}: {server.status}, IPs: {addresses}')
```

## destroy()

Reverses create(): unbind and delete floating IP, delete servers, delete router (after removing its interface), delete network. Skips anything already gone.

```python
if server:
    conn.compute.delete_server(server)
else:
    print(f'Server {name} does not exist, skipping')
```

## Testing Process

Each operation was tested from a live PowerShell session against the Catalyst Cloud OpenStack environment:

1. `create` run once, verified independently with `openstack network show`, `openstack router show`, `openstack server list`, `openstack floating ip list`

   *[screenshot]*

2. `create` run a second time immediately, confirmed every resource reported "already exists, skipping" with nothing recreated

   <img width="416" height="107" alt="image" src="https://github.com/user-attachments/assets/5b38ba1d-1976-4609-9df8-94f79d9feba9" />

3. `stop` run, confirmed all three servers showed SHUTOFF via `openstack server list`, run again to confirm idempotency

   <img width="424" height="70" alt="image" src="https://github.com/user-attachments/assets/a1bffcf8-36a8-4086-a1eb-600c229a7ec9" />

   <img width="596" height="259" alt="image" src="https://github.com/user-attachments/assets/e44405f3-f773-4a8c-b07e-35b967ed0df8" />

4. `run` run, confirmed ACTIVE status, run again to confirm idempotency

   <img width="413" height="65" alt="image" src="https://github.com/user-attachments/assets/ca6ba984-b1cb-437b-ac4d-afba077731d5" />

   <img width="422" height="168" alt="image" src="https://github.com/user-attachments/assets/d8788224-fccb-468b-9ae0-a4eca8b6ab24" />

   <img width="416" height="68" alt="image" src="https://github.com/user-attachments/assets/7d29e3c5-3e09-401a-964d-0fceb61e6aae" />

5. `status` run, confirmed correct state and IP reporting for all three servers

   *[screenshot]*

6. `destroy` run, confirmed all resources removed via `openstack network list` / `router list` / `server list`, run again to confirm idempotency (no errors on missing resources)

   *[screenshot]*

**Issues hit along the way:**
- Network quota exceeded, cleared leftover resources from earlier partial runs
- A router from a failed early run had no gateway/interface, since create() skips routers that already exist by name. Fixed by deleting it and letting create() rebuild it properly.
- Floating IP association failed until the router was fixed

## Monitoring

*To be completed*