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
