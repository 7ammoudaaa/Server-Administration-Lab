# Lab 03 - DNS Server

[Back to home](README.md)

## DNS - Theory
DNS translates names into IP addresses (forward lookup) and IP addresses into names (reverse lookup). BIND is the DNS software; its service is called named.

## 1. Install BIND

```bash
sudo dnf install -y bind bind-utils
rpm -q bind bind-utils
```

![BIND install](Screenshots/34-dns-install.png)