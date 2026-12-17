Update the server
```
apt update && apt -y dist-upgrade
```

**STEP 1:** Run System Updates and Install required build tools and development Libraries for Nagios setup
```
apt update 
apt install autoconf gcc libc6 make wget unzip apache2 php libapache2-mod-php libgd-dev libssl-dev -y
```


**STEP 2:** Download the Nagios source Code
```
mkdir nagios cd nagios wget https://assets.nagios.com/downloads/nagioscore/releases/nagios-4.5.0.tar.gz
```


**STEP 3:** Extract Nagios Source Code
```
tar xzf nagios-4.5.0.tar.gz
```


**STEP 4:** Compile and Install Nagios to use Apache Web Server
```
cd nagios-4.5.0
./configure --with-httpd-conf=/etc/apache2/sites-enabled
```
Output
```
Creating sample config files in sample-config/ ...


*** Configuration summary for nagios 4.5.0 2023-11-14 ***:

 General Options:
 -------------------------
        Nagios executable:  nagios
        Nagios user/group:  nagios,nagios
       Command user/group:  nagios,nagios
             Event Broker:  yes
        Install ${prefix}:  /usr/local/nagios
    Install ${includedir}:  /usr/local/nagios/include/nagios
                Lock file:  /run/nagios.lock
   Check result directory:  /usr/local/nagios/var/spool/checkresults
           Init directory:  /lib/systemd/system
  Apache conf.d directory:  /etc/apache2/sites-enabled
             Mail program:  /bin/mail
                  Host OS:  linux-gnu
          IOBroker Method:  epoll

 Web Interface Options:
 ------------------------
                 HTML URL:  http://localhost/nagios/
                  CGI URL:  http://localhost/nagios/cgi-bin/
 Traceroute (used by WAP):  


Review the options above for accuracy.  If they look okay,
type 'make all' to compile the main program and CGIs.

```

Compile Nagios program and CGIs
```
make all
```

Create Nagios user and group. Add the user to the Apache web server group.
```
make install-groups-users 
usermod -aG nagios www-data
```
Install Nagios main program, CGIs, and HTML files.
```
make install
```
Install Nagios startup scripts;
```
make install-init
```
Initialize the init scripts;
```
make install-daemoninit
```

Install and configure permissions on the directory for holding the Nagios external command file.
```
make install-commandmode
```
Install Nagios sample configuration files in `/usr/local/nagios/etc`.
```
make install-config
```
Install Apache configuration file for the Nagios web interface
```
make install-webconf
```
Enable Apache rewrite and CGI modules;
```
a2enmod rewrite cgi
```
Configure Nagios Web Interface basic authentication.
```
htpasswd -c /usr/local/nagios/etc/htpasswd.users labadmin
```
> ***Password: <YOUR_PASSWORD>***

make `labadmin` the superuser
```
sed -i 's/nagiosadmin/labadmin/g' /usr/local/nagios/etc/cgi.cfg
```
**STEP 5:** Restart Apache and start Nagios App
```
systemctl restart apache2
systemctl enable --now nagios
```
Access nagios UI om http://nagiosIP/nagios
![Pasted image 20250510203438](images/pasted-image-20250510203438.png)

**STEP 6:** Install Ubuntu Nagios Monitoring Plugins
```
apt install monitoring-plugins -y
```
The plugins will be installed at `/usr/lib/nagios/plugins`
Edit nagios Resources file to use plugins in the directory `/usr/lib/nagios/plugins`
```
vim /usr/local/nagios/etc/resource.cfg
```
![Pasted image 20250511161954](images/pasted-image-20250511161954.png)

**STEP 7** Install `nagios-nrpeplugin` for remote checks
```
apt install nagios-nrpe-plugin -y
```
The plugin executable is installed at `/usr/lib/nagios/plugins/check_nrpe`
