# **CEH-v12-Practical**
### Indentifying the wamp server in the subnet
* nmap -sV -p 80,443,8080 <subnet>/24
### OR
* nmap -A -p 80,443,8080 <subnet>/24
Port 80, 443, or 8080 is open

The service/version is something like:

Apache httpd

Contains strings like WAMP, Win32, PHP, MySQL

### Indentifying FQDN
* nmap -p389 -sV <subnet>/24
![image](https://github.com/user-attachments/assets/70eb61fb-9453-4db6-8c2c-4a5217fc616f)


