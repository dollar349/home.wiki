mkdir /lib/systemd/system/test.target.requires
cd /lib/systemd/system/test.target.requires/
ln -s ../d1_test.service d1_test.service
ln -s ../d2_test.service d2_test.service

* systemctl daemon-reload