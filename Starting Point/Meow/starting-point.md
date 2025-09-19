# Machine: / Lab:Meow
# Date: 2025-9-1
## Commands and Expected Output
1.Command:
'''bash
nmap -sC-sV ip/24
Expexted Output:
 22/tcp open ssh
 23/tcp open telnet
...Notes...:i found telnet during my scan not your output could be
 different
2.Command:
  telnet ip 23
Expected Output:
   Trying ip...
   Connected to ip 
   Escape character is '^]'.
   login:
Notes:
.Connected to telnet on port 23
.Afrter login. ran ls (or similar commands to locate flag
.Retrived the flag succesfuly (details hidden to be ethical )
   

 
