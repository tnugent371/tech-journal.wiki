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