Nmap commands used:

sudo nmap 10.0.17.180 -p 3389 
sudo nmap 10.0.17.180 -p 3389 -A
sudo nmap 10.0.17.180 -p 3389 -sV
sudo nmap 10.0.17.180 -p T:1-6000
sudo nmap 10.0.17.180 -p T:1-6000 -sV
sudo nmap 10.0.17.180 -p T:1-6000 -A


Reflection:

Using Nmap in this lab was a great learning experience. I learned a lot. In order to open my ports on my windows machine, I navigated to my windows defender firewall with advanced settings and I had to add a new rule. Selected port then manually added port 445, 135 and 139. After that, my nmap commands were working successfully. 