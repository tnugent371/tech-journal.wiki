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


# Task Three

1) Decompression Video: https://drive.google.com/file/d/1nmszJaW1-EWciF_nrLYeqBThUQ1bsGzX/view?usp=sharing

2) Readble File Screenshots:
<img width="1745" height="967" alt="Screenshot 2026-09-22 at 6 07 35 PM" src="https://github.com/user-attachments/assets/2b4f1fb3-b613-409a-ad88-1ca63721f0c9" />
Screenshot shows 01_user.txt readable from .tar
<img width="1851" height="1036" alt="Screenshot 2026-09-22 at 6 08 18 PM" src="https://github.com/user-attachments/assets/8f8ef7da-70bc-4474-b6ac-b04a328d7707" />
Screenshot shows 01_user.txt readable from .zip
<img width="1852" height="950" alt="Screenshot 2026-09-22 at 6 09 00 PM" src="https://github.com/user-attachments/assets/5113b05f-3f53-4acd-8966-48711cbec741" />
Screenshot shows 01_use.txt readable from .cab
<img width="1846" height="970" alt="Screenshot 2026-09-22 at 6 09 39 PM" src="https://github.com/user-attachments/assets/f34e9c80-24f2-4637-b039-ff7d4bce979e" />
Screenshot shows 01_user.txt readable from .7z

3) Which archive format produced the smallest file?: 7zip

4) Which compression tool was easiest to use?: The basic zip.  It's a format usable by default on all major OSes and didn't need installation.


# Task Four

1) I was unable to get dnscat2 to work due to a ruby error just trying to run it that a friend of mine says she didn't have.  And I could not for the life of me get ptunnel to compile properly.  I do want to figure this out, but I have decided to try again at a later date, likely Wednesday, in favor of sleep.

