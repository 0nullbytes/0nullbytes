### Installation
i) Create Proxmox VM
![Pasted image 20241124141801](images/pasted-image-20241124141801.png)

![Pasted image 20241124141937](images/pasted-image-20241124141937.png)

![Pasted image 20241124143632](images/pasted-image-20241124143632.png)

![Pasted image 20241124143847](images/pasted-image-20241124143847.png)

![Pasted image 20241124143938](images/pasted-image-20241124143938.png)

![Pasted image 20241124144001](images/pasted-image-20241124144001.png)

![Pasted image 20241124144114](images/pasted-image-20241124144114.png)

![Pasted image 20241124144136](images/pasted-image-20241124144136.png)

- Add Network interfaces

![Pasted image 20241124144639](images/pasted-image-20241124144639.png)
WAN interface on **vmbr0** Network
![Pasted image 20241124144832](images/pasted-image-20241124144832.png)

LAN interface on **vmbr1** Network

![Pasted image 20241124145241](images/pasted-image-20241124145241.png)

![Pasted image 20241124150039](images/pasted-image-20241124150039.png)

ii) Run the installer

![Pasted image 20241124150231](images/pasted-image-20241124150231.png)

![Pasted image 20241124150346](images/pasted-image-20241124150346.png)


![Pasted image 20241124150708](images/pasted-image-20241124150708.png)


![Pasted image 20241124151549](images/pasted-image-20241124151549.png)

![Pasted image 20241124151634](images/pasted-image-20241124151634.png)

![Pasted image 20241124151655](images/pasted-image-20241124151655.png)


![Pasted image 20241124151717](images/pasted-image-20241124151717.png)


![Pasted image 20241124151755](images/pasted-image-20241124151755.png)

Finalize installation Process after reboot with correct WAN and LAN interface selected.
Skip VLAN Setup

iii) Network Configuration on Pfsense
Default Installation IP Address assignment is as follows;
![Pasted image 20241124153600](images/pasted-image-20241124153600.png)

WAN -> DHCP Assignment from Bridge Interface (getting the IP from my Router)
LAN -> Gets Default IP Assignment

**WAN Static IP Configuration**
Its in best Practice to Configure Static assignment of WAN assignment on Pfsense and my local router
a) On Router
Get MAC Address of WAN Interface (Proxmox GUI/pfsense shell)
![Pasted image 20241124154235](images/pasted-image-20241124154235.png)


Assign IP on Router  
![Pasted image 20241124162000](images/pasted-image-20241124162000.png)

b) on pfsense 
![Pasted image 20241124162343](images/pasted-image-20241124162343.png)

![Pasted image 20241124162523](images/pasted-image-20241124162523.png)




**LAN Static IP Configuration** 
a) On pfsense console select option 2
b) Select LAN Interface
![Pasted image 20241124155925](images/pasted-image-20241124155925.png)

![Pasted image 20241124160420](images/pasted-image-20241124160420.png)

![Pasted image 20241124160530](images/pasted-image-20241124160530.png)

Final WAN and LAN Configuration
![Pasted image 20241124162609](images/pasted-image-20241124162609.png)

iv) Pfsense GUI Init
Temporarily Disable Pfsense fw from shell to access it on web
`pfctl -d`

Access pfsense on web
![Pasted image 20241124184333](images/pasted-image-20241124184333.png)

![Pasted image 20241124184753](images/pasted-image-20241124184753.png)
