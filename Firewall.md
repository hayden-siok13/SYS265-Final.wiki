# Set Up
This page will cover the setup steps we went through to configure our pfsense firewall.
## First Step
The first step taken to set up the fire wall is to add a second network adapter in vcenter. This is done before the firewall is powered on. Once the second network adapter was added we set it to our LAN network. This is done so that the systems on our network can communicate with one another as well as the web.

## Second Step
The next step is to set the WAN IP address, we did this in our firewalls CLI. Selecting option 2: Set interface(s) IP address starts the process for setting the IP. Once prompted we selected option 1 to configure em0's IP address. We selected to not assign the IPv4 address using DHCP. Set the IP address manually as the IP we were assigned. Assigned the subnet /24, and set the Upstream Gateway to corresponding IP. Selected no for reverting to HTTP. Finally selected no for all IPv6 options and did not assign an IPv6 address.

## Third Step
Another step for the firewall is to configure the LAN IP address. This can be done by following the same steps as setting the WAN IP. The only differences are selecting em1, and configuring LAN instead of WAN. We will not be using IPv6 for the LAN and are not assigning the Ipv4 address using DHCP.

## Fourth Step
After configuring the WAN and LAN, tests can be run by entering the command line and trying to ping 8.8.8.8. IF the ping is successful then the WAN is properly configured and running. Now go configure one of the workstations. After configuring one of the windows work station using the LAN as the default gateway. Test if the firewall can ping the workstation(on workstation will need to allow Printer Sharing options for IMCP). If the pings are successful then we can finish setting up the firewall.

## Fifth Step
On wks01 open a web browser and enter the LAN address into the search bar. In our case that is https://10.0.5.2, that should load the pfsense web page where we will finish configuring the firewall. For the firewall configurations the only things we will change from the defaults are the hostname, this will change the firewalls host name. The domain, this is where we will assign our domain name. The Primary DNS server. We will uncheck block RFC1918 Private Networks. Finally change the password from the pfsense defaults. 

### Complete
After following these steps your firewall should be configured and running properly for your network. More can be done to the firewall if DHCP is going to run off of the firewall, but for this we will not be running DHCP off of the firewall.

