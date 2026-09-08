Trevor Nugent
SEC - 335
Windows Privilege Escalation


# Submission Set One

Screenshot of WinPEAS banner:
<img width="1023" height="751" alt="Screenshot 2026-09-08 at 7 09 32 PM" src="https://github.com/user-attachments/assets/f8a092b3-5af5-4d67-9c88-f5f92ea905fb" />


Screenshot of output:
<img width="1569" height="837" alt="Screenshot 2026-09-07 at 10 45 34 PM" src="https://github.com/user-attachments/assets/4134f005-d23a-4c3c-87a4-1920beac3495" />

Commands used:
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Bypass -Force
mkdir WinPEAS
Add-MpPreference -ExclusionPath "C:\Users\champuser\WinPEAS"
curl -L -O https://github.com/...

Notes:
I did set the execution policy and checked it repeatedly, but could never get it to work without creating an exclusion zone. The file would simply get purged every few seconds.

