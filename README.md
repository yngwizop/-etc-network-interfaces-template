# /etc/network/interfaces - template explanaiton
template for `linux network` config with descriptions
## The loopback network interface

### `auto lo`
- automatically brings up (activate) the lo interface during the boot sequence

### `iface lo inet loopback`
- `iface lo` Specifies that this configuration block is for the interface named `lo`,
- `inet` defines IPv4 address family - could be
- `loopback` assigns **127.0.0.1** and hostname **localhost** to this interface

## The primary network interface

### `auto eth0`
- automatically activate `eth0` on boot

### `iface eth0 inet static`
- `address 192.168.1.100` static IPv4 address
- `netmask 255.255.255.0` subnet mask
- `network 192.168.1.0` the address ot the network itself
- `broadcast 192.168.1.255` broadcast for the client
- `gateway 192.168.1.254` gateway to reach the internet

