# DDNS - Dynamic DNS with DHCP and BIND9

Automated Dynamic DNS configuration using ISC-DHCP-Server and BIND9 in Vagrant.

## Quick Start

```bash
# 1. Start VMs
vagrant up

# 2. Configure DNS
vagrant ssh dns
sudo apt update && sudo apt install bind9 bind9utils -y
sudo tsig-keygen -a hmac-sha256 ddns-key | sudo tee /etc/bind/ddns.key

# Create /etc/bind/named.conf.local
sudo nano /etc/bind/named.conf.local
  zone "lab.local" {
    type master;
    file "/etc/bind/db.lab.local";
    allow-update { any; };
};

zone "58.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/db.192.168.58";
    allow-update { any; };
};

# Create forward zone
sudo nano /etc/bind/db.lab.local
  $TTL    604800
@       IN      SOA     lab.local. root.lab.local. (
                          2         ; Serial
                     604800         ; Refresh
                      86400         ; Retry
                    2419200         ; Expire
                     604800 )       ; Negative Cache TTL

@       IN      NS      dns.lab.local.
dns     IN      A       192.168.58.10
dhcp    IN      A       192.168.58.11

# Create reverse zone
sudo nano /etc/bind/db.192.168.58
  $TTL    604800
@       IN      SOA     lab.local. root.lab.local. (
                          2         ; Serial
                     604800         ; Refresh
                      86400         ; Retry
                    2419200         ; Expire
                     604800 )       ; Negative Cache TTL

@       IN      NS      dns.lab.local.
10      IN      PTR     dns.lab.local.
11      IN      PTR     dhcp.lab.local.

# Restart DNS
sudo systemctl restart bind9

# 3. Configure DHCP (new terminal)
vagrant ssh dhcp
sudo apt update && sudo apt install isc-dhcp-server -y

# Create DHCP config
sudo nano /etc/dhcp/dhcpd.conf
  authoritative;
default-lease-time 600;
max-lease-time 7200;

subnet 192.168.58.0 netmask 255.255.255.0 {
    range 192.168.58.100 192.168.58.200;
    option routers 192.168.58.1;
    option domain-name-servers 192.168.58.10;
    option domain-name "lab.local";
}

# Configure interface and restart
echo 'INTERFACESv4="enp0s8"' | sudo tee /etc/default/isc-dhcp-server
sudo systemctl restart isc-dhcp-server

# 4. Test (new terminal)
vagrant ssh cliente
sudo dhclient -r
sudo dhclient
ip addr show

# Verify DNS
nslookup dns.lab.local 192.168.58.10
```
