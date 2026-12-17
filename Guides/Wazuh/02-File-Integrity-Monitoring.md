You must specify the directories where the FIM module must monitor the creation, modification, and deletion of files or configure the specific files you need to monitor.

set the files and directories to monitor with the directories options. You can include multiple files and directories using comma-separated entries or adding entries on multiple lines. You can configure FIM directories using * and ? wildcards in the same way you would use them in a shell or Command Prompt (cmd) terminal. For example, C:\Users\*\Downloads.

Any time the FIM module runs a scan, it triggers alerts if it finds modified files and depending on the changed file attributes. You can view these alerts in the Wazuh dashboard.

Configure FIM on sensor01 
```
vim /var/ossec/etc/ossec.conf
```

Add the following within the `<syscheck>` block of the Wazuh agent `/var/ossec/etc/ossec.conf` configuration file to monitor the `/root/` directory
```
<directories realtime="yes">/root/</directories>

```

Restart Wazuh Agent
```
systemctl restart wazuh-agent
```

Validate Logs on Wazuh Agent FIM Events
![Pasted image 20250424200155](images/pasted-image-20250424200155.png)
