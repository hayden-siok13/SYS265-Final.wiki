# Configuration
This page will cover the steps we took to configure workstations 1 and 2. Workstation 1 and two will have the same configuration steps just with different IP addresses. Thus the steps will only be listed out a single time, with distinctions between the addresses used for each.

## First Step
The first step to configuring the workstations is to change the network adapter in vSphere from the WAN to our LAN network. This allows the work stations to communicate with other systems on the LAN and access the internet through our firewall. Once the network adapter is set to the LAN power on the system.

## Second Step
After the system has powered on and booted, log in and find the network icon in the bottom right corner of the screen. Click on the icon to bring up the network pop up. On said pop up locate and click on Network & Internet settings. This should open the Settings on the Network Status Page, from there click on Change adapter options. Doing so should open the Network Connections window, where right clicking on Ehternet0 should allow access to Properties. In properties double clicking on Internet Protocol Version 4 (TCP/IPv4) will open a pop up where we can manually enter an IP address, subnet mask, default gateway, and DNS server.

## Third Step
Now that we can enter this information we set Wks1 to 10.0.5.20 and Wks2 to 10.0.5.22. The subnet mask for both systems was set to 255.255.255.0. Our default gateway was set to 10.0.5.2 with the DNS server being set to the same thing for now. (We will come back and change the DNS server address once it is set up)

## Fourth Step
The next step for our workstation configurations is to set the host-names of the systems. This is done through the Settings, similarly to how we set the IP addresses. Once in Settings go to the System option, from there go to the bottom of the page to find About. In the about section there will be a Rename This PC option. Using that the hostname of the windows system can be changed. For the change to take effect the windows system will need to restart. 