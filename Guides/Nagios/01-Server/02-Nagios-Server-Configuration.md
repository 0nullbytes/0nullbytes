## Configure Central Monitoring
Add MONITORING Directory For Monitoring

Add `MONITORING` folder to nagios cgi file to activate its configuration
```
mkdir /usr/local/nagios/etc/objects/MONITORING
```
Activate the Directory for monitoring

```
vim /usr/local/nagios/etc/nagios.cfg
```
add the below directive as illustrated
```
cfg_dir=/usr/local/nagios/etc/objects/MONITORING
```
![Pasted image 20250510202112](images/pasted-image-20250510202112.png)
### Nagios Monitoring Templates
Add a Template to define nagios configurations to use;
```
vim /usr/local/nagios/etc/objects/MONITORING/monitoring-template.cfg
````
#### Hosts Template
Add Below configs to the  file for host monitoring template for;
- Check Hosts Live with ping Command
- Monitoring HOST Template to use

```
###################################### Check Commands #################################################
define command {
    command_name    check-host-alive-ping
    command_line    $USER1$/check_ping -H $HOSTADDRESS$ -w 3000.0,80% -c 5000.0,100% -p 5
}
####################### Host Check Template Defination ###############################################
define host {
name                         monitored-host-ping
notifications_enabled        1
event_handler_enabled        1
flap_detection_enabled       1
process_perf_data            1
retain_status_information    1
retain_nonstatus_information 1
    check_command                check-host-alive-ping        ; Defined Command to check Host Availability using PING
    check_period                 24x7    ;Check Hosts Availability Round the Clock
    check_interval               5               ; Actively check the Host every 5 minutes
    max_check_attempts           10      ; Check each Host 10 times (max)
    notification_period          24x7    ; Notifications sent 24/7
    notification_interval        120     ; Resend notifications every 2 hours
    notification_options         d,u,r   ; Only send notifications for specific host states
    #contacts                    Contacts ; Contacts to be defined here
    register                     0       ; DON'T REGISTER THIS DEFINITION - ITS NOT A REAL HOST, JUST A TEMPLATE!
}
```
#### Service Template
Add Below configs to the file for service monitoring template for;
```
########################### Services Checks Templates #########################################
define service {
    name                            monitored-service         ; The 'name' of this service template
    active_checks_enabled           1                       ; Active service checks are enabled
    passive_checks_enabled          1                       ; Passive service checks are enabled/accepted
    parallelize_check               1                       ; Active service checks should be parallelized (disabling this can lead to major performance problems)
    obsess_over_service             1                       ; We should obsess over this service (if necessary)
    check_freshness                 0                       ; Default is to NOT check service 'freshness'
    notifications_enabled           1                       ; Service notifications are enabled
    event_handler_enabled           1                       ; Service event handler is enabled
    flap_detection_enabled          1                       ; Flap detection is enabled
    process_perf_data               1                       ; Process performance data
    retain_status_information       1                       ; Retain status information across program restarts
    retain_nonstatus_information    1                       ; Retain non-status information across program restarts
    is_volatile                     0                       ; The service is not volatile
    check_period                    24x7                    ; The service can be checked at any time of the day
    max_check_attempts              3                       ; Re-check the service up to 3 times in order to determine its final (hard) state
    check_interval                  5                       ; Check the service every 5 minutes under normal conditions
    retry_interval                  2                       ; Re-check the service every two minutes until a hard state can be determined
    #contact_groups                  admins                  ; Notifications get sent out to everyone in the 'admins' group
    notification_options            w,u,c,r                 ; Send notifications about warning, unknown, critical, and recovery events
    notification_interval           60                      ; Re-notify about service problems every hour
    notification_period             24x7                    ; Notifications can be sent out at any time
    register                        0                       ; DON'T REGISTER THIS DEFINITION - ITS NOT A REAL SERVICE, JUST A TEMPLATE!
}
```

Once done adding templates config, check nagios configs for any errors
```
/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```
If no errors are detected restart nagios
```
systemctl restart nagios
```

### Hosts Monitoring
Add Host Defination nagios cfg file
```
vim /usr/local/nagios/etc/objects/MONITORING/host-hostgroups.cfg
```
Add a Host to monitor *(using ping checks)*
Example of Host Definition
```
define host{
        use                     monitored-host-ping #template to use
        host_name               HOST1 #Hostname of host being monitored
        alias                   My Host 1 #A more descriptive name of the host
        address                 10.0.125.125 #monitored host IP address or FQDN
        }
```
>*Use the File to Define more hosts*

Once done adding hosts, check *nagios* configs for any errors

```
/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```

If no errors are detected restart nagios

```
systemctl restart nagios
```
validate host addition on UI
![Pasted image 20250510204832](images/pasted-image-20250510204832.png)
