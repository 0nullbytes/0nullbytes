
```
########################## Host Groups Definations Examples #####################################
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

################### HOSTS Definations Example###############################################3
# Linux Host
define host{
        use                     monitored-host-ping
        host_name               LNX-HOST
        #hostgroups              Linux-Nodes ; Optional Config. Can also be customed to additional refined groups
        alias                   Linux HOST
        address                 10.0.125.125
        }
# Windows Host
define host{
        use                     monitored-host-ping
        host_name               WIN-SVR-2019-HOST
        hostgroups              Windows-Systems ; Optional Config. Can also be customed to additional refined groups
        alias                   WINDOWS HOST
        address                 10.0.125.130
        }
# Linux Host
define host{
        use                     monitored-host-ping
        host_name               Debian12Server
        hostgroups              Linux-Nodes
        alias                   Debian 12 Server
        address                 10.0.125.128
        }
define host{
        use                     monitored-host-ping
        host_name               RHEL9Server
        hostgroups              Linux-Nodes
        alias                   RHEL 9.5 Server
        address                 10.0.125.128
        }
```
