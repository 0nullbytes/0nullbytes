Good Reference
https://www.siberoloji.com/how-to-use-auditd-for-auditing-system-activity-on-debian-12/

To enable auditing on Debian, you'll need to ==install the necessary packages, configure the audit daemon, and set up rules==. This involves installing `auditd` and its plugins, then using `auditctl` to manage audit rules. 

Here's a more detailed breakdown:
1. Install necessary packages:
```
sudo apt-get install auditd audispd-plugins
```

This command installs the `auditd` daemon and its dispatching plugins, which are necessary for auditd to function properly. 
2. Configure audit rules:
- Understanding `auditctl`:
    `auditctl` is the tool used to manage audit rules. You can use it to add, delete, and modify rules.
- **Adding rules:**
    You can add rules to monitor specific system calls, files, or directories. For example, to monitor the `kill` system call, you could add a rule like this to `/etc/audit/rules.d/audit.rules`: 
```
    -w /proc/self/cmdline -p w -k cmdline
```

- **Listing rules:** Use `auditctl -l` to see the currently active rules. 
- **Making rules persistent:** Add your audit rules to `/etc/audit/rules.d/audit.rules` to ensure they are loaded on boot. 

3. Start the auditd service:
```
sudo systemctl start auditdsudo systemctl enable auditd
```

This command starts the `auditd` service and enables it to start automatically on boot. 
4. Verify auditing:
- You can use `ausearch` to search through audit logs to verify that auditing is working as expected. 
- `auditd` logs events in `/var/log/audit/audit.log`. 
Example: Monitoring file access: 
To monitor access to a specific file, you can add a rule to `/etc/audit/rules.d/audit.rules`:
```
-w /path/to/file -p wa -k fileaccess
```
This rule will log all access to the specified file, including read, write, and execute permissions. 
Key points:
- Always use `sudo` or root privileges when modifying audit configurations. 
- Audit rules should be configured carefully to minimize the impact on system performance. 
- Regularly review audit logs to identify potential security incidents.
