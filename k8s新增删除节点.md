# k8s 新增删除节点

## (一) 新增节点

### 1.修改主机名

centos7  例:

hostnamectl set-hostname node03

### 2.修改hosts

新节点：

cat >> /etc/hosts<<EOF 10.7.10.155 master 10.7.10.154 node1 10.7.10.153 node2 10.7.10.156 node03 EOF

老节点：cat >> /etc/hosts<<EOF 10.7.10.156 node03 EOF

或者手动修改/etc/hosts文件添加即可。

### 3.关闭防火墙, 禁用swap内存交换

service firewalld stop
systemctl disable firewalld
setenforce 0
sed -i s/SELINUX=enforcing/SELINUX=disabled/ /etc/selinux/config

### 4.配置iptable管理ipv4/6请求

cat > /etc/sysctl.d/k8s.conf << EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sysctl --system

### 5.配置yum源

wget https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo -O /etc/yum.repos.d/docker-ce.repo

cat <<EOF > /etc/yum.repos.d/kubernetes.repo

 [kubernetes] 

name=Kubernetes 

baseurl=http://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64 

enabled=1 

gpgcheck=0 

repo_gpgcheck=0 

gpgkey=http://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg       

​               http://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg 

EOF



如果安装docker 报container-selinux >= 2.9错，执行下面的语句

[root@lab ~]#wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo  

 [root@lab ~]#yum install epel-release  

[root@lab ~]#yum install container-selinux

### 6.安装docker-ce

查看docker可安装的版本可用yum list docker-ce --showduplicates|grep "^doc"|sort -r

yum -y install docker-ce
systemctl enable docker && systemctl start docker  #设置docker开机启动

### 7.安装kubeadm套件

yum install -y  kubeadm
systemctl enable kubelet

注意：默认安装的是最新版本，如果要安装指定版本，最好和其他节点版本一直否则会发生未知问题

yum install -y kubelet-1.17.3 kubeadm-1.17.3 kubectl-1.17.3

### 8.拷贝/etc/kubernetes/admin.conf 文件

执行kubectl get nodes 如果报如下错误

The connection to the server localhost:8080 was refused - did you specify the right host or port?

需要从其他节点拷贝admin.conf文件到新节点,并修改环境变量

scp /etc/kubernetes/admin.conf  root@10.7.10.156:/etc/kubernetes/

echo "export KUBECONFIG=/etc/kubernetes/admin.conf" >> ~/.bash_profile

source ~/.bash_profile

### 9.关闭swap

swapoff -a

修改/etc/fstab文件，把下面一句注释掉：

#/dev/mapper/rhel-swap  swap           swap   defaults     0 0

echo "vm.swappiness=0" >> /etc/sysctl.conf

sysctl -pswapoff -a

### 10.加入集群

kubeadm join 10.7.10.155:6443 --token 333bwp.yk1p25j7g090rc32  --discovery-token-ca-cert-hash sha256:356411c20c805fef235e9946503394364cd04377781ab10551a269aa1c0823e7



master中的节点认证信息24小时会失效，可以重新生成（master端操作）

kubeadm token create  --生成

kubeadm token list  --查看token

如果sha也忘记了，使用下面命令重新生成：

openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der sha256 -hex | sed 's/^.* //'

## （二）删除节点（master端）

kubectl drain node03 --delete-local-data --force --ignore-daemonsets

kubectl delete node node03





