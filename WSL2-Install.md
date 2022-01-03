# Install steps
1. enable feature
   1. Run powershell with administrator privilege
   1. `dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`  
   1. `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`  
   1. Reboot windows
1. update kernel  
   [下載 Linux 核心更新套件](https://docs.microsoft.com/zh-tw/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package)  
   download http://aka.ms/wsl2kernelmsix64 and install  
1. In powershell set default wsl version  
   `wsl --set-default-version 2`
1. In M$ market install Ubuntu20

### Install Ubuntu issue
when start ubuntu shows the following error 0x80370114
```
Installing, this may take a few minutes...
WslRegisterDistribution failed with error: 0x80370114
Error: 0x80370114 ?????????????????

 

Press any key to continue...
```

Solution...

1. Open "Window Security" (windows 安全性)

1. Open "App & Browser control" (應用程式與瀏覽器控制)

1. Click "Exploit protection settings" at the bottom (惡意探索保護)

1. Switch to "Program settings" tab (程式設定)

1. Locate "C:\WINDOWS\System32\vmcompute.exe" in the list and expand it

1. Click "Edit"

1. Scroll down to "Code flow guard (CFG)" and uncheck "Override system settings"

1. run Powershell with administrator execute command `net start vmcompute`

Ref: https://github.com/microsoft/WSL/issues/4626#issuecomment-553416411

# Reference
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

# Run windows terminal as administrator with elevated admin permissions
1. Install Windows terminal from Windows Store
1. Install gerardog/gsudo, run Powershell with administrator   
   ```bash
   PowerShell -Command "Set-ExecutionPolicy RemoteSigned -scope Process; iwr -useb https://raw.githubusercontent.com/gerardog/gsudo/master/installgsudo.ps1 | iex"
   ```
1. Edit `Windows terminal` setting.  (設定->開啟JSON)  
   Add the following object to "list" array  
   ```json
		    {
			    "guid": "{61c54bbd-c2c6-5271-96e7-009a87ff44b5}",
			    "name": "Windows PowerShell administrator",
			    "commandline": "sudo.exe powershell.exe",
			    "hidden": false,
			    "colorScheme": "One Half Dark",
			    "icon" : "https://i.imgur.com/Giuj3FT.png"
		    },
   ```  
   Change the `defaultProfile` to new guid  
   ```
   "defaultProfile": "{61c54bbd-c2c6-5271-96e7-009a87ff44b5}",
   ```
ref: https://blog.poychang.net/run-windows-terminal-as-administrator-with-elevated-admin-permissions/

# startup service
```
#!/bin/bash

sudo /etc/init.d/screen-cleanup start
sudo service docker start
sudo service ssh start
```

# NFS
```
sudo apt-get install nfs-kernel-server nfs-common
sudo mkdir /run/sendsigs.omit.d/
sudo /etc/init.d/rpcbind restart
sudo /etc/init.d/nfs-kernel-server restart
```