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