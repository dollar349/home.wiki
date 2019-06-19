### apt-get install prefer IPV4
editing /etc/gai.conf and uncommenting the line:
```
sudo vi /etc/gai.conf
# # For sites which prefer IPv4 connections change the last line to # 
precedence ::ffff:0:0/96 100
```
http://askubuntu.com/questions/272796/connecting-to-archive-ubuntu-com-takes-too-long

### Install  ssh  vim
```
sudo apt-get update 
sudo apt-get install vim ssh
```

### Set VIM to default editor
```
sudo update-alternatives --config editor
select “/usr/bin/vim.basic” 
```

### Change default shell from dash to bash
sudo dpkg-reconfigure dash  
 #Select "no" when you're asked

### Sudo 免輸入密碼
`sudo visudo`
然后把  
`%sudo    ALL=(ALL:ALL) ALL`  这行注释掉，就是加一个#号在前面  
用这句替代刚刚注释掉的那句  
`%sudo ALL=NOPASSWD: ALL`  
離開後 再执行以下命令：   
`sudo adduser ${你的用户名} sudo`  


### Install tool
1. 
   ```
   sudo apt-get update 
   ```
1. 
   ```
   sudo apt-get install -y ssh vim python gcc g++ ccache make gawk zlib1g-dev texinfo diffstat chrpath git git-email gitk subversion gnome-keyring lib32z1 lib32stdc++6 bison byacc flex autoconf automake libtool samba samba-common tftp tftpd-hpa openbsd-inetd nfs-kernel-server nfs-common libxss1 apt-file finger screen texi2html help2man cvs dos2unix libc6-dev-i386 libsdl1.2-dev libsdl1.2debian  libsdl-ttf2.0-dev libsdl-mixer1.2-dev  libsdl-image1.2-dev libjson0 libjson0-dev libevent-dev libjansson4 libjansson-dev build-essential apache2 ntp tree libncurses-dev
   ```
1. 
   ```
   sudo apt-get upgrade
   ```

### for speed-up yocto build [/etc/fstab] 
in **/etc/fstab**  

* for home directory  
  mount with _**noatime,barrier=0,commit=6000,errors=remount-ro 0**_
  ```
  UUID=ff1c811e-16de-4a4d-8a95-020b49ade281 /home   ext4    rw,data=ordered,noatime,barrier=0,commit=6000   0  2
  ```
* for /tmp
  ```
  tmpfs /tmp tmpfs rw,nosuid,nodev
  ```

http://wiki.kaeilos.com/index.php/Howto_speed_up_Yocto_build
https://wiki.yoctoproject.org/wiki/Build_Performance
https://blog.ubuntu.com/2016/01/20/data-driven-analysis-tmp-on-tmpfs

### TFTP
`sudo apt-get install tftp tftpd-hpa openbsd-inetd`  
Configure tftp  
```
sudo vi /etc/default/tftpd-hpa
RUN_DAEMON="yes"
TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/tftpboot"
TFTP_ADDRESS=":69"
TFTP_OPTIONS="--secure"
```  
Create tftpboot folder & restart service
```
sudo mkdir /tftpboot && sudo chmod 777 /tftpboot
sudo service openbsd-inetd restart
sudo service tftpd-hpa restart
```  
http://www.mmweg.rwth-aachen.de/~philipp.michalschik/wordpress/running-tftp-server-on-ubuntu-12-04-lts-precise/    

_UPDATE: Unfortunately there seems to be a bug in Ubuntu 12.04 that prevents tftp to be started at boot. You can either manually restart tftpd-hpa after each boot by entering “sudo service tftpd-hpa restart” or follow the instructions of post #30 in the launchpad bug entry:_  
https://bugs.launchpad.net/ubuntu/+source/tftp-hpa/+bug/522509  
####  tftpd - restart failed fixed
```
sudo touch /etc/network/if-up.d/tftpd-hpa;sudo chmod 755 /etc/network/if-up.d/tftpd-hpa
sudo vi /etc/network/if-up.d/tftpd-hpa
   #!/bin/sh
   restart tftpd-hpa
```  

### SAMBA 
`sudo apt-get install samba samba-common`  


Add to smb.conf
```
sudo vi /etc/samba/smb.conf

[home]
        path = /home
        writable = yes
        browseable = yes


[tftpboot]
        path = /tftpboot
        writable = yes
        browseable = yes

```  
```
sudo service smbd restart
```  

### NFS 
`sudo apt-get install nfs-kernel-server nfs-common`

Setting share folder  
```
sudo vi /etc/exports
/home    *(rw,sync,no_root_squash)
```  
```
sudo /etc/init.d/nfs-kernel-server start
```  
https://help.ubuntu.com/12.04/serverguide/network-file-system.html  

### FTP
`sudo apt-get install vsftpd`  
```
sudo vi /etc/vsftpd.conf
anonymous_enable=NO
local_enable=YES
write_enable=YES

# 只允許登入的帳號瀏覽HOME Folder
chroot_local_user=YES
chroot_list_enable=YES
# (default follows)
chroot_list_file=/etc/vsftpd.chroot_list
allow_writeable_chroot=YES     // add by yourself
```  

_Unfortunately vsftpd 2.3.5, which is packaged in Ubuntu 12.04, doesn’t support this feature. It is only available in vsftpd 3 onwards.
As an alternative solution, we have backported it from vsftpd 3 into Ubuntu’s 2.3.5 package and made it available as a vsftpd PPA on Launchpad. To use it, run the following:_   
```
sudo add-apt-repository ppa:thefrontiergroup/vsftpd
sudo apt-get update
sudo apt-get install vsftpd
```
http://blog.thefrontiergroup.com.au/2012/10/making-vsftpd-with-chrooted-users-work-again/

```
sudo service vsftpd restart
```

### Adduser  
```
sudo adduser xxxx [--home home_folder]
sudo adduser xxxx sudo
```
Create samba account  
```
sudo smbpasswd -a xxxx
```
### grep option
```
vi ~/.bashrc
export GREP_OPTIONS="--exclude-dir=\.svn"  
```  
http://stefan321.iteye.com/blog/1647976  


### Add new HDD  
* check the new hdd is /dev/sd?
  ```
  ls /dev/sd?
  sudo fdisk /dev/sd?
  ```
* Create partition   
  create a new empty GPT partition table  
  `Command (m for help): g `  
  add a new partition  
  `Command (m for help): n `  
  write table to disk and exit  
  `Command (m for help): w `  

* Format  
  `mkfs -t ext4 /dev/sd?1`  

* Check the UUID  
  `sudo blkid` or `sudo blkid /dev/xxx`   

* Add to fstab  
  assume you want to mount to /home3  
  1. create the folder  
     `sudo mkdir /home3`  
  1. add the UUID to /etc/fstab  
     `sudo vi /etc/fstab`  
     ```
     UUID=${dev's UUID}   /home3    ext4    rw,data=ordered,noatime,barrier=0,commit=6000      0       2
     ```  


