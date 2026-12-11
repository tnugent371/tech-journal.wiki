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
The PAC claims identity of user  

# Access

<img width="1277" height="297" alt="Screenshot 2026-12-11 at 1 08 04 PM" src="https://github.com/user-attachments/assets/02c54f2c-a113-46bc-9341-65db90f5ce70" />  

<img width="1716" height="801" alt="Screenshot 2026-12-11 at 1 11 58 PM" src="https://github.com/user-attachments/assets/70d05c08-f735-485f-87c4-a8a6b318ac7c" />  

# Password Cracking

<img width="1842" height="1033" alt="Screenshot 2026-12-11 at 1 16 03 PM" src="https://github.com/user-attachments/assets/ab010462-c970-409d-8a12-644fdb2faf82" />  

<img width="1839" height="518" alt="Screenshot 2026-12-11 at 1 16 18 PM" src="https://github.com/user-attachments/assets/b495e69a-e72d-4995-95c3-f893b03ce0ff" />  

# DCSync

<img width="1235" height="487" alt="Screenshot 2026-12-11 at 2 03 48 PM" src="https://github.com/user-attachments/assets/dc210cb0-ec94-478b-aba2-d90608cd0aa3" />  

7. 
<img width="1169" height="471" alt="Screenshot 2026-12-11 at 2 10 36 PM" src="https://github.com/user-attachments/assets/e828aed0-28dc-4b25-9b37-68bbb0540340" />  

DCSync would otherwise be fully normal traffic from an AD client but in this case is being abused for information.  

# Golden Ticket