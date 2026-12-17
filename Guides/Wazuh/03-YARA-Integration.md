## On Ubuntu 24
```
apt update
apt install -y make gcc autoconf libtool libssl-dev pkg-config
curl -LO https://github.com/VirusTotal/yara/archive/v4.2.3.tar.gz
tar -xvzf v4.2.3.tar.gz -C /usr/local/bin/ && rm -f v4.2.3.tar.gz
cd /usr/local/bin/yara-4.2.3/
./bootstrap.sh && sudo ./configure && sudo make && sudo make install && sudo make check
echo "/usr/local/lib" >> /etc/ld.so.conf
ldconfig
```
Run `YARA`
```
yara
```
![Pasted image 20250424201755](images/pasted-image-20250424201755.png)

Download YARA detection rules;
```
mkdir -p /tmp/yara/rule
```

```
curl 'https://valhalla.nextron-systems.com/api/v1/get' \
-H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8' \
-H 'Accept-Language: en-US,en;q=0.5' \
--compressed \
-H 'Referer: https://valhalla.nextron-systems.com/' \
-H 'Content-Type: application/x-www-form-urlencoded' \
-H 'DNT: 1' -H 'Connection: keep-alive' -H 'Upgrade-Insecure-Requests: 1' \
--data 'demo=demo&apikey=1111111111111111111111111111111111111111111111111111111111111111&format=text' \
-o /tmp/yara/rules/yara_rules.yar
```

# YARA and Wazuh
Create a `/var/ossec/active-response/bin/yara.sh` file and add the content below:
```
#!/bin/bash
# Wazuh - Yara active response
# Copyright (C) 2015-2022, Wazuh Inc.
#
# This program is free software; you can redistribute it
# and/or modify it under the terms of the GNU General Public
# License (version 2) as published by the FSF - Free Software
# Foundation.


#------------------------- Gather parameters -------------------------#

# Extra arguments
read INPUT_JSON
YARA_PATH=$(echo $INPUT_JSON | jq -r .parameters.extra_args[1])
YARA_RULES=$(echo $INPUT_JSON | jq -r .parameters.extra_args[3])
FILENAME=$(echo $INPUT_JSON | jq -r .parameters.alert.syscheck.path)

# Set LOG_FILE path
LOG_FILE="logs/active-responses.log"

size=0
actual_size=$(stat -c %s ${FILENAME})
while [ ${size} -ne ${actual_size} ]; do
    sleep 1
    size=${actual_size}
    actual_size=$(stat -c %s ${FILENAME})
done

#----------------------- Analyze parameters -----------------------#

if [[ ! $YARA_PATH ]] || [[ ! $YARA_RULES ]]
then
    echo "wazuh-yara: ERROR - Yara active response error. Yara path and rules parameters are mandatory." >> ${LOG_FILE}
    exit 1
fi

#------------------------- Main workflow --------------------------#

# Execute Yara scan on the specified filename
yara_output="$("${YARA_PATH}"/yara -w -r "$YARA_RULES" "$FILENAME")"

if [[ $yara_output != "" ]]
then
    # Iterate every detected rule and append it to the LOG_FILE
    while read -r line; do
        echo "wazuh-yara: INFO - Scan result: $line" >> ${LOG_FILE}
    done <<< "$yara_output"
fi

exit 0;
```

This is the active response script that executes YARA scans when FIM detects changes in the monitored directory. The active response script receives these parameters from the generated FIM alerts:
 - The file path contained in the alert that triggered the active response. The `parameters.alert.syscheck.path` key of the JSON alert holds the value of the file path. The path in this use case is `/root/`.
        
- `YARA_PATH`: This variable specifies the path to the directory where the YARA executable is located. We installed YARA in the `/usr/local/bin` directory as shown in step 2 above.
        
- `YARA_RULES`: This variable specifies the path to the file containing the YARA rules used for the scan.
        
    
This snippet of the script uses the parameters above to perform a YARA scan and appends the results to a log file called `active-responses.log`:
    
```
    # Iterate every detected rule and append it to the LOG_FILE
    while read -r line; do
        echo "wazuh-yara: INFO - Scan result: $line" >> ${LOG_FILE}
    done <<< "$yara_output"
```
    
For every line in the output of the YARA scan, the script appends an event to the Active Response log, `/var/ossec/logs/active-responses.log`, with the following format:
    
    wazuh-yara: INFO - Scan result: yara_rule file_path

>Note
There's no need to configure the Wazuh agent to monitor the Active Response log as it’s part of the agent default configuration.
    
Change the script ownership and permissions with the following commands:
    
    chmod 750 /var/ossec/active-response/bin/yara.sh
    chown root:wazuh /var/ossec/active-response/bin/yara.sh
    
Ensure to Install the `jq` utility to process the JSON data from the FIM alerts:
    
     apt install -y jq
Ensure you have FIM monitoring within the `<syscheck>` block of the Wazuh agent `/var/ossec/etc/ossec.conf` configuration file to monitor the directory to be used/monitored `/root/`:
    
    <directories realtime="yes">/root/</directories>
    
- Restart the Wazuh agent to apply the configuration changes:
    
     systemctl restart wazuh-agent
### Wazuh server Yara Rules Detection configuration 
 Steps to configure Wazuh FIM to alert file changes in a monitored directory on the endpoint
 1. Add the following custom decoders to the `/var/ossec/etc/decoders/local_decoder.xml` file. This extracts information from the YARA scan results:
 ```
 <decoder name="yara_decoder">
  <prematch>wazuh-yara:</prematch>
</decoder>

<decoder name="yara_decoder1">
  <parent>yara_decoder</parent>
  <regex>wazuh-yara: (\S+) - Scan result: (\S+) (\S+)</regex>
  <order>log_type, yara_rule, yara_scanned_file</order>
</decoder>
```
2. Add the following custom rules to the `/var/ossec/etc/rules/local_rules.xml` file:
```
<group name="syscheck,">
  <rule id="100200" level="7">
    <if_sid>550</if_sid>
    <field name="file">/root/</field>
    <description>File modified in /root directory.</description>
  </rule>
  <rule id="100201" level="7">
    <if_sid>554</if_sid>
    <field name="file">/root/</field>
    <description>File added to /root directory.</description>
  </rule>
</group>

<group name="yara,">
  <rule id="108000" level="0">
    <decoded_as>yara_decoder</decoded_as>
    <description>Yara grouping rule</description>
  </rule>
  <rule id="108001" level="12">
    <if_sid>108000</if_sid>
    <match>wazuh-yara: INFO - Scan result: </match>
    <description>File "$(yara_scanned_file)" is a positive match. Yara rule: $(yara_rule)</description>
  </rule>
</group>
```
The rules group `syscheck` detects FIM events in the monitored directory. The rules group `yara` alerts when the YARA integration finds malware in the monitored endpoints directory. You can modify the rules to detect file creation and modification events from other directories.

3. Configure the execution of the YARA script when files are added or modified to a monitored directory. Edit the Wazuh server `/var/ossec/etc/ossec.conf` configuration file and add the following:
```
<ossec_config>
  <command>
    <name>yara_linux</name>
    <executable>yara.sh</executable>
    <extra_args>-yara_path /usr/local/bin -yara_rules /tmp/yara/rules/yara_rules.yar</extra_args>
    <timeout_allowed>no</timeout_allowed>
  </command>

  <active-response>
    <disabled>no</disabled>
    <command>yara_linux</command>
    <location>local</location>
    <rules_id>100200,100201</rules_id>
  </active-response>
</ossec_config>
```
The `<command>` block describes information about the action to be executed on the Wazuh agent. It includes the following parameters:

- `<name>`: This uniquely identifies it as the `yara_linux` command.
- `<executable>`: This specifies the active response script or executable that must execute after a trigger. In this case, `yara.sh`.
- `<extra_args>`: This specifies where the YARA binary and rules are located.
- `<timeout_allowed>`: This specifies if the Active Response needs to undo an action after a specified period. It is set to `no`, which represents a stateless active response.

The `<active-response>` block defines the criteria used to execute a specific command:
- `<command>`: The previously identified `yara_linux` command.
- `<location>`: This specifies where the command executes. Using the `local` value means the command executes on the Wazuh agent that reported the event.
- `<rules_id>`: This represents the rule IDs that trigger the command:
    - Rule `100200`: File modified on the `/root` directory.
    - Rule `100201`: New file added to the `/root` directory.
4. Restart the Wazuh manager to apply the configuration changes:
```
 systemctl restart wazuh-manager
```

### Test the configuration

To test that everything is working correctly, we use the _Mirai_ and _Xbash_ malware samples.

>Warning
These malicious files are dangerous so use them for testing purposes only. Do not install them in production environments.

1. Download the malware samples and move them into the `/root/` directory of the monitored endpoint.

```
curl https://wazuh-demo.s3-us-west-1.amazonaws.com/mirai --output /root/0lab/mirai
curl https://wazuh-demo.s3-us-west-1.amazonaws.com/xbash --output /root/0lab//Xbash
```
