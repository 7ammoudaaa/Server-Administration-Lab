# Linux Server Administration Lab - AlmaLinux 9

Personal lab built while studying Systems and Networks at OFPPT (ISTA Nador).

## Status
In progress

## Environment
- VMware Workstation
- AlmaLinux 9
- Windows 10

## Labs
| Lab | Topic | Status |
|-----|-------|--------|
| 01 | Basic configuration (hostname, network, SELinux, firewalld) | In progress |

## 1. Network topology
This is the lab we are going to build: two Linux servers, one Linux client and one Windows client.

![Network topology](Screenshots/01-topology.png)

## 2. Network cards
The first step is to add two network adapters to the Linux virtual machine:
- NAT: gives the machine internet access for updates.
- VMnet1: connects the machine to the lab's virtual switch.

![Network cards](Screenshots/02-network-cards.png)

## 3. System update
Updated the AlmaLinux virtual machine before cloning it, so that all clones start up to date.

```bash
sudo dnf update -y
```

![System update](Screenshots/03-system-update.png)

## 4. Prepare the machine for cloning
Before cloning, the machine ID and SSH host keys are removed so that each clone generates its own. The machine is then powered off.

```bash
sudo truncate -s 0 /etc/machine-id   # reset the machine ID
sudo rm -f /etc/ssh/ssh_host_*       # remove SSH host keys
sudo poweroff                        # shut down before cloning
```

![Prepare for cloning](Screenshots/04-prepare-clone.png)

## 5. Cloning
Creating a full clone of SRV1 to build the second server, SRV2.

![Clone wizard](Screenshots/05-clone-wizard.png)

SRV2 and CLI1 were created as full clones of SRV1.

![Clones](Screenshots/05-clones.png)

## 6. Windows client
A Windows 10 virtual machine, CLI2-WIN10 (PC2 in the topology), is added as the Windows client and connected to VMnet1.

![Windows client](Screenshots/06-windows-client.png)

## 7. Hostname
Each Linux clone is given its own hostname.

```bash
sudo hostnamectl set-hostname SRV2   # on SRV2
sudo hostnamectl set-hostname CLI1   # on CLI1
hostnamectl                          # verify
```

![Hostname](Screenshots/07-hostname.png)

## 8. Network interfaces
Listing the network interfaces to identify the adapter connected to VMnet1.

```bash
nmcli d
```

![Network interfaces](Screenshots/08-network-interfaces.png)

## 9. Static IP address
A static IP address (192.168.1.10/24, gateway 192.168.1.1) is configured on the VMnet1 adapter (ens224) with nmtui.

```bash
sudo nmtui
```

![Static IP](Screenshots/09-static-ip.png)

## 10. IP verification
The static IP address is activated and checked on each Linux machine.

| Machine | IP address |
|---------|------------|
| SRV1 | 192.168.1.10/24 |
| SRV2 | 192.168.1.11/24 |
| CLI1 | 192.168.1.20/24 |

```bash
sudo nmcli connection up ens224
ip a show ens224
```

### SRV1
![SRV1 IP check](Screenshots/10-ip-check-srv1.png)

### SRV2
![SRV2 IP check](Screenshots/10-ip-check-srv2.png)

### CLI1
![CLI1 IP check](Screenshots/10-ip-check-cli1.png)

## 11. Connectivity test
From SRV1, ping SRV2 and CLI1 to check that the machines communicate over VMnet1.

```bash
ping -c 3 192.168.1.11   # SRV2
ping -c 3 192.168.1.20   # CLI1
```

![Ping test](Screenshots/11-ping-test.png)

## 12. Windows static IP
A static IP address is configured on the Windows 10 client.

1. Press `Windows + R`, type the command below and press Enter to open Network Connections:

```text
ncpa.cpl
```

2. Right-click **Ethernet** > **Properties** > **Internet Protocol Version 4 (TCP/IPv4)**.
3. Set the address:

| Setting | Value |
|---------|-------|
| IP address | 192.168.1.21 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.1.1 |

![Windows IP](Screenshots/12-windows-ip.png)

## 14. Ping from Windows to Linux
The ping from the Windows client to SRV1 succeeds.

```text
ping 192.168.1.10
```

![Windows ping](Screenshots/14-windows-ping.png)

## 15. Firewall status on SRV1
firewalld is active and running, so the ping is allowed without stopping the firewall.

```bash
sudo systemctl status firewalld
```

![Firewalld status](Screenshots/15-firewalld-status.png)

## SELinux - Theory
**SELinux** (Security-Enhanced Linux) is a security layer that controls what each program is allowed to access, even if the normal file permissions allow it.

| Mode | Behaviour |
|------|-----------|
| Enforcing | Blocks forbidden actions and logs them |
| Permissive | Does not block, only logs |
| Disabled | SELinux is off |

- **Temporary change:** `setenforce 0` (Permissive), lost after a reboot.
- **Permanent change:** edit `/etc/selinux/config`, then reboot.
## 16. SELinux status
SELinux is a security system that controls what each program is allowed to do. First, its current mode is checked.

```bash
getenforce
```

![SELinux status](Screenshots/16-selinux-status.png)

## 17. Disable SELinux temporarily
Permissive mode until the next reboot.

```bash
sudo setenforce 0
getenforce
```

![SELinux temporary](Screenshots/17-selinux-temporary.png)

## 18. Disable SELinux permanently
Set SELINUX=disabled, then reboot.

```bash
sudo gedit /etc/selinux/config
sudo reboot
```

![SELinux config](Screenshots/18-selinux-config.png)

## 19. SELinux verification
SELinux is now disabled.

```bash
getenforce
```

![SELinux disabled](Screenshots/19-selinux-disabled.png)

## Firewalld - Theory
firewalld is the firewall of the server. It controls which incoming traffic is allowed, using zones (sets of rules) and services (what is allowed).

## 20. Firewall state
Check that firewalld is running and which zone is the default.

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-default-zone
```

![Firewall state](Screenshots/20-firewall-state.png)

## 21. Add a service
Without --permanent a rule is temporary. With it, the rule is saved and applied after a reload. The course uses rtmp; it is not available on this server, so http is used.

```bash
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

![Add service](Screenshots/21-firewall-add-service.png)

## 22. Remove a service
The service is removed from the permanent rules, then the firewall is reloaded.

```bash
sudo firewall-cmd --remove-service=http --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

![Remove service](Screenshots/22-firewall-remove-service.png)

## 23. FirewallD - Basic commands

| Command                                       | What it does                                     |
| --------------------------------------------- | ------------------------------------------------ |
| `dnf install firewalld -y`                    | Installs firewalld                               |
| `firewall-cmd --get-zones`                    | Lists the available zones                        |
| `firewall-cmd --get-default-zone`             | Shows the default zone                           |
| `firewall-cmd --get-active-zones`             | Shows the zones in use                           |
| `firewall-cmd --state`                        | Shows if firewalld is running                    |
| `firewall-cmd --reload`                       | Reloads the rules without restarting the service |
| `firewall-cmd --add-service=rtmp`             | Allows a service temporarily                     |
| `firewall-cmd --add-service=rtmp --permanent` | Saves the rule (active after reload)             |
| `firewall-cmd --remove-service=rtmp`          | Removes a service temporarily                    |
| `systemctl start firewalld`                   | Starts firewalld now                             |
| `systemctl stop firewalld`                    | Stops firewalld now                              |
| `systemctl status firewalld`                  | Shows the service status                         |
| `systemctl enable firewalld`                  | Starts firewalld automatically at boot           |
| `systemctl disable firewalld`                 | Does not start firewalld at boot                 |
