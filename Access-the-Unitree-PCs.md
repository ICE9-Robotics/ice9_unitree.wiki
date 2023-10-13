# Access the Unitree PCs

## Keyboard and mouse access
The Unitree GO1 has four onboard computers that we generally need access to including a Raspberry Pi 4, and three Jetson Nanos. Users can access three of these PCs (the RP4 and two of the Nanos) through external USB and HDMI ports found on the back of the robot. However, it is always useful and convenient to access the PC through SSH with a remote PC. 

## Ethernet
The four PCs are under the same subnet connected through an internal network switch under the subnet of 192.168.123.xxx. Unfortunately, there is no external ethernet port from the network switch. The ethernet port on the back of the robot is a USB ethernet plugged into one of the Nanos, known as the head Nano, and the port is supposedly reserved for a LiDar.

However, users may find it convenient to just use the USB ethernet to communicate with the robot. After plugging a good ethernet cable into the port, you need to set your IP address to 192.168.123.170. Then you should be able to ping and ssh into all the PCs.

## Wifi
Wifi connection is the most convenient in my opinion, but require a bit of setup. 

The RP4 has a wifi dongle that publishes a wifi hotspot under the subnet of 192.168.12.xxx, which is different from that linked by the network switch. Therefore, we need to create a route to communicate with the network switch from the wifi.

Here are the steps:
1. Join the Unitree_GO wifi, password is 888888888. It may appear within 1-2 minutes after the robot is powered up.
2. Set the ip address to 192.168.12.170:
```
sudo ifconfig <interface_name(e.g. wlan0)> 192.168.12.170
```
3. You should be able to ping 192.168.12.1:
```
ping 192.168.12.1
```
4. add the correct IP route:
```
sudo route add -net 192.168.123.0 netmask 255.255.255.0 gw 192.168.12.1
```
5. Now the PC should be able to communicate with the Head Nano on Unitree. Test the connection:
```
ping 192.168.123.15
```
6. You should be able to SSH into any Unitree Go1 PCs