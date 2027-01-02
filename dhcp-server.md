# Lab 02 - DHCP Server

[Back to home](README.md)

## DHCP - Theory
DHCP gives IP settings to clients automatically, in four steps: Discover, Offer, Request, Acknowledge (DORA).

## 1. Install the DHCP server

```bash
sudo dnf install -y dhcp-server
rpm -q dhcp-server
```

![DHCP install](Screenshots/23-dhcp-install.png)

## 2. Configure the DHCP server
The configuration file /etc/dhcp/dhcpd.conf defines the subnet, the range of addresses and the options sent to clients. The range starts at .12 to avoid the static addresses of SRV1 and SRV2.

```bash
sudo gedit /etc/dhcp/dhcpd.conf
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
```

![DHCP configuration](Screenshots/24-dhcp-config.png)

## 3. Disable VMware DHCP
VMware runs its own DHCP service on VMnet1. It is disabled so that only SRV1 gives addresses.

![VMware DHCP off](Screenshots/25-vmware-dhcp-off.png)

## 4. Start the DHCP service
The service is enabled at boot, started, then checked.

```bash
sudo systemctl enable --now dhcpd
sudo systemctl status dhcpd
```

![DHCP status](Screenshots/26-dhcp-status.png)

## 5. Linux client (PC1)
The VMnet1 adapter of CLI1 is set to automatic, so it receives its address from SRV1.

```bash
sudo nmtui
sudo nmcli connection up ens224
ip a show ens224
```

![Linux DHCP client](Screenshots/27-client-linux-dhcp.png)

## 6. Windows client (PC2)
Ethernet0 (VMnet1) is set to obtain its address automatically, then the address is renewed and checked.

```text
ncpa.cpl
ipconfig /renew Ethernet0
ipconfig /all
```

![Windows DHCP client](Screenshots/28-client-windows-dhcp.png)

## 7. Check the leases on the server
The leases file lists the addresses given by the server, with each client's MAC address and name.

```bash
cat /var/lib/dhcpd/dhcpd.leases
```

![DHCP leases](Screenshots/29-dhcp-leases.png)

## 8. Address reservation
A reservation always gives the same IP to a machine, identified by its MAC address. The dynamic range now starts at .30, so reserved addresses stay outside it.

```text
host CLI1 {
    hardware ethernet 00:0c:29:4a:90:72;
    fixed-address 192.168.1.20;
}
```

```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
sudo systemctl restart dhcpd
```

![Reservation](Screenshots/30-dhcp-reservation.png)

## 9. Check the reservation

```bash
sudo nmcli connection up ens224
ip a show ens224
```

![Reservation check](Screenshots/31-reservation-check.png)

## 10. Refuse a machine
A client can be blocked by its MAC address, so the server gives it no address. The block is removed after the test.

```text
host PC2 {
    hardware ethernet 00:0c:29:78:78:96;
    deny booting;
}
```

```text
ipconfig /release Ethernet0
ipconfig /renew Ethernet0
```

![DHCP deny](Screenshots/32-dhcp-deny.png)