备份：
gitlab-rake gitlab:backup:create

定时备份：
/opt/gitlab/bin/gitlab-rake gitlab:backup:create CRON=1

还原：
cp 1493107454_2017_04_25_9.1.0_gitlab_backup.tar /var/opt/gitlab/backups/  # put baskup file under given dir
gitlab-ctl stop unicorn
gitlab-ctl stop sidekiq
gitlab-ctl status
gitlab-rake gitlab:backup:restore BACKUP=1493107454_2017_04_25_9.1.0
gitlab-ctl start
gitlab-rake gitlab:check SANITIZE=true

参照：
https://docs.gitlab.com/ee/raketasks/backup_restore.html#configuring-cron-to-make-daily-backups
https://wxaxiaoyao.cn/article/67