*i need to figure out DHCP servers*
For WAN i.e. 10.10.27.0/24 network am using my Home router static DNS configurations
For LAN ???
## ProxMox Network
![Pasted image 20250416225435](images/pasted-image-20250416225435.png)
 **vmbr0**: (bridged to physical interface `eno1` )
10.10.27.27/24
**vmbr1**: Local Net
10.9.27.254/24
### VM101: pfsense 2.7.2
**WAN(vmbr0):**  *local router net*
10.10.27.3
 **LAN(vmbr1):** *LAB Network*
10.9.27.3

### VM102: SIEM
**hostname:** 
 **vmbr0:** *local router net*
10.10.27.4
**vmbr1:**  *LAB Network*
10.9.27.4

### VM103: attacker01
**hostname:** 
**vmbr0:**  *local router net*
10.10.27.7
**vmbr1:**  *LAB Network*
10.9.27.7

### VM104: sensor01
**hostname:** 
**vmbr0:** *local router net* 
10.10.27.10
**vmbr1:** *LAB Network*
10.9.27.10

### VM105: jumpserver01
**hostname:** 
**vmbr0:**  *local router net*
10.10.27.9
**vmbr1:**  *LAB Network*
10.9.27.9

### VM105: carlycaptur3s
NET0(VMBR0): XX:XX:XX:XX:XX:XX: 10.10.27.127
NET1(VMBR1): XX:XX:XX:XX:XX:XX: 10.9.27.127

How To Run Suricata
Check How To Run Suricata in inline mode and apply to lab
![Pasted image 20250421005821](images/pasted-image-20250421005821.png)
HackerSploit Lab
![Pasted image 20250421010016](images/pasted-image-20250421010016.png)
