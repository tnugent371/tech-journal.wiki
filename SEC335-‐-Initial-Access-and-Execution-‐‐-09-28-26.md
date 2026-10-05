Trevor Nugent
SEC - 335
Initial Access and Execution


# Task One

1-3) https://drive.google.com/file/d/1YwggHe2bPKUl2CK2PVhfUgiLKSppMzfL/view?usp=sharing  

4) How does it achive code execution?: It uses words built in macro system to download a file from a server before running it to establish a connection.

5) MITRE ID: T1059.005

Q1) Why is the name significant?: Word automatically runs whatever macro has that name once the file is opened, so this script would run immediately if someone opened this word file.

Q2) How can organizations defend against these attacks?: Use attachment filtering so that no suspicious files with these macros attached are ever even downloaded, prevent macros from running entirely, or simply educate their employees better such that they know what to look out for.

# Task Two

1) https://drive.google.com/file/d/1jH7PCodyz2Vik9-PUqamkFEeZQbAyy85/view?usp=sharing

2) This attack achieves persistence by opening a shell session to an outside source and stays hidden by hiding itself within a typical non-malicious file.

3) T1195.002

Q1) Antivirus has a difficult time detecting backdoored software because it won't match any files already marked as viruses, and because it would need to scan the whole program, which can be quite large, to find a small bit of injected malicious code.

Q2) They could distribute this at scale primarily by compromising some typical distribution method for a given software.

Q3) Unsigned and unverified software makes it dramatically easier for backdoors such as this one to exist, and it makes it dramatically harder for a system to detect them.

# Task Three

