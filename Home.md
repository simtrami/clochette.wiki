# How to setup the ticket printer and cash drawer

_This page is a work in progress._

1. [Choosing a printer and a cash drawer](#1-choosing-a-printer-and-a-cash-drawer)
2. [Setting up the connection locally](#2-setting-up-the-connection-locally)
3. [Setting up the connection through the Internet](#3-setting-up-the-connection-through-the-internet)
    1. [Setting up a VPN (OpenVPN)](#3i-setting-up-a-vpn-openvpn)
        1. [Using an installer](#3ia-using-an-installer)
        2. [Testing the installation](#3ib-testing-the-installation)
    2. [Configuring the VPN on the remote PC](#3ii-configuring-the-vpn-on-the-remote-pc)
        1. [Choosing the right device](#3iia-choosing-the-right-device)
        2. [Importing the VPN configuration](#3iib-importing-the-vpn-configuration)
        3. [Giving the remote PC a fixed IP](#3iic-giving-the-remote-pc-a-fixed-ip)
        4. [Connecting to the VPN on system startup](#3iid-connecting-to-the-vpn-on-system-startup)
    3. [Forwarding the app's commands to the printer](#3iii-forwarding-the-apps-commands-to-the-printer)

## 1. Choosing a printer and a cash drawer

> WIP

## 2. Setting up the connection locally

> WIP

## 3. Setting up the connection through the Internet

The goal is to setup a network infrastructure connecting the web server to the ticket printer using a proxy remote PC connected on a virtual LAN served by a VPN installed on the server.
The remote PC will use a utility called **socat** for forwarding the printing commands sent by the server to the PC's USB interface corresponding to the printer.

![Network diagram](https://camo.githubusercontent.com/1512efbc5ea390c3c34588eed36258ed917994c7/68747470733a2f2f696d6775722e636f6d2f724b4c594a65562e706e67)

### 3.i. Setting up a VPN (OpenVPN)

#### 3.i.a. Using an installer

On your server, install this solution by [@Nyr](https://github.com/Nyr): [Nyr/openvpn-install](https://github.com/Nyr/openvpn-install)

```sh
wget https://git.io/vpn -O openvpn-install.sh && bash openvpn-install.sh
```

Unless you ran it with the root user (which you shouldn't), it should fail telling you it must be run with sudo privileges.

Add execution rights to the file and run it.

```sh
chmod +x openvpn-install.sh
sudo ./openvpn-install.sh
```

Setup your VPN with what you can: indicate the domain pointing to the server, and then use the default configuration options (UDP, port 1194, etc.).
Then, indicate the name for the client which will be connected to the VPN (the remote PC's name would be a smart one).
Now you get an OpenVPN configuration file for the client in the current directory (or if things got weird, in the `/root` directory).

#### 3.i.b. Testing the installation

Download it on your computer (`scp` would be a wise tool here) and try to connect to your server with it ([OpenVPN GUI clients](https://openvpn.net/download-open-vpn/), [How to connect](https://www.wikihow.com/Connect-to-an-OpenVPN-Server)).

> If it seems to timeout, check your server's firewall for `1194/udp` (this should have been set up by the installer) or your server's provider's firewall if it allows inbound connection on port 1194 via UDP.
> If it still doesn't work after opening the port, check your computer's firewall or your router's for outbound traffic on this port.
>
> Sometimes companies and universities block outbound ports over 1024.
> If you have no simple solution for working with that port, re-run the installer, remove OpenVPN, re-re-run it, set it up so it uses a port you can use (443/udp for instance as only 443/tcp is used by the web server) and confirm it's working.
>
> If it still does not work, adapt, improvise, overcome. Good luck!

So you have a working VPN, this means you now have your server and any other connected computer on the same LAN.
They can communicate securely and directly.
This is mandatory for sending commands to the printer.
Now we have to elaborate a way for the server to send data to the printer via a proxy PC to which it is USB connected.

### 3.ii. Configuring the VPN on the remote PC

#### 3.ii.a. Choosing the right device

You'll only need this device to be able to connect to the server's VPN via Internet and the printer via USB.
A Raspberry Pi would be more than enough.
You can still imagine using this PC as an interface to the app for the staff to use, as it would need to be near the ticket printer and the cash drawer.
Here we used an old tower PC with some light GUI Linux distribution, a screen, a keyboard and a mouse.

#### 3.ii.b. Importing the VPN configuration

On the PC, install an openvpn client (the CLI will suffice: on Debian/Ubuntu `sudo apt install openvpn`).
Then, import the .ovpn file you generated using the installer for this PC and try connecting to the server with it.

```sh
openvpn --config remotepcname.ovpn
```

> Make sure **remotepcname** matches the name you gave the installer for generating the configuration for your remote PC.

> Don't be shy to use sudo privileges if it asks for it.

> If things don't go as planned, you can try to troubleshoot the connection with the help written above in [3.i.b.](#3ib-testing-the-installation).

#### 3.ii.c. Giving the remote PC a fixed IP

If you've already played a bit with OpenVPN, you now the first client to connect to the VPN tend to have the lowest IP value in the subnet (ie. `10.8.0.2` if you didn't edit the configuration, `10.8.0.1` is the server's IP).
However, this is uncertain, even more if you have other clients.
Our solution will consist in sending messages to the remote PC using its IP on the VPN, thus we need to make sure to know its IP anytime, in any situation.
In order to do this, we'll need to give it a fixed IP.

Edit the server's configuration to tell it where to find specific client configuration and add one for your remote PC.

```sh
# Do not copy paste! Muchas gracias.
sudo su
echo "client-config-dir ccd" >> /etc/openvpn/server/server.conf
mkdir /etc/openvpn/server/ccd
echo "ifconfig-push 10.8.0.100 255.255.255.0" > /etc/openvpn/server/ccd/remotepcname
exit
```

> Make sure **remotepcname** matches the name you gave the installer for generation the configuration for your remote PC.

Now stop the connection on the remote PC if you did not already and restart it.
If you see your IP corresponds to the one given (`10.8.0.100` here), congrats, have [a cookie](https://upload.wikimedia.org/wikipedia/commons/f/f1/2ChocolateChipCookies.jpg).

> You can see your IP on the VPN in the client's logs or using your favourite network manager, like `ip`: `ip a`.

#### 3.ii.d. Connecting to the VPN on system startup

According to OpenVPN's community resources ([here](https://openvpn.net/community-resources/configuring-openvpn-to-run-automatically-on-system-startup/)), simply put your client's configuration file in the `/etc/openvpn` directory and change it's file extension from `.ovpn` to `.conf`.
Also, make sure the service is enabled and will be launched on startup.

```sh
sudo systemctl enable openvpn
```

### 3.iii. Forwarding the app's commands to the printer

Now is the tricky part (yeah, everything should have been nice and smooth until there, sorry if it didn't 🤷), we'll setup a script that will transfer the packets sent by the app on a certain port on the remote PC, to the printer via the USB interface it's connected to.
For doing that we will use the `socat` ([SOcket CAT](https://linux.die.net/man/1/socat)) utility.

For a printer connected on the USB port at `/dev/usb/lp0`, the command to transfer the stream coming from the 8888/tcp port is the following.

```sh
/usr/bin/socat -u TCP-LISTEN:8888,fork,reuseaddr,bind=10.8.0.100 OPEN:/dev/usb/lp0
```

You can see it runs until it's forcibly stopped via `ctrl+c`.
Running in the background (add a `&` at the end of the line), we'd need to SIGKILL it (ie. `kill -9 "$(ps -ae | grep 'socat' | awk '{ print $1 }')"`)
Therefore it is possible to make it a systemd or sysvinit service.
However, as it depends on the VPN connection, it'd need to be delayed until OpenVPN connects, plus I'm not great at making services, so we'll keep it stupid and put it in a cron.

Here you can copy, put in a file (like `/etc/init.d/connect_printer`) and adapt my script for your setup and then add the crontab line to run it basically every minute - because your PC does not have anything else to do.

```bash
#!/bin/bash
### BEGIN INIT INFO
# Provides:          socat
# Required-Start:    $local_fs $remote_fs $network $syslog $named
# Required-Stop:     $local_fs $remote_fs $network $syslog $named
# Default-Start:     5
# Default-Stop:      0 1 6
# Short-Description: Listens to port 8888 and forwards to /dev/usb/lp0
# Description:       Uses Socat for transfering printing commands to printer
#  This script will start the socat listener on port 8888 and forwards everything to /dev/usb/lp0
### END INIT INFO

pid="$(ps -ae | grep 'socat' | awk '{ print $1 }')"

case "$1" in
    start)
        if [ ! -z "$pid" ]
        then
            echo "Process already started"
        else
            /usr/bin/socat -u TCP-LISTEN:8888,fork,reuseaddr,bind=10.8.0.100 OPEN:/dev/usb/lp0 &
            echo "Started 'socat -u TCP-LISTEN:8888,fork,reuseaddr,bind=10.8.0.100 OPEN:/dev/usb/lp0' in the background"
        fi
        ;;
    stop)
        if [ ! -z "$pid" ]
        then
            kill -9 "$pid"
            echo "Socat stopped with 'kill -9'"
        else
            echo "Service is not running"
        fi
        ;;
    restart)
        shift
        $0 stop ${@}
        $0 start ${@}
        ;;
    *)
        echo "Usage: /etc/init.d/connect_printer {start|stop|restart}"
        exit 1
        ;;
esac

exit 0
```

> If you think you can edit this script, or the whole solution, to something less wacky, please feel free to open an issue, I'm looking forward to it 😃 ! 

```sh
# Do not copy-paste! Muchas gracias.
sudo crontab -e
# In the editor, at the end, add the following line
* * * * * /etc/init.d/connect_printer start >> /dev/null
```

If socat is already running, it won't do anything but print a message to `/dev/null`.

Now you might want to try it out: configure you parameters.yml file with the right values for the `escpos_printer` variables.

```yaml
env(escpos_printer_ip): 10.8.0.100
env(escpos_printer_port): 8888
```

Clear the cache (`php bin/console cache:clear`) and try to open the cash drawer from the purchase page (`/purchase`).

🎉 🎉 🎉 