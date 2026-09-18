Trevor Nugent
SEC335
Living off the Land


# Task One: LOLBin Identification and Documentation

Binary: cmd.exe  
Path: C:\Windows\System32\cmd.exe  
Purpose: CLI Interpreter for commands and programs  
Abuse: Used to execute other utilities and discovery methods  
MITRe: T1059.003  

Binary: certutil.exe  
Path: C:\Windows\System32\certutil.exe  
Purpose: Manage/configure/troubleshoot certificates and keys  
Abuse: Can be abused to download and/or decode files  
MITRE: T1105  

Binary: dnscmd.exe  
Path: C:\Windows\System32\dnscmd.exe  
Purpose: DNS Server administration tools  
Abuse: Used to find used DNS zones and records  
MITRE: T1016  

Binary: ldifde.exe  
Path: C:\Windows\System32\ldifde.exe  
Purpose: Manage directory objects in AD DS  
Abuse: Used to find AD structure
MITRE: T1069.002

Binary: makecab.exe  
Path: C:\Windows\System32\makecab.exe  
Purpose: Compresses files to a .cab archive
Abuse: Compressing files before exfiltration   
MITRE: T1560.001  

Binary: net.exe  
Path: C:\Windows\System32\net.exe  
Purpose: Windows network/user/group/service administration  
Abuse: Can be used to find users, groups, and services
MITRE: T1087.001  

Binary: netsh.exe  
Path: C:\Windows\System32\netsh.exe  
Purpose: Manage the Windows firewall and networking  
Abuse: Inspect networking/firewall configuration and create prot proxies  
MITRE: T1090  

Binary: netstat.exe  
Path: C:\Windows\System32\netstat.exe  
Purpose: Display netowork connections and used ports  
Abuse: Used to identify active connections and assossiated processes  
MITRE: T1049  

Binary: ntdsutil.exe  
Path: C:\Windows\System32\ntdsutil.exe   
Purpose: Variety of database administration tools, useful for data recovery
Abuse: Can be used to steal AD database contents  
MITRE: T1003.003  

Binary: tasklist.exe  
Path: C:\Windows\System32\tasklist.exe   
Purpose: Lists running processes  
Abuse: Used to discover a detailed list of all running processes  
MITRE: T1057  

Binary: wevtutil.exe  
Path: C:\Windows\System32\wevtutil.exe  
Purpose: Manages and queries event logs  
Abuse: Can be used to query successful logons or clear logs among other things
MITRE: T1654

Binary: wmic.exe  
Path: C:\Windows\System32\wbem\wmic.exe  
Purpose: Deprecated tool to run commands through the WMIC utility
Abuse: Can be used for process creation and WMI queries
MITRE: T1047

-

-

Which LOLBin appears in both advisories?: WMIC, ntdsutil, netsh, PowerShell, certutil, dnscmd, ldifde, makecab, net, nltest, systeminfo, tasklist, wevtutil, and xcopy

Why do state-sponsored actors prefer LOLBins over custom malware?:  Malware is going to be quickly flagged in any competent system and likely won't run at all.  These are built in tools that won't be flagged but can still achive much the same goal.

What is the "living off the land" naming convention based on?: It is because these tools are already present where they are working, there is no need to bring anything into the system.  



# Task Two: 



Command: systeminfo  
Screenshot: 
<img width="1029" height="772" alt="Screenshot 2026-09-18 at 2 20 36 AM" src="https://github.com/user-attachments/assets/4ee63b4b-3747-4520-a34c-b1394b50659b" />
Revelation: This command provides essentially all the basic information you could want.  It shows the exact version you are on, which attackers could use for version specific exploits.  It shows your hostname and basic networking information.  It even shows what hardware you are using, which could be used for hardware specific exploitations.  
MITRE: T1082  

Command: ipconfig /all  
Screenshot: 
<img width="698" height="494" alt="Screenshot 2026-09-18 at 2 23 55 AM" src="https://github.com/user-attachments/assets/6f5a44bf-3586-44f5-8dba-f154f9afa474" />
Revelation: The addresses show where the machine sits on a network, along with the DNS and gateway it's pointing at.  This information could be used both to attack the gateway itself, or to try to place yourself between the device and gateway such to attack the networking system.  
MITRE: T1016  

Command: net user  
Screenshot:
<img width="653" height="184" alt="Screenshot 2026-09-18 at 2 25 55 AM" src="https://github.com/user-attachments/assets/1af7d553-9b0b-4636-a229-e9f04e5e3d46" />
Revelation: This command shows all user accounts on a device.  This shows the attacker potentially interesting account structure and would likely be used as a preliminary before running other more specific commands on the individual users to identify vulnerabilities.  In this case, there aren't many accounts and they are largely defaults, so there likely aren't any immediately abuseable vulnerabilities.
MITRE: T1087.001  

Command: quser  
Screenshot:
<img width="674" height="89" alt="Screenshot 2026-09-18 at 2 27 10 AM" src="https://github.com/user-attachments/assets/6a3b9937-9e48-483b-83f5-0161709e3e50" />
Revelation: This command shows all users currently logged in.  Primarily useful to determine if this machine has any other current users that might immediately notice whatever you might be doing to the machine.
MITRE: T1033

Command: tasklist /v  
Screenshot:
<img width="1032" height="778" alt="Screenshot 2026-09-18 at 2 28 25 AM" src="https://github.com/user-attachments/assets/076d2016-0163-46b4-b076-4d4a50f4478e" />
Revelation: Tasklist shows all currently running processes and who owns them.  Could be useful to see a list of possible anti virus or otherwise protective services and who owns them to allow you to shut them down.  
MITRE: T1057  

Command: netstat -ano  
Screenshot:
<img width="678" height="749" alt="Screenshot 2026-09-18 at 2 30 43 AM" src="https://github.com/user-attachments/assets/da228522-5c3e-41b8-b667-61fb5e1dc05b" />
Revelation: Shows all active network connections, their state, the attached process, and with who/what ip they're communicating.  Could be used to determine how deeply this device is being monitored, to figure out what devices are linked togeather in one way or another, or to use to execute a MITM attack.  
MITRE: T1049  

Command: netsh interface portproxy show all  
Screenshot:
<img width="449" height="77" alt="Screenshot 2026-09-18 at 2 37 05 AM" src="https://github.com/user-attachments/assets/6313375f-6be1-455f-a915-9d4c6588d292" />
Revelation: To my understanding, this command would typically show any ports that redirect to another.  In this case, this machine has little on it and no reason to use this, so there aren't any.  However, an attacker might be able to use this to find forwarded traffic where the host its directing to could be important or the traffic itself could be.  Additionally, these ports might be less hardened than others on the system and it may be simpler to direct traffic through them.  
MITRE: T1090  

Command: wmic volume list brief   
Screenshot:
<img width="983" height="127" alt="Screenshot 2026-09-18 at 2 40 15 AM" src="https://github.com/user-attachments/assets/93b33277-8839-495c-b96d-d6c1922631a1" />
Revelation: Shows the various drives that my device has.  In my case, it shows two seperate drives, the basic C drive as well as one with an ID of sorts marked as System Reserved that I imagine must be the OS itself?  Regardless, this information could be used by attackers to help determine where important information might be stored.  For example if a device has multiple drives and one is explicitly labeled for database use, then the attacker may specifically target that drive.  
MITRE: T1082


-

-


Which binary revealed the most useful information for lateral movement?: If by lateral movement you mean within the network, then ipconfig /all was the definite winner.  It showed all the IPs used in any contexts and what contexts.  I imagine in a more established and active network netstat -ano might show more, but for one this simple ipconfig /all and a simple ping would likely be the most helpful.  

Which binary's output would be most suspicious to a defender?: Of these, I think the wmin volume list would be the most immediately suspicious.  It's an odd way to get your volumes for a typical user, and reveals information that could make it dramatically easier to find more hidden information and drives.  

Why might a threat actor use wmic.exe instead of PowerShell for system queries?: WMIC is a built in tool with many of the queries that you would likely otherwise need a seperate powershell script for.  Additionally, I believe WMIC produces less obvious logs than powershell otherwise would.  

# Task Three:
