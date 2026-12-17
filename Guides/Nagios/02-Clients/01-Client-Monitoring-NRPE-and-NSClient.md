This guide provides a **step-by-step walkthrough** for configuring **Nagios client-side monitoring** on both **Linux** and **Windows** systems. It focuses on enabling **system and service-level checks** using the appropriate client tools:
- **NRPE** for Linux nodes
- **NSClient++** for Windows nodes
The **Nagios® Core™ server (Version 4.5.0)** is already provisioned and fully configured. Your task is to prepare each monitored client (host) so it can communicate with the Nagios server and report key system metrics.
## Directory to use for configuring Hosts monitoring:
Below Directory can be used for defining Hosts monitoring with `.cfg` files;
```
/usr/local/nagios/etc/objects/MONITORING
```

## Nagios Templates file:
Below file can be used to define *templates* to be used for *Nagios* Hosts and Services monitoring;
```
/usr/local/nagios/etc/objects/MONITORING/monitoring-template.cfg
```
>***Nagios templates** are reusable blocks of configuration used to **avoid repeating the same settings** across multiple hosts or services.*
>*A **template** is like a blueprint. It defines default values for hosts or services so you don’t have to rewrite the same options over and over.*

**Templates Explanation**
- ***monitored-host-ping*** -> Checks Hosts Aliveness using Ping. Nagios should be allowed 
						to ping Host being monitored
- ***monitored-service*** -> Services checks Template 
> *Above Templates have been defined and Explained on; `/usr/local/nagios/etc/objects/MONITORING/monitoring-template.cfg`*

More templates can be defined and customed as per Environment needs. After making any changes to *Nagios* config files check config file for errors and restart *nagios* if no errors to effect the changes;
```
/usr/local/nagios/etc/objects/MONITORING/host-hostgroups.cfg
systemctl restart nagios
```

## Hosts and Host group definition File:
```
/usr/local/nagios/etc/objects/MONITORING/host-hostgroups.cfg
```
To monitor  *Host(s) availability* add Hosts details to the above file. 
Example of monitoring **HOST1** with IP of **10.0.125.125**
```
define host{
        use                     monitored-host-ping
        host_name               HOST1
        alias                   HOST1
        address                 10.0.125.125
        }
```
>*This checks hosts Aliveness regardless of OS being Windows or Linux as long as PING from nagios server is allowed from the Host*
### Adding Hosts Group
Host Groups can be defined as follows;
```
vim /usr/local/nagios/etc/objects/MONITORING/host-hostgroups.cfg
```
Example of *Linux Nodes* and *Windows Systems* group definition
```
##### -> Linux Nodes 
define hostgroup {
    hostgroup_name     Linux-Nodes
    alias              Linux Nodes
}
#### -> Windows Systems
define hostgroup{
        hostgroup_name          Windows-Systems
        alias                   Windows Systems
        }
```
Example of Defining a Host and adding to a group e.g. *LNX-HOST*
```
define host{
        use                     monitored-host-ping
        host_name               LNX-HOST
        hostgroups              Linux-Nodes
        alias                   Linux HOST
        address                 10.0.125.125
        }
```
After adding hosts its good practice to check *nagios* configuration file for errors;
```
/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```
Restart *nagios* to effect changes
```
systemctl restart nagios
```

## System Resources Services Monitoring :
After you've configured host availability (aliveness) checks, the next step is to **add service checks** — these monitor the health of specific **system services or applications** running on your Linux or Windows nodes.
Below are example service check files that can be used for *Linux* and *Windows* Monitoring:
- **Linux Nodes:** `/usr/local/nagios/etc/objects/MONITORING/linux-system-checks.cfg`
- **Windows Nodes:** `/usr/local/nagios/etc/objects/MONITORING/windows-system-checks.cfg`
Nagios uses **plugins** to perform checks — small scripts or binaries that run on the Nagios server or the monitored host. Common plugin examples include:
- `check_http`
- `check_disk`
- `check_cpu`
- `check_nrpe` (for remote checks)
Nagios Monitoring plugins have been installed at `/usr/lib/nagios/plugins`
## Remote Monitoring with `nagios-nrpe-plugin`
NRPE allows execution of local checks on remote hosts.  The`nrpe-plugin` is installed on Server and Client side.
### Nagios Server Side 
Plugin can be installed on the server 
```
apt install nagios-nrpe-plugin nagios-plugins -y
```
Plugin executable path is located at: `/usr/lib/nagios/plugins/check_nrpe`

This can be used with *nagios* command definition for remote checks.
1. Linux sample service File for common system checks has been defined on;
```
/usr/local/nagios/etc/objects/MONITORING/linux-system-checks.cfg
```
>*Above File has both commands and service definitions*

2. Windows sample service File for common system checks has been defined on;
```
/usr/local/nagios/etc/objects/MONITORING/windows-system-checks.cfg
```
>>*Above File has both commands and service definitions*

>**Important Note:**  
The **command names defined in the NRPE configuration on the client** (e.g., `check_root_disk`) **must exactly match** the names used in the **Nagios service definitions on the server**.
> This ensures that when the Nagios server calls a command like `check_nrpe!check_root_disk`, the NRPE daemon on the client knows which plugin to execute.

e.g. for service **ROOT DISK USAGE **
Definition on server
```
### ROOT DISK USAGE ###
define service{
        use                     monitored-service
        hostgroup_name          Linux-Nodes
        #host_name               ;uncomment to include individual hosts coma separated e.g. host1,host2,host3. To exclude a host append ! to the hostname e.g !host2 
        service_description     Root Disk Usage
        check_command           check_nrpe_nossl!check_root_disk
        }
```
On Client NRPE file command definition should be `check_root_disk`
```
# on RHEL
command[check_root_disk]=/usr/local/nagios/libexec/check_disk -w 20% -c 10% -p /
# on Debian
command[check_root_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /
```
> *NRPE Client Configurations are covered on Below sections*

### Client Side NRPE Plugin Installation and Configuration
#### [01] RHEL Linux Nodes Monitoring with NRPE
##### NRPE Server Installation on RHEL systems
Install prerequisites
```
dnf install openssl openssl-devel gcc make git wget -y
```
NRPE installation requires a Nagios user. So create the `nagios` user first.
```
useradd nagios
passwd nagios
```
>use **<YOUR_PASSWORD>*** as password

Download the latest version of the Nagios plug-ins. Then, make and install them.
```
wget https://nagios-plugins.org/download/nagios-plugins-2.4.11.tar.gz
tar zxf nagios-plugins-*
cd nagios-plugins-2.4.11
./configure
make
make install
```
NRPE uses `xinetd` for communication. Install it before installing the NRPE module;
```
dnf install xinetd -y
```
Download, Make and Install nagios NRPE server
```
cd ~
wget https://github.com/NagiosEnterprises/nrpe/releases/download/nrpe-4.1.3/nrpe-4.1.3.tar.gz
tar xvfz nrpe-*
cd nrpe-4.1.3
./configure
 make all
 make install-groups-users
 make install
  make install-config
```
Validate nrpe service defination in `/etc/services`
![Pasted image 20250511215246](images/pasted-image-20250511215246.png)
Enable and start NRPE
```
systemctl enable --now nrpe
```
check status to ensure its running correctly
```
systemctl status nrpe
```
![Pasted image 20250511222133](images/pasted-image-20250511222133.png)
##### NRPE Configuration on RHEL Systems
Add Nagios Core Server IP address to `nrpe.cfg` config file;
Back up the default config:
```
mv /usr/local/nagios/etc/nrpe.cfg{,-orig}
```
Create a new config file with custom checks:
```
sudo tee /usr/local/nagios/etc/nrpe.cfg > /dev/null << 'EOL'
log_facility=daemon
debug=0
pid_file=/usr/local/nagios/var/nrpe.pid
server_port=5666
nrpe_user=nagios
nrpe_group=nagios

# Allow Nagios server IPs (edit as needed)
allowed_hosts=127.0.0.1,10.0.125.100

dont_blame_nrpe=1
allow_bash_command_substitution=0
command_timeout=60
connection_timeout=300

# Common NRPE Plugin Commands
command[check_root_disk]=/usr/local/nagios/libexec/check_disk -w 20% -c 10% -p /
command[check_disk_boot]=/usr/local/nagios/libexec/check_disk -w 20% -c 10% -p /boot
command[check_users]=/usr/local/nagios/libexec/check_users -w 3 -c 5
command[check_load]=/usr/local/nagios/libexec/check_load -w 5.0,4.0,3.0 -c 10.0,6.0,4.0
command[check_procs]=/usr/local/nagios/libexec/check_procs -w 250 -c 400
command[check_zombie_procs]=/usr/local/nagios/libexec/check_procs -w 5 -c 10 -s 7
#command[check_swap]=/usr/local/nagios/libexec/check_swap -w 20% -c 10%
command[check_mem]=/usr/local/nagios/libexec/check_mem 15 10
EOL
```
`check_mem` plugin is not included. To install it;
```
sudo vim /usr/local/nagios/libexec/check_mem
```
Paste the following content:
```
#!/bin/bash
# Plugin to check free RAM
warn=$1
crit=$2

if [ ! "$1" ] || [ ! "$2" ]; then
    echo "Usage: check_ram [warn] [crit]"
    echo "Example: check_ram 20 10"
    echo "Unknown: using default (warn=20, crit=10)"
    warn=20
    crit=10
fi

full=$(free | awk '/Mem:/ {print $2}')
free=$(free | awk '/Mem:/ {print $7}')
percent_free=$(( (free * 100) / full ))

if [ "$warn" -le "$crit" ]; then
    echo "Unknown: [warn] must be greater than [crit]"
    exit 3
fi

if [ "$percent_free" -le "$crit" ]; then
    echo "Critical: $percent_free% free memory"
    exit 2
elif [ "$percent_free" -le "$warn" ]; then
    echo "Warning: $percent_free% free memory"
    exit 1
else
    echo "OK: $percent_free% free memory"
    exit 0
fi
```
Make it executable:
```
sudo chmod +x /usr/local/nagios/libexec/check_mem
```

Each `check_*` command allows you to define **when to trigger warnings or critical alerts**:
Below is a sample explanation;

| Plugin               | Example                   | Description                                       |
| -------------------- | ------------------------- | ------------------------------------------------- |
| `check_disk`         | `-w 20% -c 10%`           | Warn if less than 20% free, critical if < 10%     |
| `check_load`         | `-w 20,15,10 -c 35,30,25` | Load average over 1/5/15 mins                     |
| `check_procs`        | `-w 400 -c 500`           | Warn/crit if too many processes running           |
| `check_zombie_procs` | `-w 5 -c 10 -s 7`         | Monitor zombie processes                          |
| `check_mem`          | `check_mem 15 10`         | Custom script: warn below 15%, critical below 10% |
|                      |                           |                                                   |
**CPU Load Calculation**
If you have **1 CPU core**:
- Load of **1.00** = fully utilized
- > 1.00 = processes waiting in line (CPU is overworked)
- <1.00 = CPU has idle time
If you have **4 CPU cores**:
- Load of **4.00** = fully utilized
- Load of **2.00** = 50% usage
- Load of **6.00** = overloaded (some processes are waiting)
Example for server with 4 CPUs the value would be `-w 3,2.7,2.5, -c 4,3.5,3`

Restart *nrpe* once done with configurations
```
systemctl restart nrpe
```
Check `nrpe` status to ensure its running correctly
```
systemctl status nrpe
```
![Pasted image 20250511232103](images/pasted-image-20250511232103.png)
If Firewall is running on Client Hosts, allow connection to port `5666` from nagios server
Validate/add Services Definition on *Nagios Core Server*: `/usr/local/nagios/etc/objects/MONITORING/linux-system-checks.cfg`

on  *Nagios Core Server* after updating/defining services check for any Errors
```
/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```
If no errors, restart nagios service to effect monitoring
```
systemctl restart nagios
```
Validate Monitoring on *Nagios Core* GUI;
![Pasted image 20250512120158](images/pasted-image-20250512120158.png)

#### [02] Debian Systems Monitoring with NRPE
##### NRPE Installation on Debian systems
 install the `nagios-nrpe-server` package 
```
 sudo apt install nagios-nrpe-server
```
##### NRPE Configuration on Debian Systems
Backup the default config and create a new one:
```
sudo cp /etc/nagios/nrpe.cfg{,.old}
```
Now add your custom configuration:
```
sudo tee /etc/nagios/nrpe.cfg > /dev/null << 'EOL'
log_facility=daemon
pid_file=/var/run/nagios/nrpe.pid
server_port=5666
nrpe_user=nagios
nrpe_group=nagios

# Replace with your Nagios server IP
allowed_hosts=127.0.0.1,10.0.125.100

dont_blame_nrpe=1
allow_bash_command_substitution=0
debug=0
command_timeout=60
connection_timeout=300

# ----- Custom Plugin Commands -----
command[check_root_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /
command[check_boot_disk]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /boot
command[check_users]=/usr/lib/nagios/plugins/check_users -w 5 -c 10
command[check_load]=/usr/lib/nagios/plugins/check_load -w 20,15,10 -c 35,30,25
command[check_procs]=/usr/lib/nagios/plugins/check_procs -w 400 -c 500
command[check_zombie_procs]=/usr/lib/nagios/plugins/check_procs -w 5 -c 10 -s 7
#command[check_swap]=/usr/lib/nagios/plugins/check_swap -w 50 -c 30
command[check_mem]=/usr/lib/nagios/plugins/check_mem 15 10

include=/etc/nagios/nrpe_local.cfg
include_dir=/etc/nagios/nrpe.d/
EOL
```
`check_mem` plugin is not included. To install it;
```
sudo vim /usr/lib/nagios/plugins/check_mem
```
Paste the following content:
```
#!/bin/bash
# Plugin to check free RAM
warn=$1
crit=$2

if [ ! "$1" ] || [ ! "$2" ]; then
    echo "Usage: check_ram [warn] [crit]"
    echo "Example: check_ram 20 10"
    echo "Unknown: using default (warn=20, crit=10)"
    warn=20
    crit=10
fi

full=$(free | awk '/Mem:/ {print $2}')
free=$(free | awk '/Mem:/ {print $7}')
percent_free=$(( (free * 100) / full ))

if [ "$warn" -le "$crit" ]; then
    echo "Unknown: [warn] must be greater than [crit]"
    exit 3
fi

if [ "$percent_free" -le "$crit" ]; then
    echo "Critical: $percent_free% free memory"
    exit 2
elif [ "$percent_free" -le "$warn" ]; then
    echo "Warning: $percent_free% free memory"
    exit 1
else
    echo "OK: $percent_free% free memory"
    exit 0
fi
```
Make it executable:
```
sudo chmod +x /usr/lib/nagios/plugins/check_mem
```

Each `check_*` command allows you to define **when to trigger warnings or critical alerts**:
Below is a sample explanation;

| Plugin               | Example                   | Description                                       |
| -------------------- | ------------------------- | ------------------------------------------------- |
| `check_disk`         | `-w 20% -c 10%`           | Warn if less than 20% free, critical if < 10%     |
| `check_load`         | `-w 20,15,10 -c 35,30,25` | Load average over 1/5/15 mins                     |
| `check_procs`        | `-w 400 -c 500`           | Warn/crit if too many processes running           |
| `check_zombie_procs` | `-w 5 -c 10 -s 7`         | Monitor zombie processes                          |
| `check_mem`          | `check_mem 15 10`         | Custom script: warn below 15%, critical below 10% |
|                      |                           |                                                   |
**CPU Load Calculation**
If you have **1 CPU core**:
- Load of **1.00** = fully utilized
- > 1.00 = processes waiting in line (CPU is overworked)
- <1.00 = CPU has idle time
If you have **4 CPU cores**:
- Load of **4.00** = fully utilized
- Load of **2.00** = 50% usage
- Load of **6.00** = overloaded (some processes are waiting)
Example for server with 4 CPUs the value would be `-w 3,2.7,2.5, -c 4,3.5,3`

Update systemd & Start NRPE
```
sudo sed -i 's/nrpe.cfg -f/nrpe.cfg -f -n/' /lib/systemd/system/nagios-nrpe-server.service
```
Reload and start the service:
```
sudo systemctl daemon-reload
sudo systemctl enable --now nagios-nrpe-server.service
sudo systemctl status nagios-nrpe-server
```

If Firewall is running on Client Hosts, allow connection to port `5666` from nagios server

Validate/add Services Definition on *Nagios Core Server*: `/usr/local/nagios/etc/objects/MONITORING/linux-system-checks.cfg`

on  *Nagios Core Server* after updating/defining services check for any Errors
```
/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```
If no errors, restart nagios service to effect monitoring
```
systemctl restart nagios
```
Validate Monitoring on *Nagios Core* GUI;
![Pasted image 20250512112353](images/pasted-image-20250512112353.png)
#### [03] Windows Nodes Monitoring with NSClient
##### NSClient Installation
1. Download [NSClient](https://github.com/mickem/nscp/releases)
2. Run the Installer
![Pasted image 20250512094010](images/pasted-image-20250512094010.png)
3. Accept the default options by clicking **Next** until where you are prompted to choose the setup type.
![Pasted image 20250512094101](images/pasted-image-20250512094101.png)
4. Select Typical installation setup type
![Pasted image 20250512094136](images/pasted-image-20250512094136.png)
5. This takes you to agent configuration window as shown in the screenshot below;  
- _Set Allowed Nagios servers IPs_  
- Set password(**<YOUR_PASSWORD>**) 
- Under modules uncheck **(check_nrpe)** option and select **(check_nt)** option_
- Uncheck option to **Enable Web Server**
*(screenshot removed: it showed account or credential details)*
>*If you dont get the Above Window and get a prompt to **Install** instead, select **Back** to get the configuration window*

6. Select **Install*** -> **Finish*** to complete installation
![Pasted image 20250512102820](images/pasted-image-20250512102820.png)

> _NSClient service (nscp) will automatically run after installation and set firewall rule to allow its access._  
    _nscp service listens on port 12489._

##### NSClient Configuration
Open the NSClient configuration file, `C:\Program Files\NSClient++\nsclient.ini`, with Notepad and enable `Disk space` as well as `System check` that are disabled by default;
```
; in flight - TODO
[/modules]

; Undocumented key
CheckNSCP = disabled

; Undocumented key
NSClientServer = enabled

; Undocumented key
WEBServer = disabled

; Undocumented key
CheckEventLog = disabled

; Undocumented key
CheckHelpers = disabled

; Undocumented key
CheckDisk = enabled

; Undocumented key
CheckSystem = enabled

; Undocumented key
CheckExternalScripts = disabled


; in flight - TODO
[/settings/default]

; Undocumented key
allowed hosts = 127.0.0.1,10.0.125.100

; Undocumented key
password = <YOUR_PASSWORD>
```

 
 Restart *NSCClient++* service
 ![Pasted image 20250512110049](images/pasted-image-20250512110049.png)
Validate Services Definition on *Nagios Core Server*: `/usr/local/nagios/etc/objects/MONITORING/windows-system-checks.cfg`

on  *Nagios Core Server* after updating/defining services check for any Errors
```
/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```
If no errors, restart nagios service to effect monitoring
```
systemctl restart nagios
```
Validate Monitoring on *nagios* GUI;
![Pasted image 20250512113455](images/pasted-image-20250512113455.png)
