# Wazuh Server
Wazuh is an open-source security platform that provides unified SIEM and XDR capabilities. It's designed to monitor, detect, and alert on security threats, and can be deployed on-premise or in the cloud. The core components work together to collect, analyze, and store security events:
## Installing Wazuh
Method Used ->  [Quick Start](https://documentation.wazuh.com/current/quickstart.html#installing-wazuh "Permalink to this headline")

>*Alternative in Detail Method*
>*General Guide to choose Method -> https://documentation.wazuh.com/current/installation-guide/index.html*
> *-> https://documentation.wazuh.com/current/installation-guide/wazuh-indexer/installation-assistant.html*
> *-> https://documentation.wazuh.com/current/installation-guide/wazuh-server/step-by-step.html#installing-the-wazuh-server-step-by-step*
> *Installing the Wazuh server using the assisted installation method*
> *-> https://documentation.wazuh.com/current/installation-guide/wazuh-server/installation-assistant.html*
> *-> indexer -> https://documentation.wazuh.com/current/installation-guide/wazuh-indexer/step-by-step.html*
> 

1. Download and run the Wazuh installation assistant.
```
$ curl -sO https://packages.wazuh.com/4.11/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
    
Once the assistant finishes the installation, the output shows the access credentials and a message that confirms that the installation was successful.
```
root@vm01ubnt24:~# curl -sO https://packages.wazuh.com/4.11/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
15/04/2025 21:18:19 INFO: Starting Wazuh installation assistant. Wazuh version: 4.11.2 (x86_64/AMD64)
15/04/2025 21:18:19 INFO: Verbose logging redirected to /var/log/wazuh-install.log
15/04/2025 21:18:31 INFO: Verifying that your system meets the recommended minimum hardware requirements.
15/04/2025 21:18:31 INFO: Wazuh web interface port will be 443.
15/04/2025 21:18:43 INFO: --- Dependencies ----
15/04/2025 21:18:43 INFO: Installing apt-transport-https.
15/04/2025 21:18:48 INFO: Installing debhelper.
15/04/2025 21:19:54 INFO: Wazuh repository added.
15/04/2025 21:19:54 INFO: --- Configuration files ---
15/04/2025 21:19:54 INFO: Generating configuration files.
15/04/2025 21:19:55 INFO: Generating the root certificate.
15/04/2025 21:19:55 INFO: Generating Admin certificates.
15/04/2025 21:19:55 INFO: Generating Wazuh indexer certificates.
15/04/2025 21:19:56 INFO: Generating Filebeat certificates.
15/04/2025 21:19:56 INFO: Generating Wazuh dashboard certificates.
15/04/2025 21:19:57 INFO: Created wazuh-install-files.tar. It contains the Wazuh cluster key, certificates, and passwords necessary for installation.
15/04/2025 21:19:58 INFO: --- Wazuh indexer ---
15/04/2025 21:19:58 INFO: Starting Wazuh indexer installation.
15/04/2025 21:28:14 INFO: Wazuh indexer installation finished.
15/04/2025 21:28:15 INFO: Wazuh indexer post-install configuration finished.
15/04/2025 21:28:15 INFO: Starting service wazuh-indexer.
15/04/2025 21:28:35 INFO: wazuh-indexer service started.
15/04/2025 21:28:35 INFO: Initializing Wazuh indexer cluster security settings.
15/04/2025 21:28:42 INFO: Wazuh indexer cluster security configuration initialized.
15/04/2025 21:28:42 INFO: Wazuh indexer cluster initialized.
15/04/2025 21:28:42 INFO: --- Wazuh server ---
15/04/2025 21:28:42 INFO: Starting the Wazuh manager installation.
15/04/2025 21:33:54 INFO: Wazuh manager installation finished.
15/04/2025 21:33:54 INFO: Wazuh manager vulnerability detection configuration finished.
15/04/2025 21:33:54 INFO: Starting service wazuh-manager.
15/04/2025 21:34:12 INFO: wazuh-manager service started.
15/04/2025 21:34:12 INFO: Starting Filebeat installation.
15/04/2025 21:34:47 INFO: Filebeat installation finished.
15/04/2025 21:34:48 INFO: Filebeat post-install configuration finished.
15/04/2025 21:34:48 INFO: Starting service filebeat.
15/04/2025 21:34:50 INFO: filebeat service started.
15/04/2025 21:34:50 INFO: --- Wazuh dashboard ---
15/04/2025 21:34:50 INFO: Starting Wazuh dashboard installation.
15/04/2025 21:39:47 INFO: Wazuh dashboard installation finished.
15/04/2025 21:39:47 INFO: Wazuh dashboard post-install configuration finished.
15/04/2025 21:39:47 INFO: Starting service wazuh-dashboard.
15/04/2025 21:39:48 INFO: wazuh-dashboard service started.
15/04/2025 21:39:49 INFO: Updating the internal users.
15/04/2025 21:39:58 INFO: A backup of the internal users has been saved in the /etc/wazuh-indexer/internalusers-backup folder.
15/04/2025 21:40:16 INFO: The filebeat.yml file has been updated to use the Filebeat Keystore username and password.
15/04/2025 21:41:02 INFO: Initializing Wazuh dashboard web application.
15/04/2025 21:41:03 INFO: Wazuh dashboard web application initialized.
15/04/2025 21:41:03 INFO: --- Summary ---
15/04/2025 21:41:03 INFO: You can access the web interface https://<wazuh-dashboard-ip>:443
    User: admin
    Password: <GENERATED_PASSWORD>
15/04/2025 21:41:03 INFO: Installation finished.
```

A summary of Installed components by the Script

1. **Wazuh Server/Manager:** This is the central hub of the Wazuh deployment. It collects data from agents, processes it, performs analysis, and triggers alerts based on configured rules and policies. It also manages agent registration and configuration.
- **Config Directory:** `/var/ossec/`
- **Main Config File:** `/var/ossec/etc/ossec.conf`
2. **Wazuh Indexer (formerly OpenSearch/Elasticsearch):** This component stores the security events and alerts generated by the Wazuh manager. It provides a scalable and searchable database for all the collected data, allowing for historical analysis and forensic investigations.
    
    - **Config Directory:** `/etc/wazuh-indexer/*`
    - **Main Config File:** `/etc/wazuh-indexer/opensearch.yml`

3. **Wazuh Dashboard (formerly Kibana):** This is the web user interface (UI) for Wazuh. It provides a visual representation of the security data, allowing users to monitor events, manage alerts, create custom dashboards, and perform searches and drills down into the collected information. It connects to the Wazuh Indexer to retrieve and display data.
	- **Config Directory:** `/etc/wazuh-dashboard/*`
	- **Main Config File:** `/etc/wazuh-dashboard/opensearch_dashboards.yml`

4. **Filebeat**
Configured to act as a bridge between the Wazuh Manager and the Wazuh Indexer by Shipping Wazuh Alerts and Archives to the Indexer:
    Config Directory: /etc/filebeat/*
	- Main Config File: /etc/filebeat/filebeat.yml


## 🛠 Configure Wazuh 

###  ✅ Step 1: Unlock Remote Access to OpenSearch
Edit the Config
```
sudo vim /etc/wazuh-indexer/opensearch.yml
```


🔧 Modify:

Find:
```
network.host: 127.0.0.1
```

Change it to:

```
network.host: 0.0.0.0
```


> (Or `10.10.27.10` if you want to limit to LAN)


# Agent Deployment
Step 1: login to Wazuh Server
Step 2: On Overview Page Select **Deploy new agent**
![Pasted image 20250419224009](images/pasted-image-20250419224009.png)
Step 3: Select Agent To Deploy
i) e.g. for Linux
- Select Architecture to use (*Debian or RPM*)
- Enter server name
![Pasted image 20250419225205](images/pasted-image-20250419225205.png)

- copy download and install command and run it on 
```
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.11.2-1_amd64.deb && sudo WAZUH_MANAGER='10.10.27.4' dpkg -i ./wazuh-agent_4.11.2-1_amd64.deb
```
  ![Pasted image 20250419224807](images/pasted-image-20250419224807.png)
- and start agent
 ```
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```
- 

## ## : Create Wazuh Detection Rule

1. Edit Wazuh local rules:

`sudo nano /var/ossec/etc/rules/local_rules.xml`

2. Add:
```
<group name="authentication_failures,">
  <rule id="100002" level="10">
    <if_sid>5710</if_sid> <!-- SSH authentication failure -->
    <description>Multiple SSH brute-force login failures detected</description>
    <frequency>5</frequency>
    <timeframe>60</timeframe>
    <same_source_ip />
  </rule>
</group>
```

3. Restart Wazuh Manager:
```
sudo systemctl restart wazuh-manager

```
