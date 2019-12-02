### NgRouter Gateway CLI
1. ngr start 启动
2. ngr stop 停止
3. ngr reload 重载配置
4. ngr restart 重新启动
5. 测试是否启动成功： `curl 127.0.0.1/health/ping`

### NgRouter Admin CLI
1. ngrAdmin start 启动
2. ngrAdmin stop 停止
3. ngrAdmin reload 重载配置
4. ngrAdmin restart 重新启动
5. 测试是否启动成功：`curl 127.0.0.1:7777/health/ping`

### 启动可能失败的原因
1. 监听端口是否已经被占用
2. NgRouter日志路径是否存在,Gateway服务默认日志目录/var/log/ngr, Admin服务默认日志目录/var/log/ngrAdmin
3. NgRouter元配置中的event_mode, linux为epoll,macox为kqueue

### NgRouter Admin默认管理员账户
username:admin/password:ngr_admin
