This is the plan that we will be going through.
We will go through the Storage. Two NVME drive and 4 SATA.

# Software Installation:

1. Proxmox# 
2. Cockpit


1. Install Proxmox
  Use Rufus or Disk Management to setup ISO on flash drive.
  Enable virtulization from BIOS
After installation , you will see the ip domain where you can remote login.
Verify with this command to make sure network is setup correctly

   `ip a`

# Storage Pool
* Create ZFS Pool (SATA)
   Name : Vault
   Raid Level : RaidZ
   Compression : lz4
Create Pool

* Create ZFS Pool(Two NVME)
   Name : Flash
   Raid Level: Mirror
   Compression: lz4
   Click Create

### Check the Zfspools

zpools list (This will list all the zpools create.You should see flash and Vault)

zfs list (This will show actual available storage)

Creating Backup on Vault Pool
Go to data center--> Storage
Id--> backups
Directory--> /Vault/backups
Content--> VZDump Backup file,Snippets

Create a new directory
 Id-> Data
 Directory : /Vault/data

Content--> VZDump Backup file,Snippets


Create a new directory
 Id-> flash
 Directory : /flash/disks
Content : Disk Image,Container

Now its time to install cockpit for which we will create VM container.

## Server installation(Valut)

1. Go To local from Datacenter
2. Click the Template and download 
   ubuntu-22.04-standard_22.04-1_amd64.tar.zst
3.Click Create Container
  * HostName: Vault
  * Set up a password
  * Select the ubuntu template that we just download
  * Select Disks for storage
* CPU 2
* Ram : 1024
* Netword : DHCP

Click Finish 

After VM created , lets add the resources in the CT.

### Create Mount Point

1. Go to Valut CT and Click Resources.
2. Add mount point
   * Mount point : 0
   * Storage : data
   * Disk Size : ALL AVAILABLE SIZE 
   * Deselect Backup 
   * Click create mount poing

** Use `zfs list` to know the available size

### Start VM

* Start the VM
* Login as a root user
* `ls /`. (You should see the data directory)
* Run this command which we do for every server
  `apt update && apt upgrade -y`













