


on **RAID 60 with mdadm**: mdadm has no single `--level=60` option. RAID 60 is built manually as two separate RAID 6 arrays that are then striped together with RAID 0. So the build is:

```
sdc+sdd+sde+sdf  →  md2 (RAID 6)  =  54GB usable
sdg+sdh+sdi+sdj  →  md3 (RAID 6)  =  54GB usable
md2+md3          →  md4 (RAID 0)  =  108GB usable  ← LUKS goes here
```

## Step 1: Create the Proxmox VM

In the Proxmox web UI, create a new VM:

- **OS:** Ubuntu Server 24.04 ISO
- **Disk:** Delete the default disk — all disks added manually after creation
- **RAM:** 4GB
- **CPU:** 2 cores
- **Machine:** q35, BIOS (not UEFI — simpler for this PoC)

Once created, go to **Hardware → Add → Hard Disk** and add all 10 disks. Use **VirtIO SCSI**, same controller:

| Disk  | Size | Role            |
| ----- | ---- | --------------- |
| scsi0 | 30GB | OS mirror — sda |
| scsi1 | 30GB | OS mirror — sdb |
| scsi2 | 27GB | RAID 6 Set A    |
| scsi3 | 27GB | RAID 6 Set A    |
| scsi4 | 27GB | RAID 6 Set A    |
| scsi5 | 27GB | RAID 6 Set A    |
| scsi6 | 27GB | RAID 6 Set B    |
| scsi7 | 27GB | RAID 6 Set B    |
| scsi8 | 27GB | RAID 6 Set B    |
| scsi9 | 27GB | RAID 6 Set B    |


## Step 2: Install Ubuntu
Idea was to have OS on RAID1 on `scsi0` and `scsi1`
> *For Now OS was installed on `scsi0` with LUKS enabled, RAID1 to be checked how to on proxmox later*


## Step 4: Build RAID 60 on the Data Disks
```
apt install mdadm cryptsetup -y

# Wipe the 8 data disks
mdadm --zero-superblock /dev/sdb /dev/sdc /dev/sdd /dev/sde \
                        /dev/sdf /dev/sdg /dev/sdh /dev/sdi

# RAID 6 Set A (first 4 data disks)
mdadm --create /dev/md2 --level=6 --raid-devices=4 \
  /dev/sdb /dev/sdc /dev/sdd /dev/sde

# RAID 6 Set B (second 4 data disks)
mdadm --create /dev/md3 --level=6 --raid-devices=4 \
  /dev/sdf /dev/sdg /dev/sdh /dev/sdi

# Wait for both sets to finish syncing
watch cat /proc/mdstat

# RAID 0 stripe across both sets (completes RAID 60)
mdadm --create /dev/md4 --level=0 --raid-devices=2 /dev/md2 /dev/md3

# LUKS on md4
cryptsetup luksFormat /dev/md4
cryptsetup luksOpen /dev/md4 backup_data

# Format and mount
mkfs.xfs /dev/mapper/backup_data
mkdir /data
mount /dev/mapper/backup_data /data
df -hT /data
```
