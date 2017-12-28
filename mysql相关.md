查看进程
show processlist; 


主备配置相关
/var/elb/packages/mysql/bin/mysql -uelb -pHWelb@123 -e "set global read_only = 0;" 


/var/elb/packages/mysql/bin/mysql -h192.144.51.54 -uelbback -pHWelbback@123 -P5306 -e "set global read_only = 0;"

chroot /var/elb/mysqljail 


/var/elb/packages/mysql/bin/mysqldump -h192.144.51.54 -uelbback -pHWelbback@123 -P5306 elb > /backup_B.sql

/var/elb/packages/mysql/bin/mysqldump -uelb -pHuawei@123 elb > /backup.sql

/var/elb/packages/mysql/bin/mysql -uelb -pHuawei@123 elb < /backup.sql


/var/elb/packages/mysql/bin/mysql -uelb -pHWelb@123 -e "stop slave;"

/var/elb/packages/mysql/bin/mysql -uelb -pHWelbback@123 -e "select * from mysql.user where host='192.144.51.54'\G;"


/var/elb/packages/mysql/bin/mysql -uelb -pHWelb@123 -e "reset master;"

/var/elb/packages/mysql/bin/mysql -h192.144.51.54 -uelbback -pHWelbback@123  -P5306 -e "reset master;"


/var/elb/packages/mysql/bin/mysql -h192.144.51.54 -uelbback -pHWelbback@123  -P5306 -e "show master status\G;"

/var/elb/packages/mysql/bin/mysql -h192.144.51.1 -uelbback -pHWelbback@123  -P5306 -e "show master status\G;"


update mysql.user set host='192.144.51.1' where User='elbback';

/var/elb/packages/mysql/bin/mysql -uelb -pHWelb@123 -e "change master to master_host='192.144.51.1',master_port=5306,master_user='elbback',master_password='HWelbback@123',master_log_file='logbin.000001',master_log_pos=120;"

/var/elb/packages/mysql/bin/mysql -uelb -pHWelb@123 -e "start slave;"

/var/elb/packages/mysql/bin/mysql  -uelb -pHWelb@123 -e "show slave status\G"
/var/elb/packages/mysql/bin/mysql  -uelb -pHWelb@123 -e "show master status\G"

show grants for elblink@128.8.17.44\G;
show grants for elbback@128.8.17.33\G;

GRANT ALL PRIVILEGES ON elb.* TO 'elblink'@'128.8.17.44' Identified by "HWelbback@123";



FLUSH PRIVILEGES;


查看死锁命令
show engine innodb status \G;


/var/elb/packages/mysql/bin/mysql -uelb -pHWelbback@123 -e "use elb;select uuid,id from unify_num where enable=true;" >test.log


/var/elb/packages/mysql/bin/mysql -h192.144.51.54 -uelbback -pHWelbback@123 -P5306 -e "use elb;select uuid,id from unify_num where enable=true;" >test.log


ln -s /var/elb/packages/mysql/mysqld.sock /tmp/mysql.sock

----创建用户
grant usage on *.* to 'mcm'@'localhost' identified by 'Huawei@123';

select host,user,password from mysql.user where user='elb';

---设置密码
set password for 'elb'@'localhost'=password('Huawei12#$');
flush privileges;
--更新密码
update mysql.user set password=password('Huawei@123') where user='elb';
flush privileges;


---数据库密码找回
停止服务
su - slb -c "sh /var/elb/packages/mysql/support-files/mysql.server stop"
启动无鉴密服务
su slb
/var/elb/packages/mysql/bin/mysqld --skip-grant-tables --user=elb --basedir=/var/elb/packages/mysql --datadir=/var/elb/store/mysql --plugin-dir=/var/elb/packages/mysql/lib/plugin --log-error=/var/elb/store/mysql/localhost.localdomain.err --pid-file=/var/elb/store/mysql/localhost.localdomain.pid &

登录服务
/var/elb/packages/mysql/bin/mysql

修改密码
update mysql.user set password=password('Huawei@123') where user='elb';
flush privileges;

停止并启动旧服务,设置主主同步
sh /var/elb/packages/mysql/support-files/mysql.server restart
sh  /var/elb/packages/mysql/support-files/set_standby.sh