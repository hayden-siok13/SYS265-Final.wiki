# Set Up
This page will cover the setup steps we went through to configure our pfsense firewall.
## First Step
The first step taken to set up the fire wall is to add a second network adapter in vcenter. This is done before the firewall is powered on. Once the second network adapter was added we set it to our LAN network. This is done so that the systems on our network can communicate with one another as well as the web.

## Second Step
The next step is to set the WAN IP address, we did this in our firewalls CLI. Selecting option 2: Set interface(s) IP address starts the process for setting the IP. Once prompted we selected option 1 to configure em0's IP address. We selected to not assign the IPv4 address using DHCP. Set the IP address manually as the IP we were assigned. Assigned the subnet /24, and set the Upstream Gateway to corresponding IP. Selected no for reverting to HTTP. Finally selected no for all IPv6 options and did not assign an IPv6 address.

## Third Step
Another step for the firewall is to configure the LAN IP address. This can be done by following the same steps as setting the WAN IP. The only differences are selecting em1, configuring LAN, and 

## Fourth Step
