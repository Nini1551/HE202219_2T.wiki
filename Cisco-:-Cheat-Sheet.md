# Cisco : Cheat Sheet

## ROUTER IP 

enable  
configure terminal  
hostname **XXXXXXX**  
  
int **XXXXXXX**  
ip address **X.X.X.X** 255.255.**X.X**  
no shutdown  
exit  
  
ip route 0.0.0.0 0.0.0.0 s**X**  
  
router rip  
version 2  
default-information originate  
  
network **X.X.X.X**  
  
exit  
  
end  
copy run start  
  
  
## SWITCH IP  
  
enable  
configure terminal  
hostname **XXXXXXX**  
ip default-gateway **X.X.X.X**  
int vlan1  
ip address **X.X.X.X** 255.255.**X.X**  
no shutdown  
exit  
  
end  
copy run start  
  
  
## TELNET 
  
enable  
configure terminal  
enable secret **XXXXXXX**  
ip domain-name **XXX.XXX**  
line vty 0 X  
password **XXXXXXX**  
login  
transport input telnet  
exit  
service password-encryption  
  
end  
copy run start  
  
  
## SSH 
  
enable  
configure terminal  
usename **XXXXXXX** secret **XXXXXXX**  
ip domain-name **XXX.XXX**  
line vty 0 **X**  
password **XXXXXXX**  
login  
transport input ssh  
exit  
crypto key generate rsa  
1024  
  
end  
copy run start  