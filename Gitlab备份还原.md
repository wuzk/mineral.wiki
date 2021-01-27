gitlab版本12.0.0-ee<br>
备份：<br>
gitlab-rake gitlab:backup:create<br>

定时备份(linux cron)：<br>
/opt/gitlab/bin/gitlab-rake gitlab:backup:create CRON=1

还原：<br>
cp 1493107454_2017_04_25_9.1.0_gitlab_backup.tar /var/opt/gitlab/backups/  # 拷贝备份文件到此目录下<br>
gitlab-ctl stop unicorn<br>
gitlab-ctl stop sidekiq<br>
gitlab-ctl status<br>
gitlab-rake gitlab:backup:restore BACKUP=1493107454_2017_04_25_9.1.0 <br>
gitlab-ctl start<br>
gitlab-rake gitlab:check SANITIZE=true<br>

参照：<br>
https://docs.gitlab.com/ee/raketasks/backup_restore.html#configuring-cron-to-make-daily-backups<br>
https://wxaxiaoyao.cn/article/67