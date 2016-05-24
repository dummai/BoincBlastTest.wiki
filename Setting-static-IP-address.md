#Setting static IP address

1.Username and Password of superuser are required.

2.Edit `'/etc/network/interfaces'` with this command:
>```$ sudo nano /etc/network/interfaces```

3.The following file is an example for setting a static IP address at 111.11.111.123:
```
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).
source /etc/network/interfaces.d/*
# The loopback network interface
auto lo
iface lo inet loopback
# The primary network interface
allow-hotplug eth0
iface eth0 inet static
address 111.11.111.123
netmask 255.255.255.0
network 111.11.111.0
broadcast 111.11.111.255
gateway 111.11.111.254
```

4.Restart the server and check IP address again with this command:
>```$ sudo nano /etc/network/interfaces```


