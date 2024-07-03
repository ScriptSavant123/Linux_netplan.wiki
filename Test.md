[Angebot.docx](https://github.com/user-attachments/files/16090491/Angebot.docx)

net use T: \\DC-\Files\Share

access-list 1 permit ip netz wildcard
ip nat inside source list 1 interface Fa overload
                     static tcp ip server 110/25 ip outside 110/25

adduser
usermod -L -e 1              sudo rechte: usermod -aG sudo user -b
hostnamectl set-hostname 
cd /etc/hosts
cd /etc/netplan
nano 01 tab
ethernets:
  ens32:
   dhcp4: true

netplan apply

lshw