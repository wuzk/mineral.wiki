使用tiup 部署tidb<br>
tiup使用 https://book.tidb.io/session2/chapter1/tiup-tiops.html<br>
部署参照：https://docs.pingcap.com/zh/tidb/stable/production-deployment-using-tiup<br>
机器环境：<br>
x86机器：<br>
192.168.3.61<br>
192.168.3.62<br>
192.168.3.63<br>
192.168.3.64<br>
192.168.3.65<br>
192.168.3.66<br>
<br>
arm机器:<br>
192.168.5.202<br>
192.168.5.204


<br>配置文件toplogy.yaml(Code里面有)：<br>
global:<br>
  user: "tidb"<br>
  ssh_port: 22<br>
  deploy_dir: "/data1/deploy"<br>
  data_dir: "/data1/data"<br>
  arch: "amd64" # Supported values: "amd64", "arm64" (default: "amd64") #默认x86<br>
<br>
monitored:<br>
  node_exporter_port: 9100<br>
  blackbox_exporter_port: 9115<br>
<br>
pd_servers: <br>
  - host: 192.168.3.61<br>
  - host: 192.168.3.62<br>
  - host: 192.168.3.63<br>
<br>
tidb_servers:<br>
  - host: 192.168.3.61<br>
  - host: 192.168.3.62<br>
<br>
tikv_servers:<br>
  - host: 192.168.3.64<br>
  - host: 192.168.3.65<br>
  - host: 192.168.3.66<br>
  - host: 192.168.5.202<br>
    ssh_port: 22<br>
    port: 20160<br>
    status_port: 20180<br>
    deploy_dir: /data1/deploy<br>
    data_dir: /data1/data<br>
    log_dir: /data1/deploy/log<br>
    arch: arm64            #指定下载arm包<br>
    os: linux<br>
  - host: 192.168.5.204<br>
    ssh_port: 22<br>
    port: 20160<br>
    status_port: 20180<br>
    deploy_dir: /data1/deploy<br>
    data_dir: /data1/data<br>
    log_dir: /data1/deploy/log<br>
    arch: arm64            #指定下载arm包<br>
    os: linux<br>
<br>
monitoring_servers:<br>
  - host: 192.168.3.61<br>
<br>
<br>
grafana_servers:<br>
  - host: 192.168.3.61<br>
<br>
alertmanager_servers:<br>
  - host: 192.168.3.61<br>