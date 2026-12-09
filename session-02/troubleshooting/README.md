## Troubleshooting initial set up

# Problem 1
1. Problem using ISO Ubuntu Image for virtual box on set up, no initialization - received error message 

# Solution
- researched what problem was
- had the wrong version for my machine, the AMD version and I needed the ARM version
- removed the old AMD version
- downloaded and added the new ARM version in VM settings
- rebooted VM

# Problem 2
2. First attempt using bash to SSH into VM failed
  - password was not working even after 3 times
  - error message: authenticity of host could not be established
  - tried again after I was sure the VM was finished loading
  - received an error message - REMOTE HOST IDENTIFICATION HAS CHANGED -

# What I did to fix it

Commands I ran: 
**IN UBUNTU VIRTUAL BOX CONSOLE:**

To confirm that sshd isn't set to 'passwordauthentication' as no

```
sudo sshd -T | grep -E "password authentication|kbdinteractive|permitrootlogin"
```
result: password authentication set to 'yes'


To confirm network IP address and interface from within VM
```
ip -br addr
```
result: the IP address is correct


To verify cryptographic identity of my server:
```
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```
the 2nd or 'new'  fingerprint key from the error message is correct


**IN MAC TERMINAL**

To remove the outdated host key

```
ssh-keygen -R 192.168.0.61
```

To re-try the SSH connection: 

```
ssh labuser@192.168.0.61
```

Output matches the fingerprint 

# Problem solved - SSH initiated

