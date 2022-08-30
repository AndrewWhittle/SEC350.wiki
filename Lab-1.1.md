# Configuring VM's + Routing and DMZ
* To access vcenter use [https://vcenter02.cyber.local](https://vcenter02.cyber.local)
## Computers
### rw01
* Threat actor
* OS: Xubuntu
### fw01
* Router
* OS:vyOS
### web01
* Web server
* OS: CentOS
### log01
* syslog traffic
* OS: Centos
## Important Commands
* `adduser USER`: creates a new user
* `passwd USER`: changes password for user
* `usermod -aG wheel USER`: _Centos_ grants user sudo privledges
* `nmtui`: _Centos_ opens network configuration menu
* `ip a`: displays address on a device
* `hostnamectl set-hostname HOSTNAME`: _xubuntu_ sets hostname
* `set system host-name HOSTNAME`: _vyOS_ sets hostname
* `show interfaces`: _vyOS_ displays interfaces
* `delete interfaces ethernet ethX address DHCP`: _vyOS_ deletes dhcp from an interface
* `set interfaces ethernet ethX description DESCRIPTION`:  _vyOS_ creates a description for an interface
* `set interfaces ethernet ethX address IPADDRESS/MASK`: _vyOS_ sets an IP address and mask to an interface
* `set protocols static route 0.0.0.0/net-hop IPADDRESS`: _vyOS_ establish a default gateway
* `set system name-server IPADDRESS`: _vyOS_ sets DNS server
* `set nat source rule 10 /description description/outbound-interface ethX/source address IPADDRESS/MASK/translation address masquerade`: four different commands for rule 10, in order, sets description, set an outbound interface, sets the source address, idk what masquerade does
* `set service DNS forwarding /listen-address IPADDRESS/allow-from IPADDRESS/system`: each command sets a different IP for DNS
* `firewall-cmd --list-all`: list firewall information
* `firewall-cmd --zone=public --add-port=PORT --permanent`: add a port permanently to the firewall
* `netstat -tupan : grep 514`: see if rsyslog is listening at the appropriate ports
## Notes
* First computer set up was rw01. rw01 is a linux system based upon ubuntu. This will be used to test our firewall defenses. Located on WAN network
* Second computer was fw01. fw01 uses vyOS, a cosoe based network appliance. 'a favorite among networking and security professionals'. it will act as our router, firewall is for another class. fw01 has three network interfaces, WAN, DMZ, LAN. It should provide routing and NAT to the clients on the three networks
** vyOS uses the command `configure` to enter a configuration console where you can input commands that must then be committed, `commit' and saved, `save`(think github). to setup the three newtoks, they must be established as interfaces. We use `set protocols static route 0.0.0.0/net-hop 10.0.17.2` and `set system name-server 10.0.17.2` to set the default gateway and DNS server to the SEC-350 gateway firewall at 10.0.17.2.
* Then we configure web01, a CentOS web server. It will be located within the DMZ network. Because of this the gateway and DNS server will be the DMZ interface on fw01 aka 172.16.50.2
* fw01 then needs to be configured NAT and DNS forwarding. To do this we give rule 10 a description of NAT FROM DMZ to WAN, which will remind us in the future. AN outbound interface is set, a source address, and translation address. Then DNS forwarding needs to be established. We use the `set service DNS forwarding` to set a listen address and allow from address.
* log01 is next and is going to be on a segmented part of the network. However, for its initial setup,. it must be on the DMZ network
* then we configure httpd on web01. we do this be [installing](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7) httpd and then starting it. Dont forget to configure the firewall by adding ports 80, 443 TCP or services HTTP, HTTPS
* we then test httpd on web01 from rw01. on rw01 we create a static route to the router, By going to network settings, ipv4 you can find an option to edit routes
* then we begin rsyslog configuration. [First](https://www.xmodulo.com/open-port-firewall-centos-rhel.html) we allow UDP and TCP 514 on log01. Then we need to modify/etc/rsyslog.conf on log 01 by uncommenting the sections on UDP and TCP syslog reception. Then to configure the rsysylong on web01 we need to create a file, we named it `etc/rsyslog.d/sec350.conf`. In it we put the line `user.notice @172.16.50.5`. `User` address the syslog facility, `notice` is the syslog priority, `@` represents udp(@@ for TCP) and the last bit is the remote syslog server
*To test rsyslog system, go to log01 and input `tail -f /var/log/messages`. then on web01 use `logger -t test MESSAGE`. if the system worked correctly you should be able to go back to log01 and see your message displayed.
* lastly we ssh from rw01 to web01 and thenfrom web01 to log01 as a final test