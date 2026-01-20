# Linux Interview Questions and Answers (Basic to Advanced)

## Networking

<span style="color:red;">Q1: How do you check the IP address of your system in Linux?</span>

<span style="color:blue;">A:</span>
`ip addr show` ya `ifconfig` command ka use karke aap apne system ka IP address dekh sakte ho.

<span style="color:red;">Q2: How do you check if a specific port is open on your system?</span>

<span style="color:blue;">A:</span>
`netstat -tuln` ya `ss -tuln` command ka use karke aap open ports dekh sakte ho. Specific port ke liye `telnet <IP> <PORT>` ya `nc -zv <IP> <PORT>` ka use karein.

<span style="color:red;">Q3: How do you troubleshoot network connectivity issues?</span>

<span style="color:blue;">A:</span>
1. `ping <IP>` command se connectivity check karein.
2. `traceroute <IP>` ya `tracepath <IP>` se route trace karein.
3. DNS issue ke liye `nslookup` ya `dig` ka use karein.

<span style="color:red;">Q4: How do you check active network connections?</span>

<span style="color:blue;">A:</span>
`netstat -an` ya `ss -an` command ka use karein.

<span style="color:red;">Q5: How do you configure a static IP address in Linux?</span>

<span style="color:blue;">A:</span>
1. `/etc/network/interfaces` file ko edit karein (Debian-based systems).
2. `nmcli` ya `nmtui` ka use karein (Red Hat-based systems).

<span style="color:red;">Q6: How do you restart the network service?</span>

<span style="color:blue;">A:</span>
`systemctl restart network` ya `systemctl restart NetworkManager` ka use karein.

<span style="color:red;">Q7: How do you monitor network traffic in real-time?</span>

<span style="color:blue;">A:</span>
`tcpdump` ya `iftop` command ka use karein.

<span style="color:red;">Q8: How do you block an IP address using iptables?</span>

<span style="color:blue;">A:</span>
`iptables -A INPUT -s <IP> -j DROP` command ka use karein.

<span style="color:red;">Q9: How do you enable packet forwarding in Linux?</span>

<span style="color:blue;">A:</span>
`/etc/sysctl.conf` file me `net.ipv4.ip_forward=1` set karein aur `sysctl -p` run karein.

<span style="color:red;">Q10: How do you check DNS resolution?</span>

<span style="color:blue;">A:</span>
`dig <domain>` ya `nslookup <domain>` ka use karein.

<span style="color:red;">Q11: How do you set up a VLAN in Linux?</span>

<span style="color:blue;">A:</span>
1. `vconfig add <interface> <vlan_id>` command ka use karein.
2. `ifconfig <interface>.<vlan_id> up` se VLAN interface ko up karein.

<span style="color:red;">Q12: How do you bond network interfaces in Linux?</span>

<span style="color:blue;">A:</span>
1. `/etc/modprobe.d/bonding.conf` file me bonding options set karein.
2. `ifenslave bond0 <interface1> <interface2>` command ka use karein.

<span style="color:red;">Q13: How do you configure a firewall using firewalld?</span>

<span style="color:blue;">A:</span>
1. `systemctl start firewalld` se firewalld service start karein.
2. `firewall-cmd --zone=public --add-port=<port>/tcp --permanent` se port open karein.

<span style="color:red;">Q14: How do you check the status of a service in Linux?</span>

<span style="color:blue;">A:</span>
`systemctl status <service_name>` command ka use karein.

<span style="color:red;">Q15: How do you enable and start a service to run at boot?</span>

<span style="color:blue;">A:</span>
1. `systemctl enable <service_name>` command ka use karein.
2. `systemctl start <service_name>` se service ko start karein.

<span style="color:red;">Q16: How do you disable and stop a service?</span>

<span style="color:blue;">A:</span>
1. `systemctl disable <service_name>` command ka use karein.
2. `systemctl stop <service_name>` se service ko stop karein.

<span style="color:red;">Q17: How do you check the current runlevel in Linux?</span>

<span style="color:blue;">A:</span>
`runlevel` ya `who -r` command ka use karein.

<span style="color:red;">Q18: How do you change the runlevel in Linux?</span>

<span style="color:blue;">A:</span>
1. `init <runlevel>` command ka use karein.
2. `systemctl isolate <target>` ka use karein (Systemd systems).

<span style="color:red;">Q19: How do you check for listening sockets in Linux?</span>

<span style="color:blue;">A:</span>
`netstat -tuln` ya `ss -tuln` command ka use karein.

<span style="color:red;">Q20: How do you check the MTU size of a network interface?</span>

<span style="color:blue;">A:</span>
`ip link show <interface>` ya `ifconfig <interface>` command ka use karein.

<span style="color:red;">Q21: How do you change the MTU size of a network interface?</span>

<span style="color:blue;">A:</span>
`ifconfig <interface> mtu <size>` ya `ip link set dev <interface> mtu <size>` command ka use karein.

<span style="color:red;">Q22: How do you check the ARP table in Linux?</span>

<span style="color:blue;">A:</span>
`arp -n` ya `ip neigh` command ka use karein.

<span style="color:red;">Q23: How do you add a static ARP entry?</span>

<span style="color:blue;">A:</span>
`arp -s <IP> <MAC>` command ka use karein.

<span style="color:red;">Q24: How do you delete a static ARP entry?</span>

<span style="color:blue;">A:</span>
`arp -d <IP>` command ka use karein.

<span style="color:red;">Q25: How do you check the status of network interfaces?</span>

<span style="color:blue;">A:</span>
`ip link show` ya `ifconfig -a` command ka use karein.

<span style="color:red;">Q26: How do you bring up a network interface?</span>

<span style="color:blue;">A:</span>
`ifconfig <interface> up` ya `ip link set <interface> up` command ka use karein.

<span style="color:red;">Q27: How do you bring down a network interface?</span>

<span style="color:blue;">A:</span>
`ifconfig <interface> down` ya `ip link set <interface> down` command ka use karein.

<span style="color:red;">Q28: How do you check the default gateway in Linux?</span>

<span style="color:blue;">A:</span>
`ip route show` ya `route -n` command ka use karein.

<span style="color:red;">Q29: How do you add a default gateway in Linux?</span>

<span style="color:blue;">A:</span>
`ip route add default via <gateway_ip>` ya `route add default gw <gateway_ip>` command ka use karein.

<span style="color:red;">Q30: How do you delete a default gateway in Linux?</span>

<span style="color:blue;">A:</span>
`ip route del default via <gateway_ip>` ya `route del default gw <gateway_ip>` command ka use karein.

<span style="color:red;">Q31: How do you check the DNS servers configured in Linux?</span>

<span style="color:blue;">A:</span>
`cat /etc/resolv.conf` command ka use karein.

<span style="color:red;">Q32: How do you add a DNS server in Linux?</span>

<span style="color:blue;">A:</span>
`echo "nameserver <DNS_IP>" >> /etc/resolv.conf` command ka use karein.

<span style="color:red;">Q33: How do you remove a DNS server in Linux?</span>

<span style="color:blue;">A:</span>
`sed -i '/<DNS_IP>/d' /etc/resolv.conf` command ka use karein.

<span style="color:red;">Q34: How do you test network speed in Linux?</span>

<span style="color:blue;">A:</span>
`iperf` ya `speedtest-cli` command ka use karein.

<span style="color:red;">Q35: How do you check for open files in a Linux system?</span>

<span style="color:blue;">A:</span>
`lsof` command ka use karein.

<span style="color:red;">Q36: How do you check the system's hostname?</span>

<span style="color:blue;">A:</span>
`hostname` ya `hostnamectl` command ka use karein.

<span style="color:red;">Q37: How do you change the system's hostname?</span>

<span style="color:blue;">A:</span>
`hostnamectl set-hostname <new_hostname>` command ka use karein.

<span style="color:red;">Q38: How do you check the system's domain name?</span>

<span style="color:blue;">A:</span>
`dnsdomainname` ya `domainname` command ka use karein.

<span style="color:red;">Q39: How do you change the system's domain name?</span>

<span style="color:blue;">A:</span>
`echo "search <domain_name>" >> /etc/resolv.conf` command ka use karein.

<span style="color:red;">Q40: How do you check the status of the network manager?</span>

<span style="color:blue;">A:</span>
`systemctl status NetworkManager` command ka use karein.

<span style="color:red;">Q41: How do you restart the network manager?</span>

<span style="color:blue;">A:</span>
`systemctl restart NetworkManager` command ka use karein.

<span style="color:red;">Q42: How do you check the list of available network interfaces?</span>

<span style="color:blue;">A:</span>
`ip link show` ya `ifconfig -a` command ka use karein.

<span style="color:red;">Q43: How do you check the configuration of a specific network interface?</span>

<span style="color:blue;">A:</span>
`ethtool <interface>` ya `ip addr show <interface>` command ka use karein.

<span style="color:red;">Q44: How do you check the statistics of a network interface?</span>

<span style="color:blue;">A:</span>
`cat /proc/net/dev` ya `ip -s link` command ka use karein.

<span style="color:red;">Q45: How do you enable or disable a network interface?</span>

<span style="color:blue;">A:</span>
1. `ifconfig <interface> up` ya `ip link set <interface> up` se enable karein.
2. `ifconfig <interface> down` ya `ip link set <interface> down` se disable karein.

<span style="color:red;">Q46: How do you check the routing table in Linux?</span>

<span style="color:blue;">A:</span>
`route -n` ya `ip route show` command ka use karein.

<span style="color:red;">Q47: How do you add a static route in Linux?</span>

<span style="color:blue;">A:</span>
`ip route add <network> via <gateway> dev <interface>` command ka use karein.

<span style="color:red;">Q48: How do you delete a static route in Linux?</span>

<span style="color:blue;">A:</span>
`ip route del <network> via <gateway> dev <interface>` command ka use karein.

<span style="color:red;">Q49: How do you check for network-related kernel parameters?</span>

<span style="color:blue;">A:</span>
`sysctl -a | grep net` command ka use karein.

<span style="color:red;">Q50: How do you change a network-related kernel parameter?</span>

<span style="color:blue;">A:</span>
`sysctl -w net.<parameter>=<value>` command ka use karein.

---

## Storage

<span style="color:red;">Q1: How do you check disk usage in Linux?</span>

<span style="color:blue;">A:</span>
`df -h` command ka use karke disk usage dekh sakte ho. Agar kisi specific directory ka size dekhna ho to `du -sh <directory>` ka use karein.

<span style="color:red;">Q2: How do you create and mount a partition in Linux?</span>

<span style="color:blue;">A:</span>
1. `fdisk` ya `parted` ka use karke partition banayein.
2. Partition ko format karein (`mkfs.ext4 /dev/sdX`).
3. `mount /dev/sdX /mnt` command ka use karke mount karein.

<span style="color:red;">Q3: How do you extend a logical volume in Linux?</span>

<span style="color:blue;">A:</span>
1. `lvextend -L +<size> /dev/<vg_name>/<lv_name>` command ka use karein.
2. `resize2fs /dev/<vg_name>/<lv_name>` se filesystem resize karein.

<span style="color:red;">Q4: How do you check inode usage?</span>

<span style="color:blue;">A:</span>
`df -i` command ka use karein.

<span style="color:red;">Q5: How do you create a swap partition?</span>

<span style="color:blue;">A:</span>
1. `mkswap /dev/sdX` command ka use karein.
2. `swapon /dev/sdX` se swap enable karein.

<span style="color:red;">Q6: How do you check the status of a swap partition?</span>

<span style="color:blue;">A:</span>
`swapon --show` ya `free -h` command ka use karein.

<span style="color:red;">Q7: How do you disable a swap partition?</span>

<span style="color:blue;">A:</span>
`swapoff /dev/sdX` command ka use karein.

<span style="color:red;">Q8: How do you check the file system type of a partition?</span>

<span style="color:blue;">A:</span>
`blkid` ya `lsblk -f` command ka use karein.

<span style="color:red;">Q9: How do you change the file system type of a partition?</span>

<span style="color:blue;">A:</span>
1. Partition ka backup lein.
2. `mkfs.<fs_type> /dev/sdX` command ka use karein.

<span style="color:red;">Q10: How do you check for bad sectors on a disk?</span>

<span style="color:blue;">A:</span>
`badblocks -v /dev/sdX` command ka use karein.

<span style="color:red;">Q11: How do you check the SMART status of a disk?</span>

<span style="color:blue;">A:</span>
`smartctl -a /dev/sdX` command ka use karein.

<span style="color:red;">Q12: How do you enable SMART monitoring on a disk?</span>

<span style="color:blue;">A:</span>
`smartctl -s on /dev/sdX` command ka use karein.

<span style="color:red;">Q13: How do you schedule a disk check on next reboot?</span>

<span style="color:blue;">A:</span>
`touch /forcefsck` command ka use karein.

<span style="color:red;">Q14: How do you check the current mount points in Linux?</span>

<span style="color:blue;">A:</span>
`mount` ya `df -h` command ka use karein.

<span style="color:red;">Q15: How do you unmount a partition in Linux?</span>

<span style="color:blue;">A:</span>
`umount /dev/sdX` ya `umount /mnt` command ka use karein.

<span style="color:red;">Q16: How do you remount a partition with different options?</span>

<span style="color:blue;">A:</span>
`mount -o remount,<options> /dev/sdX` command ka use karein.

<span style="color:red;">Q17: How do you check the available file systems in Linux?</span>

<span style="color:blue;">A:</span>
`cat /etc/filesystems` ya `ls /sbin/mkfs.*` command ka use karein.

<span style="color:red;">Q18: How do you create a new file system label?</span>

<span style="color:blue;">A:</span>
`e2label /dev/sdX <label>` command ka use karein.

<span style="color:red;">Q19: How do you change a file system label?</span>

<span style="color:blue;">A:</span>
`e2label /dev/sdX <new_label>` command ka use karein.

<span style="color:red;">Q20: How do you check the UUID of a partition?</span>

<span style="color:blue;">A:</span>
`blkid` ya `lsblk -o +UUID` command ka use karein.

<span style="color:red;">Q21: How do you add a new disk to a Linux system?</span>

<span style="color:blue;">A:</span>
1. Physically disk lagayein.
2. `fdisk -l` se naya disk check karein.

<span style="color:red;">Q22: How do you partition a new disk in Linux?</span>

<span style="color:blue;">A:</span>
1. `fdisk /dev/sdX` command ka use karein.
2. Partition type aur size specify karein.

<span style="color:red;">Q23: How do you format a partition with a specific file system?</span>

<span style="color:blue;">A:</span>
`mkfs.<fs_type> /dev/sdX` command ka use karein.

<span style="color:red;">Q24: How do you mount a partition at boot time?</span>

<span style="color:blue;">A:</span>
`/etc/fstab` file me entry add karein.

<span style="color:red;">Q25: How do you check for file system errors?</span>

<span style="color:blue;">A:</span>
`fsck /dev/sdX` command ka use karein.

<span style="color:red;">Q26: How do you repair a file system?</span>

<span style="color:blue;">A:</span>
`fsck -y /dev/sdX` command ka use karein.

<span style="color:red;">Q27: How do you check the size of a directory and its subdirectories?</span>

<span style="color:blue;">A:</span>
`du -sh <directory>` command ka use karein.

<span style="color:red;">Q28: How do you find large files in a directory?</span>

<span style="color:blue;">A:</span>
`find <directory> -type f -size +100M` command ka use karein.

<span style="color:red;">Q29: How do you delete a file in Linux?</span>

<span style="color:blue;">A:</span>
`rm <file>` command ka use karein.

<span style="color:red;">Q30: How do you delete a directory in Linux?</span>

<span style="color:blue;">A:</span>
`rmdir <directory>` ya `rm -r <directory>` command ka use karein.

<span style="color:red;">Q31: How do you copy a file in Linux?</span>

<span style="color:blue;">A:</span>
`cp <source> <destination>` command ka use karein.

<span style="color:red;">Q32: How do you move a file in Linux?</span>

<span style="color:blue;">A:</span>
`mv <source> <destination>` command ka use karein.

<span style="color:red;">Q33: How do you create a symbolic link in Linux?</span>

<span style="color:blue;">A:</span>
`ln -s <target> <link_name>` command ka use karein.

<span style="color:red;">Q34: How do you create a hard link in Linux?</span>

<span style="color:blue;">A:</span>
`ln <target> <link_name>` command ka use karein.

<span style="color:red;">Q35: How do you check the permissions of a file or directory?</span>

<span style="color:blue;">A:</span>
`ls -l <file_or_directory>` command ka use karein.

<span style="color:red;">Q36: How do you change the permissions of a file or directory?</span>

<span style="color:blue;">A:</span>
`chmod <permissions> <file_or_directory>` command ka use karein.

<span style="color:red;">Q37: How do you change the owner of a file or directory?</span>

<span style="color:blue;">A:</span>
`chown <owner> <file_or_directory>` command ka use karein.

<span style="color:red;">Q38: How do you change the group of a file or directory?</span>

<span style="color:blue;">A:</span>
`chgrp <group> <file_or_directory>` command ka use karein.

<span style="color:red;">Q39: How do you check the disk partition table?</span>

<span style="color:blue;">A:</span>
`fdisk -l` ya `parted -l` command ka use karein.

<span style="color:red;">Q40: How do you create a new partition table?</span>

<span style="color:blue;">A:</span>
`parted /dev/sdX mklabel gpt` ya `fdisk /dev/sdX` command ka use karein.

<span style="color:red;">Q41: How do you resize a partition?</span>

<span style="color:blue;">A:</span>
1. `resize2fs /dev/sdX <new_size>` command ka use karein.
2. `lvextend -L +<size> /dev/<vg_name>/<lv_name>` se logical volume resize karein.

<span style="color:red;">Q42: How do you check the status of LVM volumes?</span>

<span style="color:blue;">A:</span>
`lvdisplay` ya `lvs` command ka use karein.

<span style="color:red;">Q43: How do you create a new logical volume?</span>

<span style="color:blue;">A:</span>
`lvcreate -L <size> -n <lv_name> <vg_name>` command ka use karein.

<span style="color:red;">Q44: How do you remove a logical volume?</span>

<span style="color:blue;">A:</span>
`lvremove /dev/<vg_name>/<lv_name>` command ka use karein.

<span style="color:red;">Q45: How do you create a snapshot of a logical volume?</span>

<span style="color:blue;">A:</span>
`lvcreate -s -n <snapshot_name> -L <size> /dev/<vg_name>/<lv_name>` command ka use karein.

<span style="color:red;">Q46: How do you restore a logical volume from a snapshot?</span>

<span style="color:blue;">A:</span>
`lvconvert --merge /dev/<vg_name>/<snapshot_name>` command ka use karein.

<span style="color:red;">Q47: How do you create a new volume group?</span>

<span style="color:blue;">A:</span>
`vgcreate <vg_name> /dev/sdX` command ka use karein.

<span style="color:red;">Q48: How do you remove a volume group?</span>

<span style="color:blue;">A:</span>
`vgremove <vg_name>` command ka use karein.

<span style="color:red;">Q49: How do you extend a file system in Linux?</span>

<span style="color:blue;">A:</span>
`resize2fs /dev/sdX` ya `lvextend -r -L +<size> /dev/<vg_name>/<lv_name>` command ka use karein.

<span style="color:red;">Q50: How do you check for file system corruption?</span>

<span style="color:blue;">A:</span>
`fsck -n /dev/sdX` command ka use karein.

---

## User Management

<span style="color:red;">Q1: How do you create a new user in Linux?</span>

<span style="color:blue;">A:</span>
`useradd <username>` command ka use karke naya user banayein. Password set karne ke liye `passwd <username>` ka use karein.

<span style="color:red;">Q2: How do you check which users are currently logged in?</span>

<span style="color:blue;">A:</span>
`who` ya `w` command ka use karke logged-in users dekh sakte ho.

<span style="color:red;">Q3: How do you give sudo access to a user?</span>

<span style="color:blue;">A:</span>
1. `visudo` command ka use karein.
2. User ko sudoers file me add karein: `<username> ALL=(ALL) ALL`.

<span style="color:red;">Q4: How do you lock a user account?</span>

<span style="color:blue;">A:</span>
`usermod -L <username>` command ka use karein.

<span style="color:red;">Q5: How do you delete a user in Linux?</span>

<span style="color:blue;">A:</span>
`userdel <username>` command ka use karein.

<span style="color:red;">Q6: How do you create a new group in Linux?</span>

<span style="color:blue;">A:</span>
`groupadd <groupname>` command ka use karke naya group banayein.

<span style="color:red;">Q7: How do you add a user to a group?</span>

<span style="color:blue;">A:</span>
`usermod -aG <groupname> <username>` command ka use karein.

<span style="color:red;">Q8: How do you remove a user from a group?</span>

<span style="color:blue;">A:</span>
`gpasswd -d <username> <groupname>` ya `deluser <username> <groupname>` command ka use karein.

<span style="color:red;">Q9: How do you change a user's password?</span>

<span style="color:blue;">A:</span>
`passwd <username>` command ka use karke password change karein.

<span style="color:red;">Q10: How do you expire a user's password?</span>

<span style="color:blue;">A:</span>
`chage -E 0 <username>` command ka use karein.

<span style="color:red;">Q11: How do you unlock a user account?</span>

<span style="color:blue;">A:</span>
`usermod -U <username>` command ka use karein.

<span style="color:red;">Q12: How do you check the details of a user?</span>

<span style="color:blue;">A:</span>
`id <username>` ya `finger <username>` command ka use karein.

<span style="color:red;">Q13: How do you check the groups a user belongs to?</span>

<span style="color:blue;">A:</span>
`groups <username>` ya `id -Gn <username>` command ka use karein.

<span style="color:red;">Q14: How do you change the default shell for a user?</span>

<span style="color:blue;">A:</span>
`chsh -s /bin/bash <username>` command ka use karein.

<span style="color:red;">Q15: How do you create a system user?</span>

<span style="color:blue;">A:</span>
`useradd -r <username>` command ka use karke system user banayein.

<span style="color:red;">Q16: How do you create a user with no home directory?</span>

<span style="color:blue;">A:</span>
`useradd -M <username>` command ka use karein.

<span style="color:red;">Q17: How do you create a user with a specific UID?</span>

<span style="color:blue;">A:</span>
`useradd -u <UID> <username>` command ka use karein.

<span style="color:red;">Q18: How do you create a user with a specific GID?</span>

<span style="color:blue;">A:</span>
`useradd -g <GID> <username>` command ka use karein.

<span style="color:red;">Q19: How do you create a user with an expired password?</span>

<span style="color:blue;">A:</span>
`useradd -e <expiration_date> <username>` command ka use karein.

<span style="color:red;">Q20: How do you create a user with a specific comment?</span>

<span style="color:blue;">A:</span>
`useradd -c "<comment>" <username>` command ka use karein.

<span style="color:red;">Q21: How do you change the ownership of a file or directory?</span>

<span style="color:blue;">A:</span>
`chown <owner>:<group> <file_or_directory>` command ka use karein.

<span style="color:red;">Q22: How do you change the permissions of a file or directory for the owner?</span>

<span style="color:blue;">A:</span>
`chmod u+rwx <file_or_directory>` command ka use karein.

<span style="color:red;">Q23: How do you change the permissions of a file or directory for the group?</span>

<span style="color:blue;">A:</span>
`chmod g+rx <file_or_directory>` command ka use karein.

<span style="color:red;">Q24: How do you change the permissions of a file or directory for others?</span>

<span style="color:blue;">A:</span>
`chmod o+r <file_or_directory>` command ka use karein.

<span style="color:red;">Q25: How do you remove a user account and its home directory?</span>

<span style="color:blue;">A:</span>
`userdel -r <username>` command ka use karein.

<span style="color:red;">Q26: How do you check the password policy in Linux?</span>

<span style="color:blue;">A:</span>
`cat /etc/login.defs` ya `chage -l <username>` command ka use karein.

<span style="color:red;">Q27: How do you set a password to never expire for a user?</span>

<span style="color:blue;">A:</span>
`chage -M 99999 -m 0 -I -1 -l -1 <username>` command ka use karein.

<span style="color:red;">Q28: How do you set a password to expire immediately for a user?</span>

<span style="color:blue;">A:</span>
`chage -d 0 <username>` command ka use karein.

<span style="color:red;">Q29: How do you check the last login time of a user?</span>

<span style="color:blue;">A:</span>
`lastlog -u <username>` command ka use karein.

<span style="color:red;">Q30: How do you check the login history of a user?</span>

<span style="color:blue;">A:</span>
`last <username>` command ka use karein.

<span style="color:red;">Q31: How do you check the system-wide user limits?</span>

<span style="color:blue;">A:</span>
`ulimit -a` ya `cat /etc/security/limits.conf` command ka use karein.

<span style="color:red;">Q32: How do you set a user-specific limit?</span>

<span style="color:blue;">A:</span>
`echo "<username> hard nofile 4096" >> /etc/security/limits.conf` command ka use karein.

<span style="color:red;">Q33: How do you check the current user's effective UID and GID?</span>

<span style="color:blue;">A:</span>
`id` ya `echo $UID` command ka use karein.

<span style="color:red;">Q34: How do you switch to another user in Linux?</span>

<span style="color:blue;">A:</span>
`su - <username>` ya `sudo -i -u <username>` command ka use karein.

<span style="color:red;">Q35: How do you run a command as another user?</span>

<span style="color:blue;">A:</span>
`sudo -u <username> <command>` command ka use karein.

<span style="color:red;">Q36: How do you schedule a command to run as another user?</span>

<span style="color:blue;">A:</span>
`echo "<minute> <hour> <day> <month> <weekday> sudo -u <username> <command>" | crontab -` command ka use karein.

<span style="color:red;">Q37: How do you check the sudoers file for syntax errors?</span>

<span style="color:blue;">A:</span>
`visudo -c` command ka use karein.

<span style="color:red;">Q38: How do you edit the sudoers file?</span>

<span style="color:blue;">A:</span>
`visudo` command ka use karein.

<span style="color:red;">Q39: How do you add a user to the sudoers file?</span>

<span style="color:blue;">A:</span>
`echo "<username> ALL=(ALL) ALL" >> /etc/sudoers` command ka use karein.

<span style="color:red;">Q40: How do you remove a user from the sudoers file?</span>

<span style="color:blue;">A:</span>
`visudo` command ka use karke sudoers file se line remove karein.

<span style="color:red;">Q41: How do you check the default umask value?</span>

<span style="color:blue;">A:</span>
`umask` ya `echo $UMASK` command ka use karein.

<span style="color:red;">Q42: How do you change the default umask value?</span>

<span style="color:blue;">A:</span>
`umask <value>` command ka use karein.

<span style="color:red;">Q43: How do you check the current shell for a user?</span>

<span style="color:blue;">A:</span>
`echo $SHELL` ya `getent passwd <username>` command ka use karein.

<span style="color:red;">Q44: How do you change the default shell for all users?</span>

<span style="color:blue;">A:</span>
`chsh -s /bin/bash` command ka use karein.

<span style="color:red;">Q45: How do you create a user with a specific home directory?</span>

<span style="color:blue;">A:</span>
`useradd -d /path/to/home <username>` command ka use karein.

<span style="color:red;">Q46: How do you create a user with a specific login shell?</span>

<span style="color:blue;">A:</span>
`useradd -s /bin/bash <username>` command ka use karein.

<span style="color:red;">Q47: How do you create a user with a specific password expiration date?</span>

<span style="color:blue;">A:</span>
`useradd -e <expiration_date> <username>` command ka use karein.

<span style="color:red;">Q48: How do you create a user with a specific account expiration date?</span>

<span style="color:blue;">A:</span>
`useradd -f <inactive_days> <username>` command ka use karein.

<span style="color:red;">Q49: How do you create a user with a specific password change interval?</span>

<span style="color:blue;">A:</span>
`useradd -m -p $(openssl passwd -1 <password>) -K PASS_MAX_DAYS=<days> <username>` command ka use karein.

<span style="color:red;">Q50: How do you create a user with a specific password warning period?</span>

<span style="color:blue;">A:</span>
`useradd -m -p $(openssl passwd -1 <password>) -K PASS_WARN_AGE=<days> <username>` command ka use karein.

---

## Troubleshooting and Debugging

<span style="color:red;">Q1: How do you check system logs in Linux?</span>

<span style="color:blue;">A:</span>
`journalctl` ya `/var/log/` directory ke files (e.g., `/var/log/syslog`, `/var/log/messages`) ko check karein.

<span style="color:red;">Q2: How do you debug a high CPU usage issue?</span>

<span style="color:blue;">A:</span>
1. `top` ya `htop` command ka use karke high CPU consuming process identify karein.
2. `ps -aux | grep <process_name>` se process details dekhein.
3. Agar zarurat ho to `kill -9 <PID>` se process terminate karein.

<span style="color:red;">Q3: How do you debug a service that is not starting?</span>

<span style="color:blue;">A:</span>
1. `systemctl status <service_name>` command se service ka status check karein.
2. Logs check karein: `journalctl -u <service_name>`.
3. Configuration file ko validate karein.

<span style="color:red;">Q4: How do you check for core dumps in Linux?</span>

<span style="color:blue;">A:</span>
`coredumpctl` ya `/var/crash/` directory ko check karein.

<span style="color:red;">Q5: How do you analyze a core dump?</span>

<span style="color:blue;">A:</span>
`gdb /path/to/binary /path/to/core` command ka use karein.

<span style="color:red;">Q6: How do you check the status of systemd services?</span>

<span style="color:blue;">A:</span>
`systemctl list-units --type=service` ya `systemctl --failed` command ka use karein.

<span style="color:red;">Q7: How do you check the status of a specific service?</span>

<span style="color:blue;">A:</span>
`systemctl status <service_name>` command ka use karein.

<span style="color:red;">Q8: How do you start a service in Linux?</span>

<span style="color:blue;">A:</span>
`systemctl start <service_name>` command ka use karein.

<span style="color:red;">Q9: How do you stop a service in Linux?</span>

<span style="color:blue;">A:</span>
`systemctl stop <service_name>` command ka use karein.

<span style="color:red;">Q10: How do you restart a service in Linux?</span>

<span style="color:blue;">A:</span>
`systemctl restart <service_name>` command ka use karein.

<span style="color:red;">Q11: How do you reload a service's configuration in Linux?</span>

<span style="color:blue;">A:</span>
`systemctl reload <service_name>` command ka use karein.

<span style="color:red;">Q12: How do you check the logs of a specific service?</span>

<span style="color:blue;">A:</span>
`journalctl -u <service_name>` command ka use karein.

<span style="color:red;">Q13: How do you check the kernel log in Linux?</span>

<span style="color:blue;">A:</span>
`dmesg` ya `journalctl -k` command ka use karein.

<span style="color:red;">Q14: How do you check for hardware errors in Linux?</span>

<span style="color:blue;">A:</span>
`journalctl -b | grep -i error` ya `dmesg | grep -i error` command ka use karein.

<span style="color:red;">Q15: How do you check for memory leaks in a process?</span>

<span style="color:blue;">A:</span>
`valgrind --leak-check=full <command>` ya `memcheck` tool ka use karein.

<span style="color:red;">Q16: How do you check the status of the SELinux?</span>

<span style="color:blue;">A:</span>
`sestatus` ya `getenforce` command ka use karein.

<span style="color:red;">Q17: How do you enable SELinux?</span>

<span style="color:blue;">A:</span>
`setenforce 1` command ka use karein.

<span style="color:red;">Q18: How do you disable SELinux?</span>

<span style="color:blue;">A:</span>
`setenforce 0` command ka use karein.

<span style="color:red;">Q19: How do you check the current runlevel in Linux?</span>

<span style="color:blue;">A:</span>
`runlevel` ya `who -r` command ka use karein.

<span style="color:red;">Q20: How do you change the runlevel in Linux?</span>

<span style="color:blue;">A:</span>
1. `init <runlevel>` command ka use karein.
2. `systemctl isolate <target>` ka use karein (Systemd systems).

<span style="color:red;">Q21: How do you check the status of the network manager?</span>

<span style="color:blue;">A:</span>
`systemctl status NetworkManager` command ka use karein.

<span style="color:red;">Q22: How do you restart the network manager?</span>

<span style="color:blue;">A:</span>
`systemctl restart NetworkManager` command ka use karein.

<span style="color:red;">Q23: How do you check the list of available network interfaces?</span>

<span style="color:blue;">A:</span>
`ip link show` ya `ifconfig -a` command ka use karein.

<span style="color:red;">Q24: How do you check the configuration of a specific network interface?</span>

<span style="color:blue;">A:</span>
`ethtool <interface>` ya `ip addr show <interface>` command ka use karein.

<span style="color:red;">Q25: How do you check the statistics of a network interface?</span>

<span style="color:blue;">A:</span>
`cat /proc/net/dev` ya `ip -s link` command ka use karein.

<span style="color:red;">Q26: How do you enable or disable a network interface?</span>

<span style="color:blue;">A:</span>
1. `ifconfig <interface> up` ya `ip link set <interface> up` se enable karein.
2. `ifconfig <interface> down` ya `ip link set <interface> down` se disable karein.

<span style="color:red;">Q27: How do you check the routing table in Linux?</span>

<span style="color:blue;">A:</span>
`route -n` ya `ip route show` command ka use karein.

<span style="color:red;">Q28: How do you add a static route in Linux?</span>

<span style="color:blue;">A:</span>
`ip route add <network> via <gateway> dev <interface>` command ka use karein.

<span style="color:red;">Q29: How do you delete a static route in Linux?</span>

<span style="color:blue;">A:</span>
`ip route del <network> via <gateway> dev <interface>` command ka use karein.

<span style="color:red;">Q30: How do you check for network-related kernel parameters?</span>

<span style="color:blue;">A:</span>
`sysctl -a | grep net` command ka use karein.

<span style="color:red;">Q31: How do you change a network-related kernel parameter?</span>

<span style="color:blue;">A:</span>
`sysctl -w net.<parameter>=<value>` command ka use karein.

<span style="color:red;">Q32: How do you check the disk usage of a file system?</span>

<span style="color:blue;">A:</span>
`df -h` command ka use karein.

<span style="color:red;">Q33: How do you check the inode usage of a file system?</span>

<span style="color:blue;">A:</span>
`df -i` command ka use karein.

<span style="color:red;">Q34: How do you check the available space on a file system?</span>

<span style="color:blue;">A:</span>
`df -h /mount/point` command ka use karein.

<span style="color:red;">Q35: How do you check the used space on a file system?</span>

<span style="color:blue;">A:</span>
`du -sh /mount/point` command ka use karein.

<span style="color:red;">Q36: How do you check the file system type of a mounted file system?</span>

<span style="color:blue;">A:</span>
`df -T /mount/point` command ka use karein.

<span style="color:red;">Q37: How do you check the UUID of a file system?</span>

<span style="color:blue;">A:</span>
`blkid /dev/sdX` command ka use karein.

<span style="color:red;">Q38: How do you check the label of a file system?</span>

<span style="color:blue;">A:</span>
`e2label /dev/sdX` command ka use karein.

<span style="color:red;">Q39: How do you check the status of a file system?</span>

<span style="color:blue;">A:</span>
`fsck -n /dev/sdX` command ka use karein.

<span style="color:red;">Q40: How do you repair a file system?</span>

<span style="color:blue;">A:</span>
`fsck -y /dev/sdX` command ka use karein.

<span style="color:red;">Q41: How do you check the partition table of a disk?</span>

<span style="color:blue;">A:</span>
`fdisk -l /dev/sdX` command ka use karein.

<span style="color:red;">Q42: How do you create a new partition on a disk?</span>

<span style="color:blue;">A:</span>
`fdisk /dev/sdX` command ka use karein.

<span style="color:red;">Q43: How do you delete a partition on a disk?</span>

<span style="color:blue;">A:</span>
`fdisk /dev/sdX` command ka use karein.

<span style="color:red;">Q44: How do you resize a partition on a disk?</span>

<span style="color:blue;">A:</span>
`resize2fs /dev/sdX` command ka use karein.

<span style="color:red;">Q45: How do you move a partition on a disk?</span>

<span style="color:blue;">A:</span>
`fdisk /dev/sdX` command ka use karein.

<span style="color:red;">Q46: How do you clone a disk in Linux?</span>

<span style="color:blue;">A:</span>
`dd if=/dev/sdX of=/dev/sdY bs=64K conv=noerror,sync` command ka use karein.

<span style="color:red;">Q47: How do you create a disk image in Linux?</span>

<span style="color:blue;">A:</span>
`dd if=/dev/sdX of=/path/to/image.img bs=64K conv=noerror,sync` command ka use karein.

<span style="color:red;">Q48: How do you restore a disk image in Linux?</span>

<span style="color:blue;">A:</span>
`dd if=/path/to/image.img of=/dev/sdX bs=64K conv=noerror,sync` command ka use karein.

<span style="color:red;">Q49: How do you check the status of a disk in Linux?</span>

<span style="color:blue;">A:</span>
`smartctl -a /dev/sdX` command ka use karein.

<span style="color:red;">Q50: How do you check the temperature of a disk in Linux?</span>

<span style="color:blue;">A:</span>
`hddtemp /dev/sdX` command ka use karein.

---

## Use Cases

<span style="color:red;">Q1: How do you set up a cron job in Linux?</span>

<span style="color:blue;">A:</span>
1. `crontab -e` command ka use karein.
2. Syntax: `<minute> <hour> <day> <month> <weekday> <command>`.

Example: `0 2 * * * /path/to/script.sh` (yeh script har din subah 2 baje chalega).

<span style="color:red;">Q2: How do you find and delete files older than 7 days?</span>

<span style="color:blue;">A:</span>
`find /path/to/directory -type f -mtime +7 -exec rm {} \;` command ka use karein.

<span style="color:red;">Q3: How do you check memory usage in Linux?</span>

<span style="color:blue;">A:</span>
`free -h` ya `vmstat` command ka use karke memory usage dekh sakte ho.

<span style="color:red;">Q4: How do you create a backup of a file?</span>

<span style="color:blue;">A:</span>
`cp <file> <backup_file>` command ka use karein.

<span style="color:red;">Q5: How do you create a backup of a directory?</span>

<span style="color:blue;">A:</span>
`tar -czvf <backup_file>.tar.gz <directory>` command ka use karein.

<span style="color:red;">Q6: How do you restore a backup from a tar file?</span>

<span style="color:blue;">A:</span>
`tar -xzvf <backup_file>.tar.gz` command ka use karein.

<span style="color:red;">Q7: How do you synchronize files between two directories?</span>

<span style="color:blue;">A:</span>
`rsync -avh <source_directory> <destination_directory>` command ka use karein.

<span style="color:red;">Q8: How do you find and replace a string in a file?</span>

<span style="color:blue;">A:</span>
`sed -i 's/<old_string>/<new_string>/g' <file>` command ka use karein.

<span style="color:red;">Q9: How do you count the number of lines in a file?</span>

<span style="color:blue;">A:</span>
`wc -l <file>` command ka use karein.

<span style="color:red;">Q10: How do you display the first 10 lines of a file?</span>

<span style="color:blue;">A:</span>
`head -n 10 <file>` command ka use karein.

<span style="color:red;">Q11: How do you display the last 10 lines of a file?</span>

<span style="color:blue;">A:</span>
`tail -n 10 <file>` command ka use karein.

<span style="color:red;">Q12: How do you monitor a file for changes?</span>

<span style="color:blue;">A:</span>
`tail -f <file>` command ka use karein.

<span style="color:red;">Q13: How do you search for a file in a directory?</span>

<span style="color:blue;">A:</span>
`find <directory> -name <filename>` command ka use karein.

<span style="color:red;">Q14: How do you search for a file in the entire file system?</span>

<span style="color:blue;">A:</span>
`find / -name <filename>` command ka use karein.

<span style="color:red;">Q15: How do you search for a file by its content?</span>

<span style="color:blue;">A:</span>
`grep -r "search_string" <directory>` command ka use karein.

<span style="color:red;">Q16: How do you create a symbolic link to a file?</span>

<span style="color:blue;">A:</span>
`ln -s <target_file> <link_name>` command ka use karein.

<span style="color:red;">Q17: How do you create a hard link to a file?</span>

<span style="color:blue;">A:</span>
`ln <target_file> <link_name>` command ka use karein.

<span style="color:red;">Q18: How do you remove a file?</span>

<span style="color:blue;">A:</span>
`rm <file>` command ka use karein.

<span style="color:red;">Q19: How do you remove a directory?</span>

<span style="color:blue;">A:</span>
`rmdir <directory>` ya `rm -r <directory>` command ka use karein.

<span style="color:red;">Q20: How do you empty a file?</span>

<span style="color:blue;">A:</span>
`> <file>` ya `truncate -s 0 <file>` command ka use karein.

<span style="color:red;">Q21: How do you append text to a file?</span>

<span style="color:blue;">A:</span>
`echo "text" >> <file>` command ka use karein.

<span style="color:red;">Q22: How do you overwrite a file with new content?</span>

<span style="color:blue;">A:</span>
`echo "new_content" > <file>` command ka use karein.

<span style="color:red;">Q23: How do you copy a file to a remote server?</span>

<span style="color:blue;">A:</span>
`scp <file> user@remote_host:/path/to/destination` command ka use karein.

<span style="color:red;">Q24: How do you copy a directory to a remote server?</span>

<span style="color:blue;">A:</span>
`scp -r <directory> user@remote_host:/path/to/destination` command ka use karein.

<span style="color:red;">Q25: How do you move a file to a remote server?</span>

<span style="color:blue;">A:</span>
`scp <file> user@remote_host:/path/to/destination` command ka use karein.

<span style="color:red;">Q26: How do you move a directory to a remote server?</span>

<span style="color:blue;">A:</span>
`scp -r <directory> user@remote_host:/path/to/destination` command ka use karein.

<span style="color:red;">Q27: How do you download a file from a remote server?</span>

<span style="color:blue;">A:</span>
`scp user@remote_host:/path/to/file /local/destination` command ka use karein.

<span style="color:red;">Q28: How do you download a directory from a remote server?</span>

<span style="color:blue;">A:</span>
`scp -r user@remote_host:/path/to/directory /local/destination` command ka use karein.

<span style="color:red;">Q29: How do you compress a file?</span>

<span style="color:blue;">A:</span>
`gzip <file>` command ka use karein.

<span style="color:red;">Q30: How do you decompress a file?</span>

<span style="color:blue;">A:</span>
`gunzip <file.gz>` command ka use karein.

<span style="color:red;">Q31: How do you create a tar archive?</span>

<span style="color:blue;">A:</span>
`tar -cvf <archive_name>.tar <file_or_directory>` command ka use karein.

<span style="color:red;">Q32: How do you extract a tar archive?</span>

<span style="color:blue;">A:</span>
`tar -xvf <archive_name>.tar` command ka use karein.

<span style="color:red;">Q33: How do you create a compressed tar archive?</span>

<span style="color:blue;">A:</span>
`tar -czvf <archive_name>.tar.gz <file_or_directory>` command ka use karein.

<span style="color:red;">Q34: How do you extract a compressed tar archive?</span>

<span style="color:blue;">A:</span>
`tar -xzvf <archive_name>.tar.gz` command ka use karein.

<span style="color:red;">Q35: How do you create a backup using rsync?</span>

<span style="color:blue;">A:</span>
`rsync -av --delete /source/directory/ /backup/directory/` command ka use karein.

<span style="color:red;">Q36: How do you restore a backup using rsync?</span>

<span style="color:blue;">A:</span>
`rsync -av /backup/directory/ /source/directory/` command ka use karein.

<span style="color:red;">Q37: How do you synchronize two directories?</span>

<span style="color:blue;">A:</span>
`rsync -av /source/directory/ /destination/directory/` command ka use karein.

<span style="color:red;">Q38: How do you mirror a directory to another location?</span>

<span style="color:blue;">A:</span>
`rsync -av --delete /source/directory/ /destination/directory/` command ka use karein.

<span style="color:red;">Q39: How do you exclude files from being backed up using rsync?</span>

<span style="color:blue;">A:</span>
`rsync -av --exclude='<pattern>' /source/directory/ /backup/directory/` command ka use karein.

<span style="color:red;">Q40: How do you include only specific files in a backup using rsync?</span>

<span style="color:blue;">A:</span>
`rsync -av --include='<pattern>' --exclude='*' /source/directory/ /backup/directory/` command ka use karein.

<span style="color:red;">Q41: How do you create a cron job to automate backups?</span>

<span style="color:blue;">A:</span>
`crontab -e` command ka use karein aur syntax follow karein: `<minute> <hour> <day> <month> <weekday> <command>`.

<span style="color:red;">Q42: How do you schedule a daily backup at 2 AM?</span>

<span style="color:blue;">A:</span>
`0 2 * * * rsync -av /source/directory/ /backup/directory/` command ka use karein.

<span style="color:red;">Q43: How do you schedule a weekly backup on Sundays?</span>

<span style="color:blue;">A:</span>
`0 2 * * 0 rsync -av /source/directory/ /backup/directory/` command ka use karein.

<span style="color:red;">Q44: How do you schedule a monthly backup on the 1st of every month?</span>

<span style="color:blue;">A:</span>
`0 2 1 * * rsync -av /source/directory/ /backup/directory/` command ka use karein.

<span style="color:red;">Q45: How do you create a backup of a MySQL database?</span>

<span style="color:blue;">A:</span>
`mysqldump -u <username> -p <database_name> > <backup_file>.sql` command ka use karein.

<span style="color:red;">Q46: How do you restore a MySQL database from a backup?</span>

<span style="color:blue;">A:</span>
`mysql -u <username> -p <database_name> < <backup_file>.sql` command ka use karein.

<span style="color:red;">Q47: How do you create a backup of a PostgreSQL database?</span>

<span style="color:blue;">A:</span>
`pg_dump -U <username> -F c -b -v -f "<backup_file>.backup" <database_name>` command ka use karein.

<span style="color:red;">Q48: How do you restore a PostgreSQL database from a backup?</span>

<span style="color:blue;">A:</span>
`pg_restore -U <username> -d <database_name> -v "<backup_file>.backup"` command ka use karein.

<span style="color:red;">Q49: How do you create a backup of a MongoDB database?</span>

<span style="color:blue;">A:</span>
`mongodump --db <database_name> --out /path/to/backup` command ka use karein.

<span style="color:red;">Q50: How do you restore a MongoDB database from a backup?</span>

<span style="color:blue;">A:</span>
`mongorestore /path/to/backup/<database_name>` command ka use karein.

---

## File Structure and Boot

<span style="color:red;">Q1: How do you check the Linux file system hierarchy?</span>

<span style="color:blue;">A:</span>
`ls /` command ka use karein aur `/etc`, `/var`, `/home` jaise directories ko samjhein.

<span style="color:red;">Q2: How do you check the boot process in Linux?</span>

<span style="color:blue;">A:</span>
1. `dmesg` command ka use karein.
2. `journalctl -b` se boot logs dekhein.

<span style="color:red;">Q3: How do you change the default runlevel in Linux?</span>

<span style="color:blue;">A:</span>
1. `/etc/inittab` file ko edit karein (SysVinit systems).
2. `systemctl set-default <target>` ka use karein (Systemd systems).

<span style="color:red;">Q4: How do you check the current runlevel in Linux?</span>

<span style="color:blue;">A:</span>
`runlevel` ya `who -r` command ka use karein.

<span style="color:red;">Q5: How do you change the runlevel in Linux?</span>

<span style="color:blue;">A:</span>
1. `init <runlevel>` command ka use karein.
2. `systemctl isolate <target>` ka use karein (Systemd systems).

<span style="color:red;">Q6: How do you check the status of the boot loader?</span>

<span style="color:blue;">A:</span>
`cat /boot/grub/grub.conf` ya `cat /boot/grub2/grub.cfg` command ka use karein.

<span style="color:red;">Q7: How do you change the default boot entry in GRUB?</span>

<span style="color:blue;">A:</span>
`grub2-set-default <entry_number>` ya `grub-set-default <entry_name>` command ka use karein.

<span style="color:red;">Q8: How do you check the kernel parameters at boot?</span>

<span style="color:blue;">A:</span>
`cat /proc/cmdline` command ka use karein.

<span style="color:red;">Q9: How do you pass kernel parameters at boot?</span>

<span style="color:blue;">A:</span>
GRUB configuration file (`/etc/default/grub`) me `GRUB_CMDLINE_LINUX` variable ko edit karein.

<span style="color:red;">Q10: How do you update the GRUB configuration?</span>

<span style="color:blue;">A:</span>
`grub2-mkconfig -o /boot/grub2/grub.cfg` ya `update-grub` command ka use karein.

<span style="color:red;">Q11: How do you check the status of systemd services at boot?</span>

<span style="color:blue;">A:</span>
`systemctl list-units --type=service` ya `systemctl --failed` command ka use karein.

<span style="color:red;">Q12: How do you enable a service to start at boot?</span>

<span style="color:blue;">A:</span>
`systemctl enable <service_name>` command ka use karein.

<span style="color:red;">Q13: How do you disable a service from starting at boot?</span>

<span style="color:blue;">A:</span>
`systemctl disable <service_name>` command ka use karein.

<span style="color:red;">Q14: How do you check the boot time in Linux?</span>

<span style="color:blue;">A:</span>
`uptime` ya `who -b` command ka use karein.

<span style="color:red;">Q15: How do you check the last boot time in Linux?</span>

<span style="color:blue;">A:</span>
`last -x | grep reboot` command ka use karein.

<span style="color:red;">Q16: How do you schedule a reboot in Linux?</span>

<span style="color:blue;">A:</span>
`shutdown -r +10` command ka use karein (10 minutes baad reboot hoga).

<span style="color:red;">Q17: How do you cancel a scheduled reboot?</span>

<span style="color:blue;">A:</span>
`shutdown -c` command ka use karein.

<span style="color:red;">Q18: How do you check the status of the cron service?</span>

<span style="color:blue;">A:</span>
`systemctl status cron` ya `service cron status` command ka use karein.

<span style="color:red;">Q19: How do you enable the cron service?</span>

<span style="color:blue;">A:</span>
`systemctl enable cron` ya `service cron start` command ka use karein.

<span style="color:red;">Q20: How do you disable the cron service?</span>

<span style="color:blue;">A:</span>
`systemctl disable cron` ya `service cron stop` command ka use karein.

<span style="color:red;">Q21: How do you check the status of the anacron service?</span>

<span style="color:blue;">A:</span>
`systemctl status anacron` ya `service anacron status` command ka use karein.

<span style="color:red;">Q22: How do you enable the anacron service?</span>

<span style="color:blue;">A:</span>
`systemctl enable anacron` ya `service anacron start` command ka use karein.

<span style="color:red;">Q23: How do you disable the anacron service?</span>

<span style="color:blue;">A:</span>
`systemctl disable anacron` ya `service anacron stop` command ka use karein.

<span style="color:red;">Q24: How do you check the status of the atd service?</span>

<span style="color:blue;">A:</span>
`systemctl status atd` ya `service atd status` command ka use karein.

<span style="color:red;">Q25: How do you enable the atd service?</span>

<span style="color:blue;">A:</span>
`systemctl enable atd` ya `service atd start` command ka use karein.

<span style="color:red;">Q26: How do you disable the atd service?</span>

<span style="color:blue;">A:</span>
`systemctl disable atd` ya `service atd stop` command ka use karein.

<span style="color:red;">Q27: How do you check the status of the syslog service?</span>

<span style="color:blue;">A:</span>
`systemctl status syslog` ya `service syslog status` command ka use karein.

<span style="color:red;">Q28: How do you enable the syslog service?</span>

<span style="color:blue;">A:</span>
`systemctl enable syslog` ya `service syslog start` command ka use karein.

<span style="color:red;">Q29: How do you disable the syslog service?</span>

<span style="color:blue;">A:</span>
`systemctl disable syslog` ya `service syslog stop` command ka use karein.

<span style="color:red;">Q30: How do you check the status of the rsyslog service?</span>

<span style="color:blue;">A:</span>
`systemctl status rsyslog` ya `service rsyslog status` command ka use karein.

<span style="color:red;">Q31: How do you enable the rsyslog service?</span>

<span style="color:blue;">A:</span>
`systemctl enable rsyslog` ya `service rsyslog start` command ka use karein.

<span style="color:red;">Q32: How do you disable the rsyslog service?</span>

<span style="color:blue;">A:</span>
`systemctl disable rsyslog` ya `service rsyslog stop` command ka use karein.

<span style="color:red;">Q33: How do you check the status of the journald service?</span>

<span style="color:blue;">A:</span>
`systemctl status systemd-journald` ya `service systemd-journald status` command ka use karein.

<span style="color:red;">Q34: How do you enable the journald service?</span>

<span style="color:blue;">A:</span>
`systemctl enable systemd-journald` ya `service systemd-journald start` command ka use karein.

<span style="color:red;">Q35: How do you disable the journald service?</span>

<span style="color:blue;">A:</span>
`systemctl disable systemd-journald` ya `service systemd-journald stop` command ka use karein.

<span style="color:red;">Q36: How do you check the status of the klogd service?</span>

<span style="color:blue;">A:</span>
`systemctl status klogd` ya `service klogd status` command ka use karein.

<span style="color:red;">Q37: How do you enable the klogd service?</span>

<span style="color:blue;">A:</span>
`systemctl enable klogd` ya `service klogd start` command ka use karein.

<span style="color:red;">Q38: How do you disable the klogd service?</span>

<span style="color:blue;">A:</span>
`systemctl disable klogd` ya `service klogd stop` command ka use karein.

<span style="color:red;">Q39: How do you check the status of the bootlogd service?</span>

<span style="color:blue;">A:</span>
`systemctl status bootlogd` ya `service bootlogd status` command ka use karein.

<span style="color:red;">Q40: How do you enable the bootlogd service?</span>

<span style="color:blue;">A:</span>
`systemctl enable bootlogd` ya `service bootlogd start` command ka use karein.

<span style="color:red;">Q41: How do you disable the bootlogd service?</span>

<span style="color:blue;">A:</span>
`systemctl disable bootlogd` ya `service bootlogd stop` command ka use karein.

<span style="color:red;">Q42: How do you check the status of the acpid service?</span>

<span style="color:blue;">A:</span>
`systemctl status acpid` ya `service acpid status` command ka use karein.

<span style="color:red;">Q43: How do you enable the acpid service?</span>

<span style="color:blue;">A:</span>
`systemctl enable acpid` ya `service acpid start` command ka use karein.

<span style="color:red;">Q44: How do you disable the acpid service?</span>

<span style="color:blue;">A:</span>
`systemctl disable acpid` ya `service acpid stop` command ka use karein.

<span style="color:red;">Q45: How do you check the status of the cpuspeed service?</span>

<span style="color:blue;">A:</span>
`systemctl status cpuspeed` ya `service cpuspeed status` command ka use karein.

<span style="color:red;">Q46: How do you enable the cpuspeed service?</span>

<span style="color:blue;">A:</span>
`systemctl enable cpuspeed` ya `service cpuspeed start` command ka use karein.

<span style="color:red;">Q47: How do you disable the cpuspeed service?</span>

<span style="color:blue;">A:</span>
`systemctl disable cpuspeed` ya `service cpuspeed stop` command ka use karein.

<span style="color:red;">Q48: How do you check the status of the network service?</span>

<span style="color:blue;">A:</span>
`systemctl status network` ya `service network status` command ka use karein.

<span style="color:red;">Q49: How do you enable the network service?</span>

<span style="color:blue;">A:</span>
`systemctl enable network` ya `service network start` command ka use karein.

<span style="color:red;">Q50: How do you disable the network service?</span>

<span style="color:blue;">A:</span>
`systemctl disable network` ya `service network stop` command ka use karein.


## Common Abbreviations and Their Full Forms

- **ARP**: Address Resolution Protocol
- **MTU**: Maximum Transmission Unit
- **DNS**: Domain Name System
- **DHCP**: Dynamic Host Configuration Protocol
- **NAT**: Network Address Translation
- **TCP**: Transmission Control Protocol
- **UDP**: User Datagram Protocol
- **ICMP**: Internet Control Message Protocol
- **VLAN**: Virtual Local Area Network
- **IP**: Internet Protocol
