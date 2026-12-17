# UPDATED - How to Run the Script

## ✅ FIXED VERSION - Services Now Showing!

The script has been **UPDATED and FIXED** to properly handle:
- ✅ Services defined via hostgroups
- ✅ Host exclusions (!) 
- ✅ Only .cfg files (ignores .cfg-bak, etc.)
- ✅ Commented configurations

## Your Directory Structure

Based on your setup:
```
/usr/local/nagios/etc/objects/
├── 0nullbytes/          # 0nullbytes configs
├── 0nullbytes/                # 0nullbytes configs
├── templates.cfg      # Shared templates
├── contacts.cfg       # Shared contacts
└── other shared files
```

## Recommended Commands

### Option 1: Parse Only Company-Specific Directory (Recommended)

**For 0nullbytes:**
```bash
cd /usr/local/nagios/scripts/

python3 nagios_config_parser.py \
    --base-dir /usr/local/nagios/etc/objects/0nullbytes \
    --company 0nullbytes \
    --output /home/nagios/reports/0NB-REC-001-Nagios_Monitoring_Report_$(date +%Y%m%d).csv \
    --template-output /usr/local/nagios/etc/Nagios_Information_CSVs/0NB-REC-001_Template_Mapping_$(date +%Y%m%d).csv
```
**How To** Once Done Copy Over genereated CSV File to Locally and Update (Copy) on Latest Nagios Monitoring xlsx Tracker on **Central Repo** -> **Asset Registry** -> **Asset Metrics** -> **Availability Monitoring**.

**For 0nullbytes:**
```bash
cd /usr/local/nagios/scripts/

python3 nagios_config_parser.py \
    --base-dir /usr/local/nagios/etc/objects/0nullbytes \
    --company 0nullbytes \
    --output /usr/local/nagios/etc/Nagios_Information_CSVs/0NB-REC-001-0nullbytes_Nagios_Monitoring_Report_$(date +%Y%m%d).csv \
    --template-output /usr/local/nagios/etc/Nagios_Information_CSVs/0NB-REC-001-Template_Mapping_$(date +%Y%m%d).csv
```
**How To** Once Done Copy Over genereated CSV File to Locally and Update (Copy) on Latest Nagios Monitoring xlsx Tracker on **Central Repo** -> **Asset Registry** -> **Asset Metrics** -> **Availability Monitoring**.

### Option 2: Parse Entire Objects Directory

If you need shared templates included:

```bash
# This will parse everything including shared files
python3 nagios_config_parser.py \
    --base-dir /usr/local/nagios/etc/objects \
    --company 0nullbytes
```

**Note:** This will include hosts from BOTH companies, so you'll need to manually filter the CSV if needed.

## Quick Test

Test on a single host to verify services are showing:

```bash
# Generate report
python3 nagios_config_parser.py \
    --base-dir /usr/local/nagios/etc/objects/0nullbytes \
    --company 0nullbytes \
    --output test_report.csv

# Check if services are listed for a specific host
grep "labnode-02" test_report.csv

# Should show HOST + multiple service rows
```

## Expected Output

For a host like "labnode-02.0nullbytes.lab", you should now see:

```csv
labnode-02.0nullbytes.lab,203.0.113.20,HOST,0nullbytes-hosts,NO,YES,...
,,Boot Disk Usage /boot,0nullbytes-service,NO,YES,...
,,Load Average,0nullbytes-service,NO,YES,...
,,Logged in Users,0nullbytes-service,NO,YES,...
,,Memory Usage,0nullbytes-service,NO,YES,...
,,Root Disk Usage,0nullbytes-service,NO,YES,...
,,Running Procs,0nullbytes-service,NO,YES,...
,,SSH,0nullbytes-service,NO,YES,...
,,Zombie Processes,0nullbytes-service,NO,YES,...
```

## Automated Daily Run Script

Create `/usr/local/nagios/scripts/generate_daily_reports.sh`:

```bash
#!/bin/bash

DATE=$(date +%Y%m%d)
REPORT_DIR="/home/nagios/reports"
SCRIPT_DIR="/usr/local/nagios/scripts"

# Create report directory
mkdir -p "$REPORT_DIR"

echo "=== Generating Nagios Reports: $(date) ==="

# Generate 0nullbytes Report
echo "Generating 0nullbytes report..."
python3 "$SCRIPT_DIR/nagios_config_parser.py" \
    --base-dir /usr/local/nagios/etc/objects/0nullbytes \
    --company 0nullbytes \
    --output "$REPORT_DIR/SIL_Nagios_Report_$DATE.csv" \
    --template-output "$REPORT_DIR/SIL_Template_Mapping_$DATE.csv"

# Generate 0nullbytes Report
echo "Generating 0nullbytes report..."
python3 "$SCRIPT_DIR/nagios_config_parser.py" \
    --base-dir /usr/local/nagios/etc/objects/0nullbytes \
    --company 0nullbytes \
    --output "$REPORT_DIR/0nullbytes_Nagios_Report_$DATE.csv" \
    --template-output "$REPORT_DIR/0nullbytes_Template_Mapping_$DATE.csv"

# Generate statistics
echo "Generating statistics..."
python3 "$SCRIPT_DIR/nagios_report_utils.py" stats \
    "$REPORT_DIR/SIL_Nagios_Report_$DATE.csv" \
    > "$REPORT_DIR/SIL_Stats_$DATE.txt"

python3 "$SCRIPT_DIR/nagios_report_utils.py" stats \
    "$REPORT_DIR/0nullbytes_Nagios_Report_$DATE.csv" \
    > "$REPORT_DIR/0nullbytes_Stats_$DATE.txt"

# Cleanup old reports (keep last 30 days)
find "$REPORT_DIR" -name "*.csv" -mtime +30 -delete
find "$REPORT_DIR" -name "*.txt" -mtime +30 -delete

echo "✓ Reports generated successfully at $REPORT_DIR"
```

Make it executable:
```bash
chmod +x /usr/local/nagios/scripts/generate_daily_reports.sh
```

Add to cron (daily at 2 AM):
```bash
crontab -e

# Add this line:
0 2 * * * /usr/local/nagios/scripts/generate_daily_reports.sh >> /var/log/nagios_reports.log 2>&1
```

## Verify the Fix

1. **Run the script:**
   ```bash
   python3 nagios_config_parser.py --base-dir /usr/local/nagios/etc/objects/0nullbytes --company 0nullbytes
   ```

2. **Check output:**
   ```bash
   # Should show much more than before
   wc -l 0nullbytes_Nagios_Report_*.csv
   
   # Pick a host and check its services
   grep "mascara," 0nullbytes_Nagios_Report_*.csv
   ```

3. **Compare with Nagios web interface:**
   - Open a host in Nagios web interface
   - Note its services
   - Check the same host in the CSV
   - They should match!

## Troubleshooting

### Issue: Still not seeing services for a host

**Check:**
1. Is the host in any hostgroups?
   ```bash
   grep "hostgroups" /usr/local/nagios/etc/objects/0nullbytes/hosts-hostgroups.cfg | grep "hostname"
   ```

2. Are there services defined for those hostgroups?
   ```bash
   grep "hostgroup_name.*YourHostGroup" /usr/local/nagios/etc/objects/0nullbytes/system-checks.cfg
   ```

3. Is the host excluded?
   ```bash
   grep "!hostname" /usr/local/nagios/etc/objects/0nullbytes/system-checks.cfg
   ```

### Issue: Permission denied

```bash
# Run with sudo
sudo python3 nagios_config_parser.py --base-dir /usr/local/nagios/etc/objects/0nullbytes --company 0nullbytes

# Or fix permissions
sudo chmod -R a+r /usr/local/nagios/etc/objects
```

## Next Steps

1. ✅ Test the fixed script
2. ✅ Verify services are showing
3. ✅ Set up automated runs
4. ✅ Retire manual Excel tracking!

---

**Questions?** Check CHANGELOG.md for details on what was fixed.
