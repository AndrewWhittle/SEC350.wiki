# Commands
* `firewall-cmd --zone=public --add-port=PORT/SERVICE --permanent`: Opens a port
* `firewall-cmd --zone=public --remove-port=PORT/SERVICE --permanenet`: close a port
* `firewall-cmd --reload`: ALWAYS RELOAD AFTER CHANGES
# Notes
* We are going to be using a more modern logging system called Wazuh. We will also install agents onto it later down the line.
* To install wazuh on log01 use `curl -s) https://packages.wazuh.com/4.3/wazuh-install.sh && suco bash ./wazuh-install.sh -a`. DONT FORGET TO NOTE THE ADMIN AND PASSWORD. WE then need to update our firewall by opening ports 1515/tcp, 1514/tcp, 514/tcp, 514/udp, 55000/tcp, and 443/tcp. By going to 172.16.50.5 in a web browser you can see your wazuh manager. The DMZ is a not great place for a log sever so we are going to move log01 to the LAN segment. This involves changing log01's network to LAN, IP and web01's syslog's config to the new IP. Vyos syslog config will also need to point to the new IP.
* We will then be deploying a new aganet in Wazuh. Selecting REdhat/centos 6 or higher, x*^_84, 172.16.150.5, default and running the commands the agent on web01 the agent should be set up. After attempting an invalid login on web01, our authentication fails will pop up in the wazuh security events.