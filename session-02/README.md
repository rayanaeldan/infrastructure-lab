# Week 02 - Linux, Ubuntu and SSH

## What I built

Installed Ubuntu Server version 26.04.1 LTS on a Virtual Box VM and connected it to SSH from my host machine

## Virtual Machine Server Specs
- RAM 8192 MB
- Disk 25 GB
- OS: Ubuntu Server 26.04.1 LTS
- Network Bridged Adaptor
- Hostname 'ubuntu-lab'
- Username 'labuser'

## Server IP Address 

-IP: '192.168.0.61

## Commands I ran

See separate troubleshooting document for some exact problems and solutions.  
- Ran into issues getting the right version of Ubuntu
- Ran into server identity issues when connecting via SSH the first time.  

Connected via SSH
```
ssh labuser@192.168.0.61
```

Updating the server
```
sudo apt update
sudo apt upgrade
```

Check disk space
```
df -h
```
- using 8GB of 24 GB with 15GB available

Check memory use
```
free -h
```
- 7.2GB total available with 5.9GB free



## Observations
1. The server has 15 GB free space after installation
2. RAM usage was at 500 mb at idle
3. The SSH connection was instant after first connection was established and after resolution of identity issues
4. SSH has remembered the VM as trusted connection after confirming first connect

## Session Checklist
-[x] Ubuntu server installed
-[x] SSH access confirmed

## Problems
See 'troubleshooting.md' for the first issues and resolution 


