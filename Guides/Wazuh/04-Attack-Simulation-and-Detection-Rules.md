# Attack Simulation
From `attacker01` i.e. parrot OS running on 10.10.27.7 run
1. Run hydra SSH brute-force:
```
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://10.10.27.10
```

2. Run nmap scan:
```
nmap -T4 -A 10.10.27.10
```

## Detection in Wazuh Dashboard
## Default detection
Search for 
## ## : Create Wazuh Detection Rule

1. Edit Wazuh local rules:

```
sudo vim /var/ossec/etc/rules/local_rules.xml
```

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

To test Logs:
```
/var/ossec/bin/wazuh-logtest
```
