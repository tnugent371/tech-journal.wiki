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
Get-FileHash .\winPEASx64.exe

Notes:
I did set the execution policy and checked it repeatedly, but could never get it to work without creating an exclusion zone. The file would simply get purged every few seconds.

What hash algorithm does WinPEAS use for verification? What is the file hash?:
WinPEAS has its sha256 has listed on github.  A file hash is a unique string created from a file to determine if that file has been altered, if the hash matches, then it is (should be) the same file.  I'm assuming this question isn't directly asking me to paste the hash, but I did crosscheck against the one listed on github to the file on my VM and they matched.

What does the RED/YELLOW/GREEN color coding indicate?
Green means something is enabled properly or well configured.
Yellow is simply a link
Red is realistically the important one, as it means something is misconfigured or insecure

How long did the full scan take? What factors affect scan duration?:
The scan only took about a minute.  But I'd imagine the number of files, users, the number of seperate connected drives, and possibly the number of routes into the wider internet could effect the scan time.  Likely system resources too.



# Submission Set Two

