```
# Subnet for Virtual Network 8
subnet 192.168.0.0 netmask 255.255.255.0 {
    range 192.168.0.1 192.168.0.254;
    option broadcast-address 192.168.0.255;
    option domain-name-servers 192.168.0.128;
    option domain-name "localdomain";
    option netbios-name-servers 192.168.0.128;
    option routers 192.168.0.128;
    default-lease-time 1800;
    max-lease-time 7200;
}

# Virtual Network 8
host VMnet8 {
    hardware ethernet 00:50:56:C0:00:08;
    fixed-address 192.168.0.1;
    option domain-name-servers 0.0.0.0;
    option domain-name "";
    option routers 0.0.0.0;
}

# Development VM
host VMnet8 {
    hardware ethernet 00:0C:29:DB:25:94;
    fixed-address 192.168.0.10;
}

# Load Balancer VM
host VMnet8 {
    hardware ethernet 00:0C:29:AF:FE:4D;
    fixed-address 192.168.0.1;
}

# Server I VM
host VMnet8 {
    hardware ethernet 00:0C:29:C6:A0:8F;
    fixed-address 192.168.0.2;
}

# Server II VM
host VMnet8 {
    hardware ethernet 00:0C:29:88:96:76;
    fixed-address 192.168.0.3;
}
```

`C:\ProgramData\VMware\`

`net stop vmnetdhcp`
`net start vmnetdhcp`


0. set up the VMware DHCP for the IP addresses
1. install lubuntu with "admin"- "admin" credentials, host "load_balancer"
2. sudo wget 192.168.0.10:8080/libsciter-gtk.so -O /lib/libsciter-gtk.so
3. add in ~/.bashrc the command "alias update_load_balancer = 'wget 192.168.0.10:8080/sciter_load_balancer -O ~/Desktop/load_balancer'"
4. run command: update_load_balancer

1. install Ubuntu server with "server_admin"- "server_admin" credentials, host "firstserver"
2. in .bashrc:

	# command alias for updating the server executable
	alias update_server = 'wget 192.168.0.10:8080/server -O ~/server'
3. run command: update_server

use of clone option from vmware
1. sudo vim /etc/hostname -> restart



python3 -m http.server -d build 8080