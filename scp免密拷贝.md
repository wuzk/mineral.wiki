scp免密拷贝文件

ssh-keygen -t rsa  //A，B两台机器上执行

将A机器上的公钥拷贝到B机器authorized_keys文件中

scp /root/.ssh/id_rsa.pub root@10.0.0.1:/root/.ssh/authorized_keys

执行：
scp -r classbean/ root@10.0.0.1:/usr/weaver/ecology/
