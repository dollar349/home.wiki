## Simply test
Create file /tmp/daemon1.sh
```
#!/bin/sh
echo "`basename $0` run"
while [ 1 ]
do
  sleep 5
done
```
Create /lib/systemd/system/test.target
```
[Unit]
Description=MyTest target
Requires=multi-user.target

[Install]
WantedBy=multi-user.target
```

Create /lib/systemd/system/d1_test.service
```
[Unit]
Description=Daemon1 test

[Service]
ExecStart=/tmp/daemon1.sh

[Install]
WantedBy=test.target
```

## Ref  
[openbmc-systemd.md](https://github.com/openbmc/docs/blob/master/openbmc-systemd.md)  
[IBM OpenBMC Overview](https://developer.ibm.com/linuxonpower/2018/10/26/openbmc-overview/)  
http://www.jinbuguo.com/systemd/systemd.unit.html   
https://www.ruanyifeng.com/blog/2016/03/systemd-tutorial-part-two.html  
[openbmc-systemd](https://github.com/openbmc/docs/blob/master/openbmc-systemd.md)  
[systemd (正體中文)](https://wiki.archlinux.org/index.php/Systemd_(%E6%AD%A3%E9%AB%94%E4%B8%AD%E6%96%87))