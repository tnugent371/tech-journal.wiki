Trevor Nugent  
SEC - 335  
Linux Enumeration (LoLBINS)  



# Phase One: 32 Commands

1. Current user, groups, privs  
Command: id  
<img width="1864" height="132" alt="Screenshot 2026-10-29 at 5 25 18 AM" src="https://github.com/user-attachments/assets/37046f96-67fc-4916-8019-562a37d4a77c" />  
Info: Shows the current username, ID(s), groups, and sudo perms.  If you see a group named similar to administrator, root, etc. it may indicate the user has elevated access.  In this case, champuser is in multiple groups of the sort: adm, sudo, and lpadmin.  If an attacker saw this, the system is already as good as gone.  
MITRE: T1033  

2. Running processes  
Command: ps aux  
<img width="1562" height="642" alt="Screenshot 2026-10-29 at 5 29 18 AM" src="https://github.com/user-attachments/assets/c9d5c4bc-1ce6-4f4b-9845-50d2de69d0e9" />  
Info: Shows process owners, IDs, resource use, etc.  This could reveal active applications, imoirtant or possibly vulnerable services, scripts, and security tools.  As this VM is largely unused it's mostly just basic default programs, but it could reveal very valuable information.  
MITRE: T1057  

3. Open network sockets and connections  
Command: ss -tulpen  
<img width="1422" height="642" alt="Screenshot 2026-10-29 at 5 33 01 AM" src="https://github.com/user-attachments/assets/6dac06da-adcc-445d-a092-bf9ab4426e7a" />  
Info: Shows listening ports, active connections, and essentially any other outside connections.  Would be incredibly useful when trying to move to another device within the network or trying to figure out possible methods of exfiltration.  
MITRE: T1049  

4. Running services  
COmmand: systemctl list-units --type=service --state=running  
<img width="1301" height="875" alt="Screenshot 2026-10-29 at 6 06 08 AM" src="https://github.com/user-attachments/assets/331de1ae-0ed9-4bf8-969f-d277cb740ad7" />  
Info: Lists active system services, which is largely where essentially everything of importance lives to my knowledge.  Would likely show databases, monitoring tools, and the likes.  Would very likely just tell any given attacker exactly what to go looking for on the system.  
MITRE: T1007  

5. All local user accounts  
Command: getend passwd  
<img width="630" height="600" alt="Screenshot 2026-10-29 at 6 20 20 AM" src="https://github.com/user-attachments/assets/e5df4c08-35ac-4017-bdd5-f28385458dd4" />  
Info: Lists all users along with their home directory and related if login is permitted.  
MITRE: T1087.001  

6. All local groups  
Command: getent group  
<img width="367" height="571" alt="Screenshot 2026-10-29 at 6 25 31 AM" src="https://github.com/user-attachments/assets/677fb693-4ebe-478b-bd4a-e61a01855b4d" />  
Info: Displays all groups along with their members.  Less useful than directly accessing root/sudo/wheel, but if you are trying to access a specific file or part of the device, then knowing what users are in the group with access will likely give you a simpler attack than trying to get access to a full sudo account.  
MITRE: T1069.001  

7. Useres in admin/sudo  
Command: getent group sudo  
<img width="217" height="119" alt="Screenshot 2026-10-29 at 6 22 52 AM" src="https://github.com/user-attachments/assets/454627b7-cfd5-4ccc-b26b-7117cdb66019" />  
Info: Displays all users in sudo.  Largely would just be useful in order to determine who to target as an attacker.  
MITRE: T1069.001  

8. Network config  
Command: ip address show  
<img width="825" height="294" alt="Screenshot 2026-10-29 at 6 28 08 AM" src="https://github.com/user-attachments/assets/9c10c5e6-6be0-49f3-9ca0-cb07d8b200ff" />  
Info: Essentially shows all the basic networking info for a given device.  Their address, gateway, mac address, and various state info.  I'd imagine an attacker would likely know the address of the mcahine they are on already, so this would likely be more useful in finding the mac address or gateway for an attack using or targeting either one.  
MITRE: T1016  

9. Firewall policies  
Command: sudo iptables -S  
<img width="598" height="102" alt="Screenshot 2026-10-29 at 6 30 50 AM" src="https://github.com/user-attachments/assets/6d9bdae0-0eee-4197-8681-cc065e9257db" />  
Info: Displays the various ingress and egress rules for a device.  It does require sudo permissions to even see, so it likely wouldn't be that useful until you have full access and are then trying to exfiltrate whatever you might have gathered.  
MITRE: T1562.004  

10. ARP table  
Command: ip neigh show  
<img width="431" height="144" alt="Screenshot 2026-10-29 at 6 42 40 AM" src="https://github.com/user-attachments/assets/e83c1c06-cb4a-4a50-be4e-7396d19e9884" />  
Info: Displays the arp table from this device.  This could be useful for determining who this device has previously interacted with on the network and determining what lateral movement is definitively possible.  
MITRE: T1016  

11. SMB sessions  
Command: sudo smbstatus  
<img width="1107" height="240" alt="Screenshot 2026-10-29 at 6 44 32 AM" src="https://github.com/user-attachments/assets/a5f337d2-7f99-49f6-88c8-c4a5c3562a89" />  
Info: If samba were in use I imagine it would show all the devices this DC has control over and is managing.  As is, it's entirely empty and has no useful info.  If it were filled, then it would tell an attacker what data they are looking for and what devices are connected to this one.  
MITRE: T1135  

12. System information  
Command: uname -a  
<img width="870" height="85" alt="Screenshot 2026-10-29 at 6 46 28 AM" src="https://github.com/user-attachments/assets/0ac9f0d1-c7d9-43a1-99d7-2f130efa957d" />  
Shows basic information on the current device.  Architecture, OS, version, last system update date, etc.  Largely would just be useful for determining what methods of attack and what scripts will work on this device.  
MITRE: T1082  

13. Sudo privileges  
Command: sudo -l  
<img width="591" height="223" alt="Screenshot 2026-10-29 at 6 47 56 AM" src="https://github.com/user-attachments/assets/9fc1e9c6-5b35-4516-911d-d542cbe44026" />  
Info: I believe shows what sudo perms the current user has?  Would be useful for determining if an account has any elevated priviledges that could be abused to open a fully elevated session.  Though, in this case, champuser simple has full permissions.  
MITRE: T1548.003  

14. Sessions and history  
Command: w  
<img width="776" height="113" alt="Screenshot 2026-10-29 at 6 50 29 AM" src="https://github.com/user-attachments/assets/2efffbff-1ce0-4219-8e35-a3d2d76ed529" />  
Info: Shows recent logins, if they're still logged in, and exactly when they logged in.  Could be useful for determining if you need to be wary of other current users or possibly if there might be a way to get into a different account already logged in.  
MITRE: T1033  

15. Shell history  
Command: history  
<img width="566" height="258" alt="Screenshot 2026-10-29 at 6 52 19 AM" src="https://github.com/user-attachments/assets/5c52ebd7-d389-4771-bfe7-f0e2235c6c05" />  
Info: May show typical habits for a user/device or even paths to executables that could be of use.  In my case, it just shows the start of the lab with msfvenom.  
MITRE: T1552.003  

16. Environment variables & process environment  
Command: env  
<img width="664" height="400" alt="Screenshot 2026-10-29 at 6 55 25 AM" src="https://github.com/user-attachments/assets/3440c537-cda0-426e-9318-c5c0583352c4" />  
Info: Environment variables could contain revealing configs or otherwise useful information.  Of course, mine is simply the defaults.  
MITRE: T1082  

17. SUID and SGID binaries  
Command: find / -perm -4000 2>/dev/null  
<img width="392" height="308" alt="Screenshot 2026-10-29 at 6 58 06 AM" src="https://github.com/user-attachments/assets/6d03f0a5-460a-41b6-b9d4-0128160c8b6a" />  
Info: Shows all files with permissions specified to a given user or group.  Could be useful in finding improperly assigned permissions, though it doesn't inherently mean the files are vulnerable or useful.  In my case they are all simply default files with permissions specific to a given service.  
MITRE: T1068  

18. File capabilities  
Command: sudo getcap -r / 2>/dev/null  
<img width="976" height="131" alt="Screenshot 2026-10-29 at 7 03 24 AM" src="https://github.com/user-attachments/assets/20f5f6e2-0065-4bc0-840c-7c6245033511" />  
Info: Shows executables with assigned Linux permissions/capabilities.  These could be files that will allow for elevation if permissions are improperly assigned.  Mine are just a few basic networking tools that appear to have networking settings here.  
MITRE: T1068  

19. Cronjobs  
Command: crontab -l  
<img width="240" height="66" alt="Screenshot 2026-10-29 at 7 05 51 AM" src="https://github.com/user-attachments/assets/918d5092-3cac-420f-a988-d5cdab762205" />  
Info: Shows the current users cronjobs.  Could be very useful if the user has control over an elevated job.  In my case, I've deleted the cron jobs I made for previous labs so there's nothing here.  
MITRE: T1053.003  

20. Installed security tools  
Command: ps aux  
<img width="1018" height="431" alt="Screenshot 2026-10-29 at 7 07 35 AM" src="https://github.com/user-attachments/assets/c1d2d061-35e6-4f43-926e-4a84e4cd0285" />  
Info: Shows process owners, IDs, resource use, etc.  This could reveal active applications, imoirtant or possibly vulnerable services, scripts, and security tools.  As this VM is largely unused it's mostly just basic default programs, but it could reveal very valuable information.  
MITRE: T1057  

21. Installed software inventory  
Command: dpkg-query -W  
<img width="402" height="568" alt="Screenshot 2026-10-29 at 7 08 44 AM" src="https://github.com/user-attachments/assets/629e7571-9d90-4504-ab3b-d170746169bc" />  
Info: Lists installed software.  Very long so likely would need some way to parse it automatically, or at least know what to look for (I don't) but you could very much use it to look for outdated software with specific security flaws you know how to exploit.  
MITRE: T1518  

22. Kernel info  
Command: uname -a  
<img width="829" height="74" alt="Screenshot 2026-10-29 at 7 10 37 AM" src="https://github.com/user-attachments/assets/6df6ae01-782c-4599-8eef-0a031ac58574" />  
Shows basic information on the current device.  Architecture, OS, version, last system update date, etc.  Largely would just be useful for determining what methods of attack and what scripts will work on this device.  
MITRE: T1082  

23. Mounted filesystems  
Command: findmnt  
<img width="1272" height="529" alt="Screenshot 2026-10-29 at 7 20 18 AM" src="https://github.com/user-attachments/assets/3e1aeadf-c71b-499a-914b-7478170fe27c" />  
Info: Shows mount sources, types, and general info.  Could be useful for finding important information on a device that would likely be sectioned off and otherwise could be difficult to find.  
MITRE: T1082  

24. SSH keys & config  
Command: ls -al ~/.ssh  
<img width="579" height="176" alt="Screenshot 2026-10-29 at 7 24 40 AM" src="https://github.com/user-attachments/assets/a653ee24-6a47-4571-bddc-5f4648a9118d" />  
Info: Shows any ssh keys saved to the device.  I have none here, but they could be incredibly useful as they'd simply let you into another device free of charge if any were left behind unprotected.  
MITRE: T1552.004  

25. Password hash store permissions/readability  
Command: ls -l /etc/passwd  
<img width="440" height="90" alt="Screenshot 2026-10-29 at 7 56 03 AM" src="https://github.com/user-attachments/assets/2e5a44ee-03fa-4868-9216-42f321348f87" />  
Info: Checks the permissions on the password file to determine if it might be tamperable.  
MITRE: T1003.008  

26. Authentication events  
Command: sudo journalctl --since '7 days ago'  
<img width="921" height="303" alt="Screenshot 2026-10-29 at 7 57 53 AM" src="https://github.com/user-attachments/assets/28eae639-dcde-4c6e-b3f0-421f71c0ee93" />  
Info: Shows recent login attempts.  As it requires sudo to view I doubt it would be wildly useful, but it could be additional information to exfil I suppose.  
MITRE: T1078  

27. Running containers and runtime socket permissions  
Command: docker ps -a  
<img width="460" height="106" alt="Screenshot 2026-10-29 at 7 59 54 AM" src="https://github.com/user-attachments/assets/ae5feccd-41f7-4f49-bc91-3f698bba2dc3" />
Info: I can't think of a major container software I'd have installed on this VM and see no reason to fully install one.  However, many large environments are run using docker, and if an attacker can see what is being run then they can see if they might have any control over it as well as what exactly they're targeting for how they might gain control over it.  
MITRE: T1609  

28. SELinux or AppArmor status  
Command: getenforce  
<img width="220" height="66" alt="Screenshot 2026-10-29 at 8 02 17 AM" src="https://github.com/user-attachments/assets/e3dcd76e-7d68-44db-934f-e77abb526325" />  
Info: Just checks the state of this one setting.  However, if it is enabled (mine isn't) the methods of attack someone would have to use would be entirely different, as it would mean that even root cannot access many files on the device.  
MITRE: T1562.001  

29. Exported NFS/network shares  
Command: cat /etc/exports  
<img width="377" height="75" alt="Screenshot 2026-10-29 at 8 06 34 AM" src="https://github.com/user-attachments/assets/5f31f5b8-9710-438f-b47c-2f15aa102750" />  
Info: I don't seem to have this file, I believe because it's samba related and that's been unused on this VM.  Regardless, when present it would show various samba settings that could potentially expose an attack vector for an attacker to use.  
MITRE: T1135  

30. Hostname, FQDN, and domain membership  
Command: hostnamectl  
<img width="553" height="338" alt="Screenshot 2026-10-29 at 8 10 13 AM" src="https://github.com/user-attachments/assets/8719616e-3845-4eae-9271-839fa9924fa6" />  
Info: Displays various information about the device.  Useful for determining the architecture and os version for any version specific exploits.  
MITRE: T1082  

31. World-writable files/directories in system locations  
Command: find /etc /usr/local /opt /var/tmp /tmp -xdev \( -type f -o -type d \) -perm -0002 -print 2>/dev/null  
<img width="914" height="203" alt="Screenshot 2026-10-29 at 8 17 10 AM" src="https://github.com/user-attachments/assets/15427d0e-199a-44c9-a05c-4a2eb5fe71eb" />  
Info: Shows any files world-writable in locations the system might use.  Could potentially show broken permissions that would allow a user to write code system would run as a way to promote themselves to root.  
MITRE: T1222.002  

32. Files opened by processes, including deleted files  
Command: sudo lsof -nP +L1  
<img width="1074" height="329" alt="Screenshot 2026-10-29 at 8 19 15 AM" src="https://github.com/user-attachments/assets/08bab1da-3015-4ebd-9406-6dde0c6f41df" />  
Info: This command looks for deleted files still being referenced by processes.  This would potentially allow the file location to be overwritten with an attackers code to be run and executed as system.  
MITRE: T1083


# Phase Two: 5 Custom Commands

1. Command: lsblk -f  
<img width="777" height="181" alt="Screenshot 2026-10-29 at 8 35 39 AM" src="https://github.com/user-attachments/assets/85202e97-bdc8-4133-ae20-1732c2334cf6" />  
Info: Lists block devices, partitions, and the like.  Can be useful to identify parts of a system and map it out to a greater degree.  

2. Command: lsmod  
<img width="564" height="459" alt="Screenshot 2026-10-29 at 8 37 10 AM" src="https://github.com/user-attachments/assets/86103c31-5171-4138-83b3-08143d630fcf" />  
Info: Lists loaded modules and what each is used for, which could be used to aid in planting a payload for the system to execute for elevation.  

3. Command: sudo lsof -nP -i  
<img width="926" height="437" alt="Screenshot 2026-10-29 at 8 39 50 AM" src="https://github.com/user-attachments/assets/221b2390-d2c0-487c-9065-a3756a3033d0" />  
Info: Displays used ports along with what process and user are using them and the IP it is communicating with (if any).  Could be useful to look for specific packets and communications.  

4. Command: cat /etc/hosts  
<img width="558" height="215" alt="Screenshot 2026-10-29 at 8 41 49 AM" src="https://github.com/user-attachments/assets/cb1557ec-55a1-477d-91f5-04ba5d1b50b2" />  
Info: Shows static host mappings.  Interestingly, this device marks itself as WIN-something, which I'm not sure why it would be marked that way given it's linux, I have to imagine it just stands for something else I'm not thinking of.  

5. Command: systemctl cat httpd (or cat any service name)  
<img width="468" height="462" alt="Screenshot 2026-10-29 at 8 44 50 AM" src="https://github.com/user-attachments/assets/54d748e8-4b62-42c7-a891-452efdfccb85" />  
Info: Shows the config for a given service.  Could be useful in determining any standout config components that could be useful in attacking a system.  


# Phase Three: Linux Compression

1. TAR
<img width="444" height="117" alt="Screenshot 2026-10-29 at 9 06 11 AM" src="https://github.com/user-attachments/assets/8c82c039-1c06-45cc-a03f-f508abed3a15" />

2. GZIP
<img width="459" height="171" alt="Screenshot 2026-10-29 at 9 07 18 AM" src="https://github.com/user-attachments/assets/cc8f7ed3-cf4f-4db2-a1a1-aefe7f24185c" />

3. ZIP
<img width="426" height="113" alt="Screenshot 2026-10-29 at 9 08 19 AM" src="https://github.com/user-attachments/assets/39c3b700-89f3-4695-91b5-3fd8a15fc252" />


4. 7z
<img width="439" height="168" alt="Screenshot 2026-10-29 at 9 10 05 AM" src="https://github.com/user-attachments/assets/18c816d2-e3a6-4a31-b4dc-a73f88972824" />

# Phase Four: Script

https://github.com/tnugent371/tech-journal/blob/main/SEC335/linux_lolbin_enumeration.sh