Make a new DHCP pool: ip dhcp pool *pool_name*
Edit the network for the pool network *network_number* *subnet_mask*
Specify the default gateway default-router *gateway_ip*

--------------------------------------------------------------------------------------------------
Server Pool

Access the server in PT
Go to “Services” 
Choose “DHCP” from the list
Configure the DHCP settings, like Subnet Mask and Default Gateway.

----------------------------------------------------------------------------------------------------
IP Helper

IP helper address to relay DHCP requests: ip helper-address *server_address*