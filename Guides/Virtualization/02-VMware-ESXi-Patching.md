Latest Release: VMware ESXi 7.0 Update 3v Release Notes
https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/7-0/release-notes/esxi-update-and-patch-release-notes/vsphere-esxi-70u3v-release-notes.html

cannot download Requires subscription, check on how to get one
https://knowledge.broadcom.com/external/article/390098 (To view this will need a subscription/License)

https://knowledge.broadcom.com/external/article/269883/manage-user-permissions-and-site-id-acce.html

Download Token: https://knowledge.broadcom.com/external/article/390098#download_token
**How Tos**
Download latest ISOs and patches: https://knowledge.broadcom.com/external/article/372545/download-esxi-patch-and-the-isos-for-lat.html
VMware ESXi Patch Tracker: https://esxi-patches.v-front.de/ESXi-7.0.0.html
Download: https://support.broadcom.com/web/ecx/solutiondetails?patchId=5848

```
# Cut and paste these commands into an ESXi shell to update your host with this Imageprofile
# See the Help page for more instructions
#
esxcli network firewall ruleset set -e true -r httpClient
esxcli software profile update -p ESXi-7.0U3v-24723872-standard \
-d https://dl.broadcom.com/[Your_Download_Token]/PROD/COMP/ESX_HOST/main/vmw-depot-index.xml
esxcli network firewall ruleset set -e false -r httpClient
#
# Reboot to complete the upgrade
```
