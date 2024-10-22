Lets go through lab 8.2:

First, for deliverable 1,

I needed to login to sec335-rocky from kali using ssh and my cyber.local credentials

EXAMPLE: - ssh amin.daoudi@cyber.local@10.0.17.200

(Enter password for cyber.local)
![image](https://github.com/user-attachments/assets/139b4380-4b9b-4570-8668-62cefc870de9)

Next I did the nc command: nc -nlvp 4449 then login to cyber.local account and run Wireshark when all this is happening.

next, find a tcp packet using port 4449 and right click on the packet > follow > tcp and then you should get something like this:
![image](https://github.com/user-attachments/assets/14c213e6-cec2-4e41-b268-71693b032b18)

For deliverable 2 I needed to create another php file in ftp 10.0.5.25 > cd upload> add new php file name. Once added then run the nc command again on 1 terminal tab and on another tab type out weevely http://10.0.5.25/upload/(php file name) (password)

![image](https://github.com/user-attachments/assets/5ea47d57-aa2b-4ae9-9f39-5d1e19e251ac)

For deliverable 3 head over to your windows VM and open up powershell. I though using powershell as an administrator helps a lot for this part.

I first disabled windows defender both public and private then on pwoershell disable AV protection by running the command
-Set-MpPreference -DisableRealtimeMonitoring $true

after this open CMD we need to run this command to connect to out kali listening using NC command.

![image](https://github.com/user-attachments/assets/0dcf8087-8d7c-43d0-8d2f-404740880127)

Once that is done, you should on kali see you're connected to your windows machines powershell.

Deliverble 4:
![image](https://github.com/user-attachments/assets/605d97d0-9b47-46fd-b1a1-af59444a52e8)


