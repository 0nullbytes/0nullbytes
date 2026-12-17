> [!warning] 🚨 **Disclaimer**
> *a* ✪ **0nullbytes** ✪ *Guide*
> _"Am always **root** not unless stated otherwise!"_
> *If you are not root always append `sudo` to commands!*
> 
> 📚 **For educational use only.**  
> 🛡️ **Provided as-is.**  
> ⚠️ **No warranties or guarantees.**  
> 🔥 **You are responsible for your actions.**
---

>## 📖 References
>[Official Docs] -> https://docs.suricata.io/en/latest/install.html#binary-packages
>[01] HackerSploit
>Intro Video -> https://www.youtube.com/watch?v=91i7InHVOso
>Install and Setup ->  http://criticaldesign.net/post/how-to-setup-a-suricata-ips
>[02] HackerSploiit Install Suricata
>https://www.youtube.com/watch?v=UXKbh0jPPpg&pp=0gcJCdgAo7VqN5tD
>[03] HackerSploit Configure suricata
>https://www.youtube.com/watch?v=NB_u9m-MMcY&ab_channel=HackerSploit

# Suricata Introduction
[Suricata](https://suricata.io) is an open-source, high-performance network threat detection engine developed by the **Open Information Security Foundation (OISF)**,. It acts as an **Intrusion Detection System (IDS)**, **Intrusion Prevention System (IPS)**, and **network security monitoring tool (NSM)** all in one. 
Suricata can;
i) **inspect network traffic in real time**,
ii) **detect attacks** based on powerful signature rules (like Snort rules), 
iii) **analyze protocols** such as HTTP, TLS, FTP, and DNS at deep levels,
iv) **log traffic**, **generate alerts**, and **extract files** from network streams, 
helping security teams detect intrusions, malware activity, and policy violations efficiently.

In short:  
🔹 _Suricata watches network traffic and alerts (or blocks) when it sees something suspicious or malicious._

# Suricata Installation
1. Install latest version of Suricata from `OISF PPA`
```
sudo add-apt-repository ppa:oisf/suricata-stable
sudo apt-get update
sudo apt-get install suricata
```
2. start and Enable suricata to run on boot
```
systemctl enable --now suricata
```
3. Access Suricata Help Menu
```
surcata --help
```
# Suricata Configuration
## 🔧 Step 1: Edit Suricata Config

Open Suricata configuration file for Editing

```
vim /etc/suricata/suricata.yaml
```

1. Edit `HOME_NET` to use Labs networks;
```
HOME_NET: "[10.10.27.0/24,10.9.27.0/24]"
```

2. Edit  `af-packet` section to use monitored interface as follows;
> *To check default interface used Run `ip -p -j route show default*

```
root@sensor01:~#  ip -p -j route show default 
​[ {
        "dst": "default",
        "gateway": "10.10.27.1",
        "dev": "ens18",
        "protocol": "static",
        "flags": [ ]
    } ]
```
- Edit `af-packet` variables as follows;
```
af-packet:
  - interface: ens18
    cluster-id: 99
    cluster-type: cluster_flow
    defrag: yes
    use-mmap: yes
    ring-size: 200000
    block-size: 32768
    num-rings: 2
    buffer-size: 32768
```
> ***💡 Tip:*** 
> *To add another interface, lets say `ens19` add a new `af-packet` Block following the syntax and make sure to change `cluster-id` variable for the interface*
> **Note To Me** -> *Try this with a Clean Config stripped of comments to adapt my  2 interfaces mirroring my WAN and LAN networks*


2. Enable Community ID `community-id: true`
```
# enable/disable the community id feature.
      community-id: true
```
> *Useful for Event Correlation when using other tools such as `zeek` as well as Add ID to JSON EVE logs* 


3. Configure live rule reloading, which means you can add, remove, and edit rules without having to restart the Suricata service.  At the end of the config file:
```
detect-engine:
           - rule-reload: true 
```
4. Test surictata config by running suricata in test mode
```
suricata -T -c /etc/suricata/suricata.yaml 
```
	Sample Output
![Pasted image 20250421150215](images/pasted-image-20250421150215.png)
![Pasted image 20250421150219](images/pasted-image-20250421150219.png)

5. Restart Suricata
>Notify the Suricata process to reload its rulesets without restarting the process and restart the Suricata service with the following commands:

```
kill -usr2 $(pidof suricata)
systemctl restart suricata
```

---
## Step 3: Suricata Rulesets Configurations
### [Option 1] Fetch Rules Automatically with `suricata-update` command
 1. Update local suricata local ruleset with `suricata-update` command
```
suricata-update
```
Sample Output
![Pasted image 20250420233441](images/pasted-image-20250420233441.png)
2. Ensure Suricata Config uses the above stated suricata rules file path;
- Edit Default Rule paths on `/etc/suricata/suricata.yaml`
```
vim /etc/suricata/suricata.yaml
```
- Edit Code Block as Follows;

```
default-rule-path: /var/lib/suricata/rules

rule-files:
  - suricata.rules

```
3. Run Suricata inTest mode to check for any issues;
```
suricata -T -c /etc/suricata/suricata.yaml
```
	Sample Output

![Pasted image 20250421150139](images/pasted-image-20250421150139.png)

### [Option 2] Manually Configure Download and Configure Suricata Rules
 1. To manually download and extract the Emerging Threats Suricata ruleset run below commands
```
cd /tmp/ && curl -LO https://rules.emergingthreats.net/open/suricata-6.0.8/emerging.rules.tar.gz

tar -xvzf emerging.rules.tar.gz 

mv rules/*.rules /etc/suricata/rules/

chmod 640 /etc/suricata/rules/*.rules
```
 2. Edit Default Rule paths on `/etc/suricata/suricata.yaml`
```
vim /etc/suricata/suricata.yaml
```
	Edit From;
```
rule-files:
  - suricata.rules
```
	
	To:
```
rule-files:
- "*.rules"
```
3. Test surictata config
```
suricata -T -c /etc/suricata/suricata.yaml
```
>[!warning] *Some Rules might throw some Errors, however restarting Suricata still works Fine*
>![Pasted image 20250421000216](images/pasted-image-20250421000216.png)
>
4. Restart Suricata
```
kill -usr2 $(pidof suricata)
systemctl restart suricata
```
### Additional Custom Rules Path
Additional Custom Rules can be added regardless of pre-configured Suricata rules based on [Option 1] or  [Option 2]
To add the rules file path;
1. If the rules file is under the defined `default-rule-path` just add the `.rules` name of the rules file under `rule-files`
	![Pasted image 20250421001249](images/pasted-image-20250421001249.png)

2.  If the rules file is not under the defined `default-rule-path` add the absolute file path of the rules file under `rule-files`
	![Pasted image 20250421001528](images/pasted-image-20250421001528.png)
3. My Wildcard Option for Using Default Suricata Downloaded rule set with `suricata-update` option with custom/Downloaded additional rulesets
	![Pasted image 20250421002234](images/pasted-image-20250421002234.png)

### Specifying Rule Sources for `suricata-update`
Suricata supports retrieving rulesets from multiple external sources, beyond the default ones configured by the `suricata-update` tool.

1. To view the list of available rule sources, run:
```
suricata-update list-sources
```
- The output displays:
	- Available rule sources
	- Vendor information
	- License types (e.g., **Open** or **Commercial**)
	- Any additional subscription or access requirements

- Example Sources:
	 - **et/open** – Emerging Threats Open (Free)
	- **et/pro** – Emerging Threats Pro (Paid)
	- **scwx/enhanced** – Secureworks Enhanced (Paid)

![Pasted image 20250421142758](images/pasted-image-20250421142758.png)

2. To add a ruleset source with `suricata-update` command:
```
suricata-update enable-source <source-name>
```
>💡***Tip:** Always review licensing before pulling commercial rules.*

- Example: Add `aleksibovellan/nmap`: *Suricata IDS/IPS Detection Rules Against NMAP Scans*
```
suricata-update enable-source aleksibovellan/nmap
```
![Pasted image 20250421144741](images/pasted-image-20250421144741.png)
- Run `suricata-update` to effect new ruleset
![Pasted image 20250421144955](images/pasted-image-20250421144955.png)
- Restart suricata service
```
systemctl restart suricata
```
##### 🛡️ summary of the Open Available Rulesets
|Source|Why Add It?|License|
|---|---|---|
|**et/open**|The most common **community** threat ruleset — covers malware, exploits, attacks, C2, bad behavior. A must-have baseline!|MIT (Open)|
|**oisf/trafficid**|Official Suricata Traffic ID rules — useful for labeling and categorizing traffic by protocol or behavior. Great for lab visibility!|MIT (Open)|
|**abuse.ch/sslbl-blacklist**|Detects known **bad SSL/TLS certificates** — catching malware C2s that use shady HTTPS. Lightweight but useful.|CC0-1.0 (Open)|
|**abuse.ch/sslbl-ja3**|Detects based on **JA3 fingerprinting** of SSL traffic. Helps spot malware based on how they configure TLS connections (harder to evade).|CC0-1.0 (Open)|
|**abuse.ch/sslbl-c2**|Known **Botnet C2 IP addresses** — quickly spot infected devices trying to phone home.|CC0-1.0 (Open)|
|**abuse.ch/feodotracker**|Focused botnet tracker — identifies Feodo/TrickBot-infected traffic. Relevant to learn botnet behaviors.|CC0-1.0 (Open)|
|**abuse.ch/urlhaus**|Catches **malicious URLs** (like phishing links, malware drop servers). Excellent for labs simulating malware downloads or phishing attacks.|CC0-1.0 (Open)|
|**tgreen/hunting**|**Threat hunting rules** — very useful for practicing detection engineering and hunting techniques.|GPLv3 (Open)|
|**stamus/lateral**|Rules detecting **lateral movement** (e.g., RDP brute force, SMB attacks) inside networks. Great if you're simulating internal threats.|GPL-3.0-only (Open)|
|**aleksibovellan/nmap**|Specific detection rules for **Nmap scan techniques**. Great if you're scanning from Kali or other tools during exercises.|MIT (Open)|
 To get a broad coverage of attacks (scanning, malware, botnets, lateral movement), basically we can add all available open rulestes with simple baashscript
```
vim /etc/suricata/add-open-rulesets.sh
```
- Add below script content which encompasies enabling all open rulesets
```
# Add Emerging Threats Open
suricata-update enable-source et/open

# Add Suricata Traffic ID
suricata-update enable-source oisf/trafficid

# Add Abuse.ch Rules
suricata-update enable-source abuse.ch/sslbl-blacklist
suricata-update enable-source abuse.ch/sslbl-ja3
suricata-update enable-source abuse.ch/sslbl-c2
suricata-update enable-source abuse.ch/feodotracker
suricata-update enable-source abuse.ch/urlhaus

# Add Threat Hunting Rules
suricata-update enable-source tgreen/hunting

# Add Lateral Movement Rules
suricata-update enable-source stamus/lateral

# Add Nmap Scan Detection Rules
suricata-update enable-source aleksibovellan/nmap

# Then Update
suricata-update

```
- Run the bash script
```
bash /etc/suricata/add-open-rulesets.sh
```
- Test and restart suricata
```
suricata -T -c /etc/suricata/suricata.yaml -v
```
![Pasted image 20250421155855](images/pasted-image-20250421155855.png)

```
systemctl restart suricata
```

### Writing Custom Rules Introduction
A brief introduction to writing custom rules to detect ICMP
1. Make a custom rules directory
```
mkdir /etc/suricata/custom-rules/
```
2. Create a custom `local` rules file
```
vim /etc/suricata/custom-rules/local.rules
```
3. Add `alert` ICMP Rule for pings to home Network
```
alert ICMP any any -> $HOME_NET any (msg:"ICMP PING to HOME NET"; sid:1; rev:1;)
```
4. Ensure `suricata.yaml` file recognizes your custom rules file path(s)
![Pasted image 20250421165041](images/pasted-image-20250421165041.png)
## 👀 Step 4: Test Suricata Alerts
### 📚 Suricata Log Files Overview
Suricata generates different types of log files to record detected network events. Two important ones are:
 1. #### **fast.log** (Quick Text Alerts)
	  - A **simple, line-by-line text file** that logs alerts as they happen.
	- Each line contains a **timestamp, signature ID (SID), message, classification, priority, protocol**, and **source/destination IPs and ports**.
	- **Good for quickly reviewing alerts** without needing special tools.
	- **Location**:  
    `/var/log/suricata/fast.log`

> *✅ **Best for:** quick checks, lightweight alert monitoring, command-line viewing.*

2. #### **eve.json** (Structured, Detailed JSON Events)
	- A **rich, structured JSON** log file containing **detailed information** about Suricata events.
	- Includes **alert data**, but also **HTTP requests, DNS queries, TLS handshakes, file info, SSH activity**, and more.
	- Can be easily integrated into **SIEMs** (like Wazuh, ELK, Splunk) or parsed using tools like `jq`.
	- **Location**:  
    `/var/log/suricata/eve.json`

> *✅ **Best for:** deeper forensic analysis, automated processing, dashboards, threat hunting.*

#### Test Suricata Alerts with `fast.log` 
Ensure to Tail suricata alerts logs before running suricata tests;
```
tail -f /var/log/suricata/fast.log
```
To Test suricata Rules i.e. Alerting we can;
1. Use default *testmynids* site by running below command on suricata sensor itself;
```
curl http://testmynids.org/uid/index.html
```
- Check suricata fast tailed Logs for the alert
![Pasted image 20250421170816](images/pasted-image-20250421170816.png)
2. Initiate an nmap scan from attacker VM[10.10.27.7]:
```
nmap -sS 10.10.27.10
```
- Check suricata tailed Logs for the alert
![Pasted image 20250421170915](images/pasted-image-20250421170915.png)

3. Run Simple Ping from attacker VM [10.10.27.7] to Trigger ICMP custom rule created
```
ping 10.10.27.10
```
3. Simulate SSH Brute Force (from Attacker VM[10.10.27.7])
```
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://10.10.27.10
```
- Check suricata tailed logs for alert
![Pasted image 20250421171052](images/pasted-image-20250421171052.png)

#### Using `jq` to View Suricata EVE JSON Logs More Readably
Suricata stores detailed event logs in `/var/log/suricata/eve.json` using **native JSON format**.  
Compared to `fast.log`, `eve.json` provides richer event information that is structured and easier to filter programmatically.

While simple text tools like `grep` can be used, the `jq` utility allows **clean viewing** and **powerful querying** of JSON logs.

##### 🔹 Quick JSON EVE log View with `grep`
To quickly monitor only **alert events** using `grep`:
```
tail -f /var/log/suricata/eve.json | grep -i '"event_type":"alert"'
```
![Pasted image 20250421171603](images/pasted-image-20250421171603.png)

##### Using `jq` to pass EVE JSON  logs
1. Install `jq` utility
```
apt install jq -y
```
2. Example usages
	- Live View of Only Alert Events
```
tail -f /var/log/suricata/eve.json | jq 'select(.event_type=="alert")'
```
![Pasted image 20250421172543](images/pasted-image-20250421172543.png)
>*This displays each alert nicely formatted, making it easier to read.*
- Search for specific alerts on on JSON `eve.log`
```
jq 'select(.alert .signature=="POSSBL PORT SCAN (NMAP -sS)")' /var/log/suricata/eve.json
```


## Forward Suricata Logs with Wazuh agent
### Pre-configured Agent Deployment
#### **Step 1: login to Wazuh Server**
#### **Step 2: On Overview Page Select Deploy new agent**
![Pasted image 20250419224009](images/pasted-image-20250419224009.png)
#### **Step 3: Select Agent To Deploy**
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

#### Step 4: Configure Wazuh Agent to Monitor Suricata Logs

Add a local log monitoring rule:
```
sudo vim /var/ossec/etc/ossec.conf
```

Inside `ossec.conf` → below `<localfile>` section, add:

```
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

This tells Wazuh agent:

- Treat Suricata logs as JSON
- Parse them correctly
- Forward parsed alerts to Wazuh server

#### 🛠 Step 5: Enable and Start Wazuh Agent

```
sudo systemctl enable --now wazuh-agent
```

✅ Agent should auto-register with Wazuh Manager  
✅ Sensor logs should start flowing into Wazuh Dashboard

## 📊 In Wazuh Dashboard:

- Go to **Agents** -> select **sensor01** agent
    ![Pasted image 20250421181551](images/pasted-image-20250421181551.png)
- Validate Agent Dashboard
    ![Pasted image 20250421181650](images/pasted-image-20250421181650.png)
-
### Step 5: View Suricata Logs
i) Navigate to **Discover** and use search filter ***rule.groups: suricata***
![Pasted image 20250421181912](images/pasted-image-20250421181912.png)
