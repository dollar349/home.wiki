# Install steps
1. enable feature
   1. Run powershell with administrator privilege
   1. `dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`  
   1. `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`  
   1. Reboot windows
1. update kernel  
   download http://aka.ms/wsl2kernelmsix64 and install  
1. In powershell set default wsl version  
   `wsl --set-default-version 2`
### Install WSL2 

https://www.huanlintalk.com/2020/02/wsl-2-installation.html
https://docs.microsoft.com/zh-tw/windows/wsl/install-win10?irgwc=1&OCID=AID2000142_aff_7593_1243925&tduid=%28ir__0i122r6ey0kfq3iukk0sohzxzv2xstcwmxd9ztll00%29%287593%29%281243925%29%28je6NUbpObpQ-7o19qojst8GJ9wln5CxEEw%29%28%29&irclickid=_0i122r6ey0kfq3iukk0sohzxzv2xstcwmxd9ztll00#install-your-linux-distribution-of-choice?ranMID=24542&ranEAID=je6NUbpObpQ&ranSiteID=je6NUbpObpQ-7o19qojst8GJ9wln5CxEEw&epi=je6NUbpObpQ-7o19qojst8GJ9wln5CxEEw

# run in powershell
```
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
install 
http://aka.ms/wsl2kernelmsix64

# WSL import
wsl.exe --import `DistributionName` `InstallLocation` `FileName`
```
wsl.exe --import ubt20 C:\Users\dowang\wsl_data 'C:\OneDrive\OneDrive - Vertiv Co\wsl\WSL_Ubuntu20.tar'
```

# import default user
back to default user
in windows power shell
```
Get-ItemProperty Registry::HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Lxss\*\ DistributionName ` | Where-Object -Property DistributionName -eq ${Your Distro name} ` | Set-ItemProperty -Name DefaultUid -Value 1000
```
https://askubuntu.com/questions/1283543/how-to-change-default-user-in-wsl-ubuntu-when-distro-not-installed-from-microsof

# NFS
```
sudo apt-get install nfs-kernel-server nfs-common
sudo mkdir /run/sendsigs.omit.d/
sudo /etc/init.d/rpcbind restart
sudo /etc/init.d/nfs-kernel-server restart
```