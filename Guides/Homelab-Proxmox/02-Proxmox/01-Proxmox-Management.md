## Network
To configure/change a Proxymox VE IP address from the command line, you can:  

1. Make changes to the file `/etc/network/interfaces`    
2. Restart the networking service with `systemctl restart networking`
3. Update ip on `/etc/hosts` file as well
4. Update DNS IP(to gatewayip) on `/etc/resolv.conf`

## Proxymox Access
Web: `https://10.10.27.27:8006
SSH: `10.10.27.27
Password: `<your root password>`

Initialization Script:

SSH into the server and run Proxmox VE Post Install
```
bash -c "$(wget -qLO - https://github.com/tteck/Proxmox/raw/main/misc/post-pve-install.sh)"
```


## ProxMox Updates
To Run Updates on ProxMox Node;

![Pasted image 20241121231744](images/pasted-image-20241121231744.png)

## ProxMox Network Management
i) Enable VLAN on Bridge Interface
==*A bridge interface in Proxmox (acts as TrunkPort) is a logical construct that connects physical network adapters to Proxmox and allows Proxmox to understand VLANs. The bridged model is the default mode for new Proxmox VE installations*
![Pasted image 20241124122119](images/pasted-image-20241124122119.png)

ii) Define VLAN IDS
*a) Gui Way*
![Pasted image 20241124123408](images/pasted-image-20241124123408.png)
*b) Command line*
`vim /etc/network/interfaces`
![Pasted image 20241124123542](images/pasted-image-20241124123542.png)
To apply changes
`systemctl restart networking`

iii) Create Additional Bridge Network to act as Internal LAN
- Navigate to **Datacenter →** **Select proxmox node -> System -> Network**
- Click on **Create → Linux Bridge**.
- Provide a name for the new bridge (e.g., `vmbr1`).
- Do **not** assign any physical interface to this bridge, as it will be used as an internal network.
- Save and apply the configuration.
![Pasted image 20241124134413](images/pasted-image-20241124134413.png)


iii) Configure Management IP on a different VLAN *==(pending implimentation)==*
Out of the box Management IP on Proxmox carries untagged VLAN traffic from the bridged adapter. To separate Management IP to a separate VLAN modify network config to;
`vim /etc/network/interfaces`

![Pasted image 20241124125106](images/pasted-image-20241124125106.png)
Restart `networking` to apply changes
`systemctl restart networking`

### Enable Promiscuous Mode

1. Edit `/etc/network/interfaces` on Proxmox host:

`vim /etc/network/interfaces`

2. Add this line inside the `vmbr0` block:

`post-up ip link set $IFACE promisc on`

Your final block should look like this:
```
auto vmbr0
iface vmbr0 inet static
	address 10.10.27.27/24
	gateway 10.10.27.1
	bridge-ports eno1
	bridge-stp off
	bridge-fd 0
	bridge-vlan-aware yes
	bridge-vids 3,9,10,27
        post-up ip link set $IFACE promisc on

```

3. Apply without reboot:
`ifreload -a`

Then run:

`ip link show vmbr0`

✅ You should now see `PROMISC` active.

## VM Creation
To install a virtual machine (VM) within Proxmox VE, you'll first need to upload the desired ISO image, then create a new VM, configure its settings (like storage, CPU, and RAM), and finally, select the ISO image to boot from, and then start the installation process==. 

1. **ISO Image :** 
   Obtain the ISO image for the operating system you want to install on the VM by either Downloading or using ISO URL to download directly to the proximox instance . 
   
   This can be done by uploading downloaded ISO image or using Download URL

	  *i)  [OPT1] Uploading the ISO Image:*
		- **Access Proxmox Web Interface:** Log into the Proxmox VE web interface. 
		- **Navigate to Storage:** Go to the ***Datacenter*** section, ***select your node***, and then click on ***local*** or the storage where you want to store the ISO. 
		- **Upload ISO:** Click on ***ISO Images*** and then select ***Upload*** to upload the ISO image. 
   ![Pasted image 20250403205112](images/pasted-image-20250403205112.png)

	ii)  [OPT2] Using ISO URL
	 - **Access Proxmox Web Interface:** Log into the Proxmox VE web interface. 
     - **Navigate to Storage:** Go to the ***Datacenter*** section, ***select your node***, and then click on ***local*** or the storage where you want to store the ISO. 
     - **Enter ISO URL:** Click on ***ISO Images*** and then select ***Upload*** to upload the ISO image. 
     - **Enter  ISO URL:** Click on ***ISO Images*** and then select ***Download from URL*** to Download the ISO image. 
      ![Pasted image 20250403224717](images/pasted-image-20250403224717.png)
 2. **Creating the Virtual Machine:**

- **Click "Create VM":**
    
    Click the "Create VM" button at the top of the Proxmox VE web interface. 
    
- **Configure General Settings:**
    
    - **VM ID:** Assign a unique ID to the VM. 
    - **Name:** Give the VM a descriptive name. 
    - **Node:** Select the Proxmox node where you want the VM to reside. 
    
- **Configure OS Settings:**
    
    - **OS Tab:** Select the "OS" tab. 
    - **ISO Image:** Select the uploaded ISO image from the dropdown. 
    - **OS Type:** Choose the operating system type (e.g., Linux, Windows). 
    
- **Configure System Settings:**
    
    - **System Tab:** Select the "System" tab. 
    - **CPU:** Allocate the number of CPU cores to the VM. 
    - **Memory:** Allocate the amount of RAM to the VM. 
    
- **Configure Storage Settings:**
    
    - **Storage Tab:** Select the "Storage" tab. 
    - **Hard Disk:** Allocate storage space for the VM. 
    
- **Configure Network Settings:**
    
    - **Network Tab:** Select the "Network" tab. 
    - **Network Configuration:** Configure the VM's network settings (IP address, gateway, etc.). 
    
- **Review and Finish:**
    
    - **Review Settings:** Review all the settings and ensure they are correct. 
    - **Click "Finish":** Click the "Finish" button to create the VM. 
    

4. Starting the VM and Installing the OS:

- **Start VM:** Select the newly created VM and click "Start".
- **Boot from ISO:** The VM should now boot from the selected ISO image, allowing you to install the operating system.
- **Follow OS Installation:** Follow the on-screen instructions to install the operating system on the VM.

### boot an existing Proxmox virtual machine (VM) from an ISO image
In Some Use cases you might need to access VM from a boot Device
To boot an existing Proxmox virtual machine (VM) from an ISO image, you need to first upload the ISO to Proxmox storage, then configure the VM's hardware settings to boot from the CD/DVD drive, which should point to the uploaded ISO.

Here's a step-by-step guide:

1. Upload the ISO Image:

- **Navigate to Storage:** In the Proxmox web interface, go to your Datacenter -> Storage.
- **Locate ISO Storage:** Identify the storage location where you want to store your ISO images (e.g., "local" or a network share).
- **Upload the ISO:** Click on "Upload" and select the ISO file from your local machine. 

2. Configure the VM:

- **Locate the VM:** In the Proxmox web interface, go to your Datacenter -> Node -> VMs. 
- **Edit VM Settings:** Right-click the VM and select "Edit". 
- **Hardware Tab:** Click on the "Hardware" tab. 
- **Add CD/DVD Drive:** Add a CD/DVD drive by clicking on "Add" and selecting "CD/DVD-ROM". 
- **Select ISO:** Click on the CD/DVD drive and select the storage where you uploaded the ISO. 
- **Choose ISO File:** Select the ISO image you uploaded. 
- **Options Tab:** Click on the "Options" tab. 
- **Boot Order:** Set the boot order to boot from the CD/DVD drive. 
- **Save Changes:** Click "OK" to save the changes. 

3. Start the VM:

- **Start VM:** Right-click the VM and select "Start". 

Additional Tips:

- **Verify Boot Order:**
    
    Ensure the CD/DVD drive is listed as the first boot device in the boot order. 
    
- **Troubleshooting:**
    
    If the VM fails to boot from the ISO, check the boot order, the ISO file path, and the VM's hardware settings. 
    
- **Network Share:**
    
    You can also use a network share for storing ISO images, which can be added in the Datacenter -> Storage panel.

## Proximox Remote Access with Tailscale
https://www.youtube.com/watch?v=VlHfc2bGucM&ab_channel=Jeff%27sComputerService

Step 1: Download Tailscale Linux  Installer
https://tailscale.com/download
![Pasted image 20250413233108](images/pasted-image-20250413233108.png)
Step 2: Copy Tailscale Install command on proxmox shell
![Pasted image 20250413233347](images/pasted-image-20250413233347.png)
Step 3: Execute command
![Pasted image 20250413233611](images/pasted-image-20250413233611.png)
Step 4: Initiate Tailscale with indicated command after installation
`tailscale up`
*(screenshot removed: it showed account or credential details)*

Step 5: Copy generated URL to browser to continue setup
Sign in/Up to tailscale

Step 6: Connect Your Device after sign In/Up
*(screenshot removed: it showed account or credential details)*

Step 7: Access Console: https://login.tailscale.com/admin/machines
*(screenshot removed: it showed account or credential details)*
Step 8: On a remote Machine with Tailscale installed and running, connect with provided IP not forgetting to append the port 8006
