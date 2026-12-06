# Room 404
firstly, start both the attack and lab machine. 
They already gave us the ip address of the target, so we can use that
now, open the terminal on the attackbox and use nmap to scan for open ports
<img width="1248" height="818" alt="image" src="https://github.com/user-attachments/assets/44216665-4c70-4789-a4b8-b2862fb07ec7" />
we can see that the port 8080/tcp and 22/tcp is open. We can use the port 8080. Also , the nmap revealed that there is an accessible git directory
open fire fox and type"http://10.49.188.160:8080"
<img width="1266" height="1064" alt="image" src="https://github.com/user-attachments/assets/1c3089e2-4221-490f-ac3b-2733990bdde3" />
that has let us open the website, however, this is just the front. Now, try searcing on firefox with this instead"http://10.49.188.160:8080/.git/"
<img width="1265" height="609" alt="image" src="https://github.com/user-attachments/assets/d0d7d53d-baaa-4e6a-b988-9039e9dcc767" />
this result indicate that the git directory is publicly reachable
Now, we can recreate the directory locally by using git-dumper
First, we will install git-dumper
<img width="915" height="727" alt="image" src="https://github.com/user-attachments/assets/4069476c-9e3a-4d47-b01c-a9b66e8dcd1e" />

Now, dump the remote repository
<img width="1120" height="861" alt="image" src="https://github.com/user-attachments/assets/f34cc940-2951-40da-a150-a390f18eca37" />
This will take all objects and branch or commit histories from the web server into a local directory instead, which is ./dump

Now we can navigate into the local directory
<img width="1157" height="813" alt="image" src="https://github.com/user-attachments/assets/908d7a5d-88ad-4513-9fd3-dcd70dba9d3e" />
Using the git log command, we can review the detailed patch history. This allows us to see the hidden flag, Which is " THM{byt3_l0tus_n3v3r_f0rg3ts} "
