This guide covers the steps taken to configure and monitor basic system checks via NRPE on both Windows and Linux systems.

### Nagios Server Side

Nagios server is configured to pick up .cfg configurations on:

`/usr/local/nagios/etc/objects/MONITORING`

- Hosts Configuration File: /usr/local/nagios/etc/objects/MONITORING/host-hostgroups.cfg
    
- Linux System Checks Configuration File: /usr/local/nagios/etc/objects/MONITORING/linux-system-checks.cfg
    

Monitored Services

i) Boot Disk Usage /boot

ii) CPU Load Avarage

iii) Logged in Users

iv) Memory RAM Usage

v) Root Disk Usage

vi) Running Procs

viii) SSH

ix) Zombie Processes

The above services are designed to be monitored on hosts defined in hostgroups Linux-Nodes

- Windows System Checks Configuration File: /usr/local/nagios/etc/objects/MONITORING/windows-system-checks.cfg
    

## Client Side NRPE Plugin Installation and Configuration

### [01] RHEL Linux Nodes Monitoring with NRPE

#### NRPE Server Installation on RHEL systems

1. Install prerequisites
    

`dnf install openssl openssl-devel gcc make git wget bc -y`

2. Download the latest version of the Nagios plug-ins. Then, make and install them.
    

`wget https://nagios-plugins.org/download/nagios-plugins-2.4.11.tar.gz tar zxf nagios-plugins-* cd nagios-plugins-2.4.11 ./configure make make install`

3. Download, make and install Nagios NRPE server:
    

`cd ~ wget https://github.com/NagiosEnterprises/nrpe/releases/download/nrpe-4.1.3/nrpe-4.1.3.tar.gz tar xvfz nrpe-* cd nrpe-4.1.3 ./configure  make all  make install-groups-users  make install  make install-config  make install-init`

4. Validate nrpe service definition in /etc/services
    

`grep nrpe /etc/services` 

- If not avilable add the below entry to /etc/services:
    

`nrpe            5666/tcp                        # Nagios Remote Plugin Executor`

5. Edit _nrpe_ systemd file to prevent SSL connections
    

`sudo sed -i '/^ExecStart=/ s|$| -n|' /usr/lib/systemd/system/nrpe.service sudo systemctl daemon-reload`

6. Enable and start _nrpe_ once done with the configurations
    

`systemctl enable --now nrpe`

7. Check nrpe status to ensure its running correctly
    

`systemctl status nrpe`

8. If a Firewall is running on Client Hosts, allow connection to TCP port 5666 from nagios server to the host
    

#### NRPE Configuration on RHEL Systems

1. Back up the default config:
    

`mv /usr/local/nagios/etc/nrpe.cfg{,-orig}`

2. Create a new config file with custom checks:
    

`sudo tee /usr/local/nagios/etc/nrpe.cfg > /dev/null << 'EOL' log_facility=daemon debug=0 pid_file=/usr/local/nagios/var/nrpe.pid server_port=5666 nrpe_user=nagios nrpe_group=nagios # Allow Nagios server IPs (edit as needed) allowed_hosts=127.0.0.1,10.0.125.201 dont_blame_nrpe=1 allow_bash_command_substitution=0 command_timeout=60 connection_timeout=300 # Common NRPE Plugin Commands command[check_root_disk]=/usr/local/nagios/libexec/check_disk -w 20% -c 10% -p / command[check_boot_disk]=/usr/local/nagios/libexec/check_disk -w 20% -c 10% -p /boot command[check_users]=/usr/local/nagios/libexec/check_users -w 3 -c 5 command[check_load]=/usr/local/nagios/libexec/check_load -w LW,LW,LW -c LC,LC,LC command[check_procs]=/usr/local/nagios/libexec/check_procs -w 250 -c 400 command[check_zombie_procs]=/usr/local/nagios/libexec/check_procs -w 5 -c 10 -s 7 #command[check_swap]=/usr/local/nagios/libexec/check_swap -w 20% -c 10% command[check_mem]=/usr/local/nagios/libexec/check_mem 15 10 EOL`

3. Configure CPU Load values by running the following commands:
    

`# Get the number of processor cores nproc=$(nproc) # Calculate the thresholds w=$(echo "scale=2; 70 * $nproc / 100" | bc) c=$(echo "scale=2; 80 * $nproc / 100" | bc)  # Remove trailing zeros (if any) w=$(echo $w | awk '{printf "%g", $1}') c=$(echo $c | awk '{printf "%g", $1}') sudo sed -i "s/LW/$w/g;s/LC/$c/g" /usr/local/nagios/etc/nrpe.cfg`

4. check_mem plugin is not included. To install it:
    

`sudo vim /usr/local/nagios/libexec/check_mem`

- Paste the following content:
    

`#!/bin/bash # Plugin to check free RAM warn=$1 crit=$2 if [ ! "$1" ] || [ ! "$2" ]; then     echo "Usage: check_ram [warn] [crit]"     echo "Example: check_ram 20 10"     echo "Unknown: using default (warn=20, crit=10)"     warn=20     crit=10 fi full=$(free | awk '/Mem:/ {print $2}') free=$(free | awk '/Mem:/ {print $7}') percent_free=$(( (free * 100) / full )) if [ "$warn" -le "$crit" ]; then     echo "Unknown: [warn] must be greater than [crit]"     exit 3 fi if [ "$percent_free" -le "$crit" ]; then     echo "Critical: $percent_free% free memory"     exit 2 elif [ "$percent_free" -le "$warn" ]; then     echo "Warning: $percent_free% free memory"     exit 1 else     echo "OK: $percent_free% free memory"     exit 0 fi`

- Make it executable:
    

`sudo chmod +x /usr/local/nagios/libexec/check_mem`

5. Restart nrpe to effect configs
    

`systemctl restart nrpe`

6. Test nrpe connection from nagios server by running below command on the nagios server
    

`/usr/lib/nagios/plugins/check_nrpe -n -H  10.0.125.102`

- Expected Output is NRPE version running on the RHEL server
    

`NRPE v4.1.3`

6. On _nagios_ Server,
    

i) Define the Host to be monitored:

`vim /usr/local/nagios/etc/objects/MONITORING/host-hostgroups.cfg`

`define host{         use                     monitored-host-ping         host_name               RHEL9_Server         hostgroups              Linux-Nodes         alias                   Linux HOST         address                 10.0.125.102         }`

Adding the host to hostgroups Linux-Nodes on definition allows monitoring of system checks (RAM usage, Root Disk Usage, Boot Disk Usage, CPU Load)

ii) Validate/add Services Definition on _Nagios Core Server_:

`vim /usr/local/nagios/etc/objects/MONITORING/linux-system-checks.cfg`

iii) after updating/defining services check for any Errors

`/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg`

iv) If no errors, restart nagios service to effect monitoring

`systemctl restart nagios`

v) Validate Monitoring on _Nagios Core_ GUI;

on _**Nagios UI**_ → Navigate to _**Services**_ on the left navigation panel under _**Current Status**_

### [02] Debian Systems Monitoring with NRPE

#### NRPE Installation on Debian systems

 1. Install the nagios-nrpe-server package

`sudo apt install nagios-nrpe-server bc -y`

##### NRPE Configuration on Debian Systems

2. Backup the default config and create a new one:
    

`sudo cp /etc/nagios/nrpe.cfg{,.old}`

3. Now add your custom configuration:
    

`sudo tee /etc/nagios/nrpe.cfg > /dev/null << 'EOL' log_facility=daemon pid_file=/var/run/nagios/nrpe.pid server_port=5666 nrpe_user=nagios nrpe_group=nagios # Replace with your Nagios server IP allowed_hosts=127.0.0.1,10.0.125.201 dont_blame_nrpe=1 allow_bash_command_substitution=0 debug=0 command_timeout=60 connection_timeout=300 # ----- Custom Plugin Commands ----- command[check_root_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p / command[check_boot_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /boot command[check_users]=/usr/lib/nagios/plugins/check_users -w 5 -c 10 command[check_load]=/usr/lib/nagios/plugins/check_load  -w LW,LW,LW -c LC,LC,LC command[check_procs]=/usr/lib/nagios/plugins/check_procs -w 400 -c 500 command[check_zombie_procs]=/usr/lib/nagios/plugins/check_procs -w 5 -c 10 -s 7 #command[check_swap]=/usr/lib/nagios/plugins/check_swap -w 50 -c 30 command[check_mem]=/usr/lib/nagios/plugins/check_mem 15 10 include=/etc/nagios/nrpe_local.cfg include_dir=/etc/nagios/nrpe.d/ EOL`

3. Configure CPU Load values by running the following commands:
    

`# Get the number of processor cores nproc=$(nproc) # Calculate the thresholds w=$(echo "scale=2; 70 * $nproc / 100" | bc) c=$(echo "scale=2; 80 * $nproc / 100" | bc)  # Remove trailing zeros (if any) w=$(echo $w | awk '{printf "%g", $1}') c=$(echo $c | awk '{printf "%g", $1}') sudo sed -i "s/LW/$w/g;s/LC/$c/g" /etc/nagios/nrpe.cfg`

4. check_mem plugin is not included. To install it;
    

`sudo vim /usr/lib/nagios/plugins/check_mem`

- Paste the following content:
    

`#!/bin/bash # Plugin to check free RAM warn=$1 crit=$2 if [ ! "$1" ] || [ ! "$2" ]; then     echo "Usage: check_ram [warn] [crit]"     echo "Example: check_ram 20 10"     echo "Unknown: using default (warn=20, crit=10)"     warn=20     crit=10 fi full=$(free | awk '/Mem:/ {print $2}') free=$(free | awk '/Mem:/ {print $7}') percent_free=$(( (free * 100) / full )) if [ "$warn" -le "$crit" ]; then     echo "Unknown: [warn] must be greater than [crit]"     exit 3 fi if [ "$percent_free" -le "$crit" ]; then     echo "Critical: $percent_free% free memory"     exit 2 elif [ "$percent_free" -le "$warn" ]; then     echo "Warning: $percent_free% free memory"     exit 1 else     echo "OK: $percent_free% free memory"     exit 0 fi`

- Make it executable:
    

`sudo chmod +x /usr/lib/nagios/plugins/check_mem`

5. Update systemd & Start NRPE
    

`sudo sed -i '/^ExecStart=/ s|$| -n|' /lib/systemd/system/nagios-nrpe-server.service`

- Reload and start the service:
    

`sudo systemctl daemon-reload sudo systemctl enable --now nagios-nrpe-server.service sudo systemctl status nagios-nrpe-server`

6. If Firewall is running on Client Hosts, allow connection to port 5666 from nagios server
    
7. Test nrpe connection from nagios server by running below command on nagios server
    

`/usr/lib/nagios/plugins/check_nrpe -n -H  10.0.125.101`

- Expected Output is NRPE version running on the RHEL server
    

`NRPE v4.1.0`

6. On _nagios_ Server,
    

i) define the Host to be monitored:

`vim /usr/local/nagios/etc/objects/MONITORING/host-hostgroups.cfg`

`define host{         use                     monitored-host-ping         host_name               Debian12_Server         hostgroups              Linux-Nodes         alias                   Debian 12 Server         address                 10.0.125.101         }`

Adding the host to hostgroups Linux-Nodes on definition allows monitoring of system checks (RAM usage, Root Disk Usage, Boot Disk Usage, CPU Load)

ii) Validate/add Services Definition on _Nagios Core Server_:

`vim /usr/local/nagios/etc/objects/MONITORING/linux-system-checks.cfg`

iii) after updating/defining hosts/services check for any nagios Errors

`/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg`

iv) If no errors, restart nagios service to effect monitoring

`systemctl restart nagios`

v) Validate Monitoring on _Nagios Core_ GUI;

on _**Nagios UI**_ → Navigate to _**Services**_ on the left navigation panel under _**Current Status**_

### [03] Windows Nodes Monitoring with NSClient

#### NSClient Installation

1. Download [NSClient](https://github.com/mickem/nscp/releases): [https://github.com/mickem/nscp/releases](https://github.com/mickem/nscp/releases)
    
2. Run the Installer by double clicking the installer
    
    1. Accept the default options by clicking **Next** until where you are prompted to choose the setup type.  
        
    2. Select **Typical** installation setup type
        
    3. This takes you to agent configuration window as shown in the screenshot below;
        

- _Set Allowed Nagios servers IPs;_ 127.0.0.1,10.0.125.201
    
- Set password(**<YOUR_PASSWORD>**)
    
- Under modules uncheck **(check_nrpe)** option and select **(check_nt)** option_
    
- Uncheck option to **Enable Web Server**
    

> _If you dont get the **NSCLient++ Configuration** Window and get a prompt to **Install** instead, select **Back** to get the configuration window_

d. Select **Install** -> **Finish** to complete the installation

> _NSClient service (nscp) will automatically run after installation and set firewall rule to allow its access._  
> _nscp service listens on port 12489._

#### NSClient Configuration

1. Open the NSClient configuration file, C:\\Program Files\\NSClient++\\nsclient.ini, with Notepad and enable Disk space as well as System check that are disabled by default;
    

`; in flight - TODO [/modules] ; Undocumented key CheckNSCP = disabled ; Undocumented key NSClientServer = enabled ; Undocumented key WEBServer = disabled ; Undocumented key CheckEventLog = disabled ; Undocumented key CheckHelpers = disabled ; Undocumented key CheckDisk = enabled ; Undocumented key CheckSystem = enabled ; Undocumented key CheckExternalScripts = disabled ; in flight - TODO [/settings/default] ; Undocumented key allowed hosts = 127.0.0.1,10.0.125.201 ; Undocumented key password = <YOUR_PASSWORD>`

2. Restart _NSCClient++_ service

a)Launch Services Windows Application → select _**NSClient++ Monitoring Agent**_

3. On _nagios_ Server,
    
    i) define the Host to be monitored:
    
    `vim /usr/local/nagios/etc/objects/MONITORING/host-hostgroups.cfg`
    
    `define host{         use                     monitored-host-ping         host_name               Windows Host         hostgroups              Windows-Systems         alias                   Windows Host         address                 10.0.125.103         }`
    

Adding the host to hostgroups Windows-Systems on definition allows monitoring of system checks (RAM usage, Disk Usage, CPU Load)

4. Allow ping on Windows node
    

_to allow ping run command below on an elevated powershell_

`netsh advfirewall firewall add rule name="Allow Ping" dir=in action=allow protocol=icmpv4:8,any remoteip=any`

5. Validate Services Definition on _Nagios Core Server_:
    

`/usr/local/nagios/etc/objects/MONITORING/windows-system-checks.cfg`

- on _Nagios Core Server_ after updating/defining host/services check nagios config for any Errors
    

`/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg`

- If no errors, restart nagios service to effect monitoring
    

`systemctl restart nagios`

6. Validate Monitoring on _nagios_ GUI;
