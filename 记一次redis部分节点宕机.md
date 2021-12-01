https://www.cnblogs.com/xiao-xue-di/p/11102315.html<br>

由于私有云环境问题，导致了一个主节点宕机，从节点升级为了主节点。<br>
机器恢复后重启redis不能加入集群，原因从节点数据和主节点数据不一致导致。<br>
需要将主节点数据拷贝到新从节点上：<br>
如何知道主从节点呢，可以连接集群通过cluster node命令如下：<br>

f59a642efc49830612a183d52ae3fba8ade823b3 10.0.4.124:6379@16379 slave e79c480cd1edb52cb4439f10b707dedadb6c1844 0 1602823052807 6 connected<br>
d3d0d7e3548b112541d4c14384ca8c388f67fd95 10.0.4.110:6379@16379 myself,master - 0 1602822851000 3 connected 10923-16383<br>
493901e3d7e20c6b293b2214e167f9bb212324af :0@0 slave,fail,noaddr d3d0d7e3548b112541d4c14384ca8c388f67fd95 1602816813740 1602816807726 4 disconnected<br>
cdb57eef105da2069b6dd8961db7bdf2603386bf 10.0.4.95:6379@16379 slave 9283d659ab0c6177126cf8496319c0101949180b 0 1602823053810 5 connected<br>
9283d659ab0c6177126cf8496319c0101949180b 10.0.4.91:6379@16379 master - 0 1602823054814 1 connected 0-5460<br>
e79c480cd1edb52cb4439f10b707dedadb6c1844 10.0.4.93:6379@16379 master - 0 1602823048799 2 connected 5461-10922<br>

从0@0中可以看出失败节点的id（493901e3d7e20c6b293b2214e167f9bb212324af ）和主节点的id（d3d0d7e3548b112541d4c14384ca8c388f67fd95 ），通过id我们看出新主节点的ip为10.0.4.110<br>
连接10.0.4.110集群，使用scp命令将主节点的dump.rdb拷贝到从节点<br>
scp dump.rdb root@10.0.4.94:/usr/local/redis-5.0.5/redis_cluster/6379/<br>
启动redis就可以连接到集群，也可以参照上面链接的文档将从节点改为原来的主节点。<br>



如果主节点挂掉从节点切换到主节点后，原来主节点关机或宕机<br>
恢复过程：<br>
http://blog.itpub.net/28939273/viewspace-2666937/  <br>
https://blog.csdn.net/weixin_42440345/article/details/95048739 <br>
即使将原来的主节点作为新主节点的副本使用，操作步骤如下：<br>
1.登录所有节点执行：<br>
cluster forget 493901e3d7e20c6b293b2214e167f9bb212324af (原来主节点id)<br>
例如：<br>
[root@192-13-168-77 data]# /usr/local/redis-5.0.5/src/redis-cli -h 10.0.4.91 -p 6379 -c <br>

10.0.4.91:6379> CLUSTER FORGET 493901e3d7e20c6b293b2214e167f9bb212324af <br>
OK                                                                          <br>
10.0.4.91:6379> CLUSTER FORGET 493901e3d7e20c6b293b2214e167f9bb212324af <br>
OK                                                                          <br>
......<br>

2.删除原主节点以下文件：<br>
appendonly.aof  dump.rdb  nodes-6379.conf <br>

3.启动新节点服务<br>
/usr/local/redis-5.0.5/src/redis-server  /usr/local/redis-5.0.5/redis_cluster/6379/redis.conf<br>

4.添加slave节点 <br>
redis-cli --cluster add-node 10.0.4.95:6379 10.0.4.91:6379 --cluster-slave --cluster-master-id 46f0b68b3f605b3369d3843a89a2b4a164ed21e8 <br>

add-node: 后面的分别跟着新加入的slave和slave对应的master <br>

cluster-slave：表示加入的是slave节点 <br>

--cluster-master-id：表示slave对应的master的node ID <br>