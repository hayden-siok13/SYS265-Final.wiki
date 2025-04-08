# Configuration
This page will cover the steps we took to configure workstations 1 and 2. Workstation 1 and two will have the same configuration steps just with different IP addresses. Thus the steps will only be listed out one time.

## First Step
The first step to configuring the workstations is to change the network adapter in vSphere from the WAN to our LAN network. This allows the work stations to communicate with other systems on the LAN and access the internet through our firewall. Once the network adapter is set to the LAN power on the system.

## Second Step
After the system has powered on and booted, log in and find the network icon in the bottom right corner of the screen. Click on the icon to bring up the network pop up. On said pop up locate and click on Network & Internet settings. This should open the Settings on the Network Status Page, from there click on Change adapter options. Doing so should open the Network Connections window, where right clicking on Ehternet0 should allow access to Properties. In properties double clicking on 