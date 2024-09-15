Reflection.

sudo nmap -Pn --open 10.0.5.0/24 -p T:53 -oG dns-server.txt

cat dns-server.txt

cat dns-server.txt | grep -v Nmap | grep -v / | awk '{print $2}'

![image](https://github.com/user-attachments/assets/798c94ed-7bc5-4de7-bc30-cd75ef97b4e2)

![image](https://github.com/user-attachments/assets/816a4381-fc7b-498e-b7c1-18592e20823a)

![image](https://github.com/user-attachments/assets/d85333a5-1a3e-4425-9696-d0006fb2690b)
