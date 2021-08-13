
pbxMon 常见问题列表
typefo edited this page on 19 Nov 2019 · 5 revisions

pbxMon 是一套基于 FreeSWITCH 的录音系统。嗯没错，纯粹做网关对接和录音用的，去掉了呼叫中心的一些特性。当然也欢迎各位提交优化和修改建议，直接发 PR 到这个项目即可
如何配置 PHP 和 Nginx

    默认 makefile 安装脚本不会自动安装 php 和 nginx 配置文件
    需要手动复制 config 目录下的 php.ini 和 nginx.conf 配置文件到系统相应目录

如何配置 PHP 的 Redis 扩展

    按照安装文档编译 phpredis 模块，然后 make install 进行安装
    需要手动在 /etc/php.ini 配置文件最后添加 extension=redis.so 扩展

能显示页面，但登录没有任何反应？

    首先需要严格按照 Readme 安装文档一步一步操作
    手动修改 /var/www/conf/application.ini 配置文件中的数据库参数

db.host = "127.0.0.1"              # 数据库 IP 地址
db.port = 3306                     # 数据库 Port 端口
db.user = "root"                   # 数据库 root 账号
db.pass = "tx4pn28y7n4cy735kv"     # 数据库 root 密码
db.name = "pbxmon"                 # 数据库 Name 名称

有些 freeswitch 命令无法使用，提示 ERR SQL disabled, no data available!

默认 FreeSWITCH 配置关闭了 sql 数据库，目的是为了提高系统性能，对系统功能没有任何影响
