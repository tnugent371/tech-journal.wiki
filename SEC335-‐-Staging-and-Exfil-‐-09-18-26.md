Trevor Nugent
SEC 335
Staging and Exfil


# Task One

1) Outputs: https://github.com/tnugent371/tech-journal/tree/main/SEC335/enumeration  


2) 5 Additional commands:

LOLBin | Command | Information gathered | Why useful
-- | -- | -- | --
hostname.exe | hostname | Computer's hostname | Identifies the target system
query.exe | query user | Logged-in users/sessions | Shows who is currently using the system
driverquery.exe | driverquery /v | Installed drivers | Identifies hardware/software drivers
netstat.exe | netstat -abno | Connections + owning processes | Correlates network activity with processes
wevtutil.exe | wevtutil el | Windows event logs | Identifies available logging sources


3) Screenshot:
<img width="1550" height="1162" alt="Screenshot 2026-09-21 at 6 24 40 PM" src="https://github.com/user-attachments/assets/d88d0f74-8860-4976-b616-928da51edf20" />
Screenshot shows compressing the enumerations with 7zip, compress-archive, makecab, and tar.  

4) Enumeration Script: https://github.com/tnugent371/tech-journal/blob/main/SEC335/enumerate.ps1  

# Task Two

1) Meterpreter Session: 
<img width="1275" height="757" alt="Screenshot 2026-09-21 at 10 32 00 PM" src="https://github.com/user-attachments/assets/2c098781-c928-48db-9f21-35b4a63c2ab1" />

2) Successful Download: 
<img width="1282" height="803" alt="Screenshot 2026-09-21 at 10 57 50 PM" src="https://github.com/user-attachments/assets/59411375-2124-4367-b3f2-52e12659d0b7" />

3) ls -la:
<img width="657" height="309" alt="Screenshot 2026-09-21 at 10 58 45 PM" src="https://github.com/user-attachments/assets/eb277611-18ac-4ff5-93bf-b6d2f4083620" />
Does check out with the according windows files


