# Cisco : Cheat Sheet

## ROUTER IP 

enable  
configure terminal  
hostname **XXXXXXX**  
  
int **XXXXXXX**  
ip address **X.X.X.X** 255.255.**X.X**  
ip helper-address **SERVER_DHCP_IP**  
no shutdown  
exit  
  
int **AAA**  
no ip address  
no shutdown  
exit  
  
int **AAA.N**  
encapsulation dot1Q **N**  
ip address **X.X.X.X** 255.255.**X.X**  
exit  
  
ip dhcp excluded-address **GATEWAY IP**  
ip dhcp excluded-address **DNS SERVER IP**  
  
ip dhcp pool **XXXXXXX**  
network **NETWORK IP** **255.255.255.X**  
default-router **GATEWAY IP**  
dns-server **DNS SERVER IP**  
domain-name **XXXXXXX**  
exit  
  
end  
copy run start  
  
  
## SWITCH IP  
  
enable  
configure terminal  
hostname **XXXXXXX**  
ip default-gateway **X.X.X.X**  
  
vlan **X**  
name **XXXXXXX**  
exit  
  
int f**DEFAULT_VLAN**  
switchport mode access  
exit  
  
int f**X/X**  
switchport access vlan **X**  
switchport mode access  
switchport port-security  
switchport port-security mac-address sticky  
exit  
  
int range f**X/X-Y**    
switchport trunk native vlan **XX**  
switchport mode trunk  
exit  
  
int vlan **XXX**  
ip address **X.X.X.X** 255.255.**X.X**  
no shutdown  
exit  
  
end  
copy run start  
  
  
## SWITCH LAYER 3 IP
  
enable  
configure terminal  
hostname **XXXXXXX**  
ip routing  
  
vlan **X**  
name **XXXXXXX**  
exit  
  
int range f**X/X-Y**  
switchport trunk native vlan **XX**  
switchport mode trunk  
exit  
  
int vlan **XXX**  
ip address **X.X.X.X** **255.255.X.X**  
no shutdown  
  
int **XXX**  
no switchport  
ip address **X.X.X.X** **255.255.X.X**  
no shutdown  
  
end  
copy run start  
  
  
## NAT
enable  
configure terminal  
  
int **X_IN**  
ip nat inside  
exit  

int **X_OUT**  
ip nat outside  
exit  
  
ip nat inside source list **N** interface **X_OUT** overload  
access-list **N** permit **X.X.X.X_NETWORK** **0.0.X.X**  
/  
ip nat inside source static **X.X.X.X_IN** **X.X.X.X_OUT**  
/  
ip nat inside source static tcp **X.X.X.X_IN** **PORT_IN** **X.X.X.X_OUT** **PORT_OUT**  
  
end  
copy run start  
  
  
## RIP
enable  
configure terminal  
  
ip route 0.0.0.0 0.0.0.0 **X**  
router rip  
version 2  
defaut-information originate  
  
network **X.X.X.X** **0.0.X.X**  
passive_interface **X** / vlan **N**
exit  
  
end  
copy run start  
  
  
## OSPF
enable  
configure terminal  
  
ip route 0.0.0.0 0.0.0.0 **X**  
router ospf **ID**  
defaut-information originate  
log adjacency-changes
auto-cost reference-bandwidth 1000  
  
network **X.X.X.X** **0.0.X.X**  
passive_interface **X**  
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
login local   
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
  
ip ssh version 2  
end  
copy run start  