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
### Reference
* [在 Windows 10 上安裝 Hyper-V](https://docs.microsoft.com/zh-tw/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v)
* [Windows 10 上適用於 Linux 的 Windows 子系統安裝指南](https://docs.microsoft.com/zh-tw/windows/wsl/install-win10)
* [在 Windows 10 環境上安裝 WSL 2](https://www.huanlintalk.com/2020/02/wsl-2-installation.html)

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