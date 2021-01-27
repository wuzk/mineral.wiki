

## gitlab的搭建

- 安装基础包

```
yum -y install curl policycoreutils openssh-server openssh-clients
```

 

- 启动sshd

```
systemctl enable sshd
systemctl start sshd
```

 

- 安装postfix

```
yum -y install postfix
systemctl enable postfix
systemctl start postfix
```

 

- 添加防火墙规则--如果关闭了防火墙此步骤跳过

```
firewall-cmd --permanent --add-service=http
systemctl reload firewalld
```

 or

```
yum install firewalld
systemctl unmask firewalld
```

- 下载并安装软件包（软件包下载较慢）

```
curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ee/script.rpm.sh | sudo bash
yum install gitlab-ee   如果要之前安装版本后面指定版本后即可例如yum install gitlab-ee-12.0.0
```

## 配置https

vi  /etc/gitlab/gitlab.rb

```
#13行的 http >> https
 external_url 'https://ip:port'
 
 #修改nginx配置 810行
 nginx['redirect_http_to_https'] =true
 nginx['ssl_certificate'] = "/etc/gitlab/ssl/server.crt"  //这两个文件需要自己提前装备好
 nginx['ssl_certificate_key'] = "/etc/gitlab/ssl/server.key"
```

## 配置ldap

```
gitlab_rails['ldap_enabled'] = true
gitlab_rails['ldap_servers'] = YAML.load <<-'EOS'
  main: # 'main' is the GitLab 'provider ID' of this LDAP server
     label: 'LDAP'
     host: '10.x.x.x' //ldap地址
     port: 389
     uid: 'uid'
     bind_dn: 'uid=bpguser,cn=appusers,cn=apps,o=dc' //账号
     password: 'password'//密码
     encryption: 'plain' # "start_tls" or "simple_tls" or "plain"
     verify_certificates: true
     smartcard_auth: false
     active_directory: true
     allow_username_or_email_login: true
     lowercase_usernames: false
     block_auto_created_users: false
     base: 'o=dc'
     user_filter: ''
     ## EE only
     group_base: ''
     admin_group: ''
     sync_ssh_keys: false
 EOS
```

## 配置邮件

```
gitlab_rails['gitlab_email_enabled'] = true
gitlab_rails['gitlab_email_from'] = 'gitlab@xxx.com'
gitlab_rails['gitlab_email_display_name'] = 'gitlab'
gitlab_rails['gitlab_email_reply_to'] = 'noreply@xxx.com'
gitlab_rails['gitlab_email_subject_suffix'] = ''

gitlab_rails['smtp_enable'] = true
gitlab_rails['smtp_address'] = "10.x.x.x"
gitlab_rails['smtp_port'] = 25
gitlab_rails['smtp_domain'] = "xxx.com"
gitlab_rails['smtp_enable_starttls_auto'] = true
gitlab_rails['smtp_tls'] = false
gitlab_rails['smtp_openssl_verify_mode'] = 'none'

```

## 更新配置启动

```
gitlab-ctl reconfigure
gitlab-ctl start
gitlab-ctl restart 重新启动

测试邮件：
gitlab-rails console
irb(main):003:0> Notify.test_email('abc@test.com', 'Message Subject', 'Message Body').deliver_now
```

## 备份与恢复

```
https://docs.gitlab.com/ee/raketasks/backup_restore.html#configuring-cron-to-make-daily-backups
https://wxaxiaoyao.cn/article/67
12.1之前版本
备份：
gitlab-rake gitlab:backup:create

恢复(修改权限chmod):
cp 1493107454_2020_04_25_12.0.0-ee_gitlab_backup.tar /var/opt/gitlab/backups/  

gitlab-ctl stop unicorn
gitlab-ctl stop sidekiq
gitlab-ctl status

gitlab-rake gitlab:backup:restore BACKUP=1493107454_2020_04_25_12.0.0-ee

gitlab-ctl start
gitlab-rake gitlab:check SANITIZE=true
```