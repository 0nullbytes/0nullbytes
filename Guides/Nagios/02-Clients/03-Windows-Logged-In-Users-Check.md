 Enabling *Logged In Users* requires further Configurations with powershell script
 1. Download [*check_user.ps1* Script](https://exchange.nagios.org/components/com_mtree/attachment.php?link_id=6325&cf_id=24)

To check logged-in users on a Windows machine using NSClient++, you can ==leverage NRPE (Nagios Remote Plugin Executor) handlers and external scripts==. You'll need to configure NSClient++ to execute a script that retrieves the list of logged-in users, and then create a Nagios service to call that script via NRPE. 

Here's a more detailed breakdown:

1. NSClient++ Configuration:

- **Create or Modify an External Script:** You'll need a script (e.g., a PowerShell script) that uses the `Get-LocalUser` cmdlet to list the currently logged-in users. For example: 

Code

```
    Get-LocalUser | Where-Object {$_.IsLockedOut -eq $false} | Get-LocalUser | Select-Object -Property Name, LastLogonTime | Out-File -FilePath $env:TEMP\logusers.txt
```

This script will output the usernames and last logon times to a text file in the temporary directory. 

- **Add the Script to NSClient++ Configuration:**
    - Open the `nsclient.ini` file in the NSClient++ installation directory.
    - In the `[/settings/external scripts/scripts]` section, add a line like this:

Code

```
        check_user=scripts\check_user.ps1
```

where `check_user.ps1` is the name of your PowerShell script. 

- **Restart NSClient++:** Ensure the changes take effect by restarting the NSClient++ service.

2. Nagios Configuration:

- **Create a Nagios Service:** In your Nagios configuration, create a service that uses NRPE to call the script you configured in NSClient++.
    - **Check Command:** Define the check command using the `check_nrpe` command and the script name you added in `nsclient.ini`, e.g., `check_command = check_nrpe!check_user!`. You may need to specify the full path to the script.
    - **Service Description:** Provide a descriptive name for the service (e.g., "Logged In Users").
    - **Host:** Make sure the service is associated with the correct host (the Windows machine where NSClient++ is installed).
- **Restart Nagios:** Restart your Nagios server to load the new service definition. 

3. Using the Output:

- **Analyze the Output:** Once the check is executed, Nagios will receive the output of your PowerShell script. You can analyze the output to:
    - **Check if specific users are logged in:** You can parse the output and compare it against a list of expected users.
    - **Alert on unexpected users:** If a user is logged in that shouldn't be, you can configure alerts.
    - **Track logon times:** You can monitor when users last logged in and set thresholds for alerts based on inactivity. 

Example:

- You could use the output of your script to create a Nagios service that checks if a critical user (e.g., an administrator) is logged in.
- If the script returns that the user is logged in, the Nagios service will be in an OK state.
- If the script returns that the user is not logged in, the Nagios service will be in a critical state, triggering an alert. 

Important Considerations:

- **Security:**
    
    Ensure your NSClient++ configuration restricts access to the external scripts to only authorized hosts. 
    
- **Permissions:**
    
    The account running the NSClient++ service must have the necessary permissions to read the user list. 
    
- **Alternatives:**
    
    You could also use other methods like the `query user` command in Windows, but PowerShell offers more flexibility and control. 
    
- **Monitoring Tools:**
    
    Many monitoring tools, including Nagios and Icinga, offer built-in features for monitoring user logins, so you may not need to create custom scripts in all cases.
