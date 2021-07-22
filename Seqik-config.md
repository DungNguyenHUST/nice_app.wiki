https://www.dnlblog.com/posts/config-sidekiq-va-redis-tren-production
### Trên server deploy chúng ta kiểm tra group hiện tại của người dùng deploy bằng cách chạy lệnh:

### groups
### Mở file sudoers:

### sudo visudo
### Trong trường hợp của mình, người dùng deploy đang ở trong group là sudo do đó sẽ thêm vào dòng sau:

### %sudo ALL=NOPASSWD:/bin/systemctl restart sidekiq
### Các người dùng trong group sudo sẽ có thể chạy lệnh để restart sidekiq thông quay systemctl mà không cần phải yêu cầu mật khẩu nữa

### Để chạy sidekiq thông qua systemctl chúng ta phải tạo ra file /lib/systemd/system/sidekiq.service với nội dung sau:

### # Customize this file based on your bundler location, app directory, etc.
### # Put this in /usr/lib/systemd/system (CentOS) or /lib/systemd/system (Ubuntu).
### # Run:
### #   - systemctl enable sidekiq
### #   - systemctl {start,stop,restart} sidekiq
### #
### # This file corresponds to a single Sidekiq process.  Add multiple copies
### # to run multiple processes (sidekiq-1, sidekiq-2, etc).
### #
### # See Inspeqtor's Systemd wiki page for more detail about Systemd:
### # https://github.com/mperham/inspeqtor/wiki/Systemd
### #
### [Unit]
### Description=sidekiq
### After=syslog.target network.target

### [Service]
### Type=simple
### WorkingDirectory=/home/deploy/dnlblog/current
### ExecStart=/home/deploy/.rbenv/shims/bundle exec sidekiq -e production -C config/sidekiq.yml
### User=deploy
### Group=sudo
### UMask=0002

### # if we crash, restart
### RestartSec=1
### #Restart=on-failure
### Restart=always

### # output goes to /var/log/syslog
### StandardOutput=syslog
### StandardError=syslog

### # This will default to "bundler" if we don't specify it
### SyslogIdentifier=sidekiq

### [Install]
### WantedBy=multi-user.target
### Trong dó có hai điểm cần chú ý đó là thư mục hiện tại chạy ứng dụng, trong trường hợp của mình là /home/deploy/dnlblog/current

### WorkingDirectory=/home/deploy/dnlblog/current
### Và đường dẫn đến command để start sidekiq. Nó có thể sẽ khác nhau phụ thuộc vào trình quản lý ruby version mà bạn đang sử dụng:

### ExecStart=/home/deploy/.rbenv/shims/bundle exec sidekiq -e production -C config/sidekiq.yml
### Tiếp theo là cập nhật lại thay đổi cấu hình hệ thống và enable sidekiq:

### systemctl daemon-reload
### sudo systemctl enable sidekiq
### Deploy
### Quay trở lại local của bạn, commit và đấy code lên thôi nào. Sau đó chạy

### cap production deploy
### chờ đợi và lên server kiểm tra trạng thái của sidekiq

### sudo systemctl status sidekiq
### Nếu có thông báo như bên dưới thì coi như chúng ta đã thành công

### ● sidekiq.service - sidekiq
###    Loaded: loaded (/lib/systemd/system/sidekiq.service; enabled; vendor preset: enabled)
###    Active: active (running) since Sun 2019-05-26 08:40:26 UTC; 30min ago
###  Main PID: 27049 (bundle)
###     Tasks: 28 (limit: 1152)
###    CGroup: /system.slice/sidekiq.service
###            └─27049 sidekiq 5.1.3 dnlblog [0 of 25 busy]

### May 26 08:40:26 ip-172-31-12-156 systemd[1]: Stopped sidekiq.
### May 26 08:40:26 ip-172-31-12-156 systemd[1]: Started sidekiq.
### Summary