Trevor Nugent  
SEC - 335  
Attacking AD

# Setup 
  
Kali VM has proper connectivity  

<img width="474" height="341" alt="Screenshot 2026-12-11 at 12 28 16 PM" src="https://github.com/user-attachments/assets/23b86d45-8ee8-49e6-bdf5-4e7c24c3d373" />  

Kerberos enables ticket based requests and attacks  
LDAP allows for enumeration into the AD itself  
SMB allows for file sharing and remote access  

<img width="214" height="70" alt="Screenshot 2026-12-11 at 12 29 27 PM" src="https://github.com/user-attachments/assets/427f1bf6-16cf-4a1a-9313-23295d7dc530" />  

IP set properly  

<img width="633" height="800" alt="Screenshot 2026-12-11 at 12 59 01 PM" src="https://github.com/user-attachments/assets/c700fae7-9bb9-491d-8218-3c0d041717c1" />  
The PAC inside each ticket claims the identity of the user  

# Access

<img width="1277" height="297" alt="Screenshot 2026-12-11 at 1 08 04 PM" src="https://github.com/user-attachments/assets/02c54f2c-a113-46bc-9341-65db90f5ce70" />  
Gained access thru msfvenom  

<img width="1716" height="801" alt="Screenshot 2026-12-11 at 1 11 58 PM" src="https://github.com/user-attachments/assets/70d05c08-f735-485f-87c4-a8a6b318ac7c" />  
A reverse paload doesn't need inbound, only outbound, which allows it to get past many firewall configs.  This can be fixed largely with stricter outbound rules, which should be in place regardless.  

# Password Cracking

<img width="1842" height="1033" alt="Screenshot 2026-12-11 at 1 16 03 PM" src="https://github.com/user-attachments/assets/ab010462-c970-409d-8a12-644fdb2faf82" />  
Rubeus gives the hashes  

<img width="1839" height="518" alt="Screenshot 2026-12-11 at 1 16 18 PM" src="https://github.com/user-attachments/assets/b495e69a-e72d-4995-95c3-f893b03ce0ff" />  
john cracks the hashes  

the KDC encrypts the data it sends but never actually checks that the requesting user should be allowed to get it, so it can be used to get data to then be cracked.  

# DCSync

<img width="1235" height="487" alt="Screenshot 2026-12-11 at 2 03 48 PM" src="https://github.com/user-attachments/assets/dc210cb0-ec94-478b-aba2-d90608cd0aa3" />  

<img width="1169" height="471" alt="Screenshot 2026-12-11 at 2 10 36 PM" src="https://github.com/user-attachments/assets/e828aed0-28dc-4b25-9b37-68bbb0540340" />  
Extracted keys later used for silver and gold tickets  

DCSync would otherwise be fully normal traffic from an AD client, but in this case is being abused for information.  

# Golden Ticket

<img width="1280" height="441" alt="Screenshot 2026-12-11 at 6 53 54 PM" src="https://github.com/user-attachments/assets/1fb4156c-1f65-4f72-8214-c31d1c487641" />  
<img width="1281" height="555" alt="Screenshot 2026-12-11 at 6 54 51 PM" src="https://github.com/user-attachments/assets/9a0dfa52-2386-46b7-93a2-c23240a6bdc8" />  
<img width="1112" height="128" alt="Screenshot 2026-12-11 at 7 01 05 PM" src="https://github.com/user-attachments/assets/af7ffcda-cd74-4b81-b83c-e8e8a1765eef" />
Could not get this to fix

Interesting with golden tickets is the signature isn't tied to account password, so the user or admin resetting the password would do nothing.

# Silver Ticket

<img width="1283" height="565" alt="Screenshot 2026-12-11 at 7 12 36 PM" src="https://github.com/user-attachments/assets/9ab5baea-cfcc-48e7-96ff-e5e83e37cbbb" />

Much stealthier and harder to notice than the gold ticket method becuse it never touches the KDC.

# Injection

<img width="1504" height="694" alt="Screenshot 2026-12-11 at 7 27 45 PM" src="https://github.com/user-attachments/assets/9289a732-c46b-490b-b436-7a5b6eee5782" />
<img width="1261" height="309" alt="Screenshot 2026-12-11 at 7 30 45 PM" src="https://github.com/user-attachments/assets/cc62301e-f805-46a1-a96c-8eab065321d5" />

Because this uses golden.txt I believe you are forced to create data that could then be found later by the blue team.
Main fix would be scanning ticket caches for what shouldn't be there.

# Post Exploit

<img width="1024" height="209" alt="Screenshot 2026-12-11 at 7 32 30 PM" src="https://github.com/user-attachments/assets/1176d0c4-475d-4c19-a9b3-c8e235d66c28" />

Now the backdoor is a domain admin where it doesn't matter if they change the password.

| Action | Objective | Primary artifact |
|---|---|---|
| ws08backdoor created | persistence | 4720 |
| Added to Domain Admins | privilege | 4728 / 4732 |
| WindowsUpdateCheck task on DC | persistence | 4698 |

# Pass the Hash

<img width="1501" height="280" alt="Screenshot 2026-12-11 at 7 44 13 PM" src="https://github.com/user-attachments/assets/1f573c4f-2df4-47db-9df1-c7b8feac9676" />

The hash can be used as a key that can be used repeatedly.  However, since the hash is derived from the password this will break on a password change.

# Detection

---- Golden Tickets  

- Idea: A forged TGT makes a service request from a user that doesn't typically has a prior one and will usually have odd or impossible details, such as a 10 year ticket window  
- Query: EventCode=4769 TargetUserName=Administrator  
- Tuning: A real ticket should always make a 4768 then 4769 and have more typical details.  

---- DCSync  

- Idea: Typical use creates a 4662 event  
- Query: EventCode=4662 (Properties="*1131f6ad-9c07-11d1-f79f-00c04fc2dcd2*" OR Properties="*89e95b76-444d-4c62-991a-0facbeda640c*")  
- Tuning: This would likely be too restrictive so watch actual traffic, use this as a base, and whitelist from there

# Attack Chain Summary

| # | Phase | Result |
|---|---|---|
| 1 | Initial access | RAT on ws08-win11 → code execution as WS08\Docker |
| 2 | Credential access | Kerberoast + crack → svc_backup:trustno1!, a Domain Admin |
| 3 | Credential access | DCSync as svc_backup → krbtgt + WS08-DC$ + every hash |
| 4 | Privilege / persistence | AES256 Golden Ticket → domain Administrator; Silver Ticket → stealth service access |
| 5 | Lateral movement | Pass-the-Ticket injection and Pass-the-Hash → the DC |
| 6 | Persistence | Backdoor Domain Admin account + SYSTEM scheduled task on the DC |

One account with a weak password and excessive privileges essentially allowed access to the domain in its entirety, including planting backdoors.  The first worry should really be fixing accounts to be less easy to hack into, then the second to fix their priviledges so that the entire domain isn't done for if one is compromised.





