Below Configurations were used on sensor01 static mapping
### Step 1: Configure Static mapping with netplan
```
vim  /etc/netplan/50-cloud-init.yaml
```

s
```
network:
    ethernets:
        ens18:
            addresses:
            - 10.10.27.10/24
            nameservers:
                addresses:
                - 1.1.1.1
                search: []
            routes:
            -   to: default
                via: 10.10.27.1
        ens19:
          dhcp4: false
          addresses:
            - 10.9.27.4/24
          nameservers:
            addresses:
              - 1.1.1.1                  
    version: 2

```
>Default **route** is configured on `ens18`, to use LAB network `vmbr1` on `ens19` route move routing config to `ens19` block

### Step 2: Apply netplan changes
i) use `netpan try` to check for config errors
ii) apply changes
```
sudo netplan generate
sudo netplan apply
```

### Step 3: Disable Cloud-Init Interference
Using a cloud-init-based image (`50-cloud-init.yaml`), that means on boot, `cloud-init`  overrides static config unless disabled.

To **fully disable cloud-init network handling**, 
i) Permanently Disable cloud-init Network Control
Create a file to disable its network configuration:
```
sudo mkdir -p /etc/cloud/cloud.cfg.d | echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```
Results;
`network: {config: disabled}`

ii) Then tell cloud-init not to re-run:
```
sudo touch /etc/cloud/cloud-init.disabled
```

> ✅ This disables cloud-init entirely (safe in lab/static IP environments)


---

### 🔄 Step 4: Regenerate Netplan Post Cloud-Init Disable

```
netplan try
```

```
sudo netplan generate 
sudo netplan apply
```
