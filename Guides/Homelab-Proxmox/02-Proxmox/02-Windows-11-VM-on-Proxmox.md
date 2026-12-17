Reference: https://youtu.be/2zqqzMDorMw?si=In8Nc5YxYgJO8oFX

## Step 1: Upload Windows 11 and VirtIO ISO to your ProxMox
Windows installation will require
1. Configured ProxMox
2. Windows ISO image
3. Windowa VirtIO Drivers: https://pve.proxmox.com/wiki/Windows_VirtIO_Drivers
		*This are drivers needed by Windows Machine to run on virtualized KVM environment*
		*Download Link: https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso*
This can be done by uploading downloaded ISO image or using Download URL
*i)  [OPT1] Uploading the ISO Image:*
- **Access Proxmox Web Interface:** Log into the Proxmox VE web interface. 
- **Navigate to Storage:** Go to the ***Datacenter*** section, ***select your node***, and then click on ***local*** or the storage where you want to store the ISO. 
- **Upload ISO:** Click on ***ISO Images*** and then **select**  file -> choose ***Upload*** to upload the ISO image(s). 
- Browse to location of the ISO image from 
![Pasted image 20250913192607](images/pasted-image-20250913192607.png)

ii) [OPT2] Using ISO URL
- **Access Proxmox Web Interface:** Log into the Proxmox VE web interface. 
- **Navigate to Storage:** Go to the ***Datacenter*** section, ***select your node***, and then click on ***local*** or the storage where you want to store the ISO. 
- **Enter Windows ISO URL:** Click on ***ISO Images*** and then select ***Download from URL*** to Download the ISO image. 


## Step 2: Creating the Virtual Machine
### Helpful Tips
- **Follow[ Proxmox Best Practices](https://pve.proxmox.com/wiki/Windows_11_guest_best_practices):** When creating a Windows 11 guest, refer to the official Proxmox recommendations for Windows VMs to ensure optimal performance and compatibility.
- **Use the Built-In Help Menu:** During VM creation, click the **Help** button in the Proxmox interface. This provides detailed explanations for each menu item (CPU, memory, disk, etc.) so you can make informed choices at each step.
- Toggle *Advanced* set up option

### Windows 11 VM Creation Process
- **Click "Create VM":**
    
    Click the "Create VM" button at the top of the Proxmox VE web interface. 
    
- **Configure General Settings:**
    
    - **Node:** Select the Proxmox node where you want the VM to reside. 
    - **VM ID:** Assign a unique ID to the VM. 
    - **Name:** Give the VM a descriptive name. 
    
- **Configure OS Settings:**
    
    - **OS Tab:** Select the "OS" tab. 
	    - Storage: 
	    - **ISO Image:** Select the uploaded Windows ISO image from the dropdown. 
	
    - **Guest OS Type:** Choose the operating system type *"Microsoft Windows"*
    - **Guest OS version:**  select *"Microsoft Windows 11/2022/2025"*
    - Check the Radio Button for *"Add additional drive for VirtIO drivers"*
	    - Upload the **ISO image** uploaded for *Windowa VirtIO Drivers*
    
- **Configure System Settings:**
    
    - **Graphics Card**: Select *Default*
    - **Machine Type**: select *Q35* Chipset
    - **Firmware; BIOS:** Leave Default selection, *OVMF (UEFI)*
    - **Firmware; EFI Storage**: Select location where VMs are stored (usually *local-lvm*)
    - **SCSI Controller:** Select your preffered controller; going with *VirtIO SCSI*
    - Enable **Qemu Agent**
    - Enable **Add TPM**: A requirment for windows 11 installation
    - Slect **TPM Storage:** choose storage location; *local-lvm*
    - **TPM Version:** select *v2.0*
    
    
- **Configure Disk Settings:**
    
    - **Storage Tab:** Select the "**Disk**" tab. 
    - **Hard Disk:** Allocate storage space for the VM. 
    - Leave rest of settings as default not unless you need custom configurations, e.g. for SSD emulation
	    - Check the option **Discard**
	    - and **SSD emulation**
    
- **Configure CPU Settings:**
	- Allocate number of **CPU Cores** and **CPU Cores** as per how your host available resources . recommended a minimum of 2 Cores
	- **CPU Type**: can work with default *x86-64-v2-AES* or go with *Host* to share host CPU instructions with VM
- **Configure Memory Settings**
	- **Memory:** Allocate the amount of RAM to the VM. 
- **Configure Network Settings:**
    
    - **Network Tab:** Select the "**Network**" tab. 
    - **Network Configuration:** Configure the VM's network settings (IP address, gateway, etc.).
	    - **Bridge**: Select your main network Bridge or VLAN if configured
	    - **Network Model:** Select network model as per your needs, default option *VirtIO (paravirtualized)* works well with Win11
    
- **Review and Finish:**
    
    - **Review Settings:** Review all the settings and ensure they are correct. 
    - **Click "Finish":** Click the "Finish" button to create the VM. 
    

4. Starting the VM and Installing the OS:

- **Start VM:** Select the newly created VM and click "Start".
- **Boot from ISO:** The VM should now boot from the selected ISO image, allowing you to install the operating system.
- **Follow OS Installation:** Follow the on-screen instructions to install the operating system on the VM.
- Key Pointers: 
	- Loading Disk Drivers
		Windows 11 by default will not be able to load Disk allocated. 
		i) To load the disk select **Load driver** option
		![Pasted image 20250913230114](images/pasted-image-20250913230114.png)
		ii) Select **Browse** option to select Windowa VirtIO Drivers uploaded earlier
		Select **CD Drive** (allocated the **virtio-win-x.x.xx** drivers) -> **amd64** -> **win11**
		![Pasted image 20250913230647](images/pasted-image-20250913230647.png)
		iii) The compatible Drivers will be selected by default, click **Next** to proceed with Installation
		![Pasted image 20250913230826](images/pasted-image-20250913230826.png)
		iv) after installation of the Windows VirtIO Drivers, allocated disk will now be available for installation
		![Pasted image 20250913231151](images/pasted-image-20250913231151.png)
	- Load Networking Drivers to be able to connect to internet
	  Additionally, 
		- select **Load Driver** 
		- **Browse** option to select Windowa VirtIO Drivers uploaded earlier
		- Select **CD Drive** (allocated the **virtio-win-x.x.xx** drivers) -> **NetKVM** -> **win11**-> **amd64**
	- Additionally select drivers you may need as per your VM configurations and proceed with installation
	- Post Installation Drivers
		- After installation and configuration of Windows VM
- Post installation
	- Run the Drivers ISO installer from the VirtIO Disk
	  ![Pasted image 20250922193558](images/pasted-image-20250922193558.png)
	- Follow through the Installer wizard to run the installations
	- Confirm on Device manager no missing Drivers, run windows updates and enjoy your VM!
