* Create file /tmp/daemon1.sh
```
#!/bin/sh
echo "`basename $0` run"
while [ 1 ]
do
  sleep 5
done
```

* Create file /tmp/daemon2.sh
```
#!/bin/sh
echo "`basename $0` run"
while [ 1 ]
do
  sleep 5
done
```

* Create /lib/systemd/system/d1.service
```
[Unit]
Description=Daemon1 test

[Service]
Type=simple
RemainAfterExit=yes
TimeoutStartSec=infinity
ExecStartPre=/bin/sh /tmp/daemon1.sh
ExecStart=/usr/bin/env true
```

* Create /lib/systemd/system/d2.service
```
[Unit]
Description=Daemon2 test
Wants=d1.service
After=d1.service

[Service]
ExecStart=/bin/sh /tmp/daemon2.sh
RemainAfterExit=yes
```

* Create /lib/systemd/system/test.target
```
[Unit]
Description=MyTest target
Requires=multi-user.target
```

* Add to test.target.requires
```
mkdir /lib/systemd/system/test.target.requires
cd /lib/systemd/system/test.target.requires/
ln -s ../d1.service d1.service
ln -s ../d2.service d2.service
```

* systemctl daemon-reload