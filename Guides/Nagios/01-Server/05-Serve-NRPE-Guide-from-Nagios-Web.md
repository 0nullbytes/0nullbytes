
```
sudo cp /usr/local/nagios/etc/objects/MONITORING/nrpe_monitoring_guide.html /usr/local/nagios/share/
```

Open Nagios Apache Config
```
vim /etc/apache2/sites-enabled/nagios.conf
```

Add This Block at the Bottom:
```
Alias /guide /usr/local/nagios/share/nrpe_monitoring_guide.html

<Directory "/usr/local/nagios/share">
    Require all granted
</Directory>
```

Reload Apache;
```
sudo systemctl reload apache2
```
