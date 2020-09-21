发现是arm需要关闭THP，参照下面关闭方法<br>
https://access.redhat.com/solutions/46111<br>
tidb arm在asktug上的提问<br>
https://asktug.com/t/topic/37352/8<br>
<br>
关闭，最好机器启动后就关闭，再按照tidb集群<br>
echo never > /sys/kernel/mm/transparent_hugepage/enabled<br>
echo never > /sys/kernel/mm/transparent_hugepage/defrag<br>
<br>
查看占用情况：<br>
grep AnonHugePages /proc/meminfo <br>