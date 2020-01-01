1， /etc/sysconfig/network-scripts/ifcfg-eth0:1
BOOTPROTO=static

DEVICE=eth0:1

ONBOOT=yes

STARTMODE=auto

TYPE=Ethernet

USERCTL=no

IPADDR="172.16.0.153"

NETMASK="255.255.0.0"

2. centos 8 

dnf install network-scripts
ifup eth0:1

ifconfig eth1:1 172.16.91.151 netmask 255.255.255.0 broadcast 172.16.95.255
ifconfig eth0:1 172.16.91.151 netmask 255.255.255.0 broadcast 172.16.95.255

ip route add 172.16.91.0/24 via 172.16.95.253 dev eth0
ip route del 172.16.91.0/24

iptables -t nat -A OUTPUT -d 172.16.0.153/32 -j DNAT --to 172.16.91.149
iptables -L -t nat --line-numbers

iptables -t nat -D POSTROUTING 1

浮动ip 修改 一定要修改对应的路由表， server 之间很可能不在一个子网网段！
