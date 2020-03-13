# 简介

cuckoo是一款运行在macOS上的定时提醒工具。它使用MySQL存储提醒事项，使用Redis实现延时队列，使用egg-js框架的schedule插件实现定时提醒，使用AppleScript或alerter弹出提醒，使用ControlPlane实现场景化的提醒。

# 安装

将项目克隆到本地并安装依赖即可

```shell
git clone git@github.com:Liutos/cuckoo.git
cd cuckoo
npm i
```

# 配置

## 配置MySQL

在配置MySQL的连接参数前，需要先在MySQL中创建相应的表

```shell
# 请先确保数据库存在，例如下面命令中的名为cuckoo的数据库
# 进入cuckoo项目的根目录
mysql -u <用户名> -p cuckoo < ./sql/cuckoo.sql
```

然后在cuckoo的配置文件config/config.local.js（如果没有的话可以复制config.default.js）中添加如下代码

```javascript
config.mysql = {
  client: {
    database: '填入含有cuckoo.sql中的表的数据库名',
    host: '此处填入MySQL的主机地址',
    password: '此处填入MySQL的登录密码',
    port: '此处填入MySQL的端口号',
    user: '此处填入MySQ的登录L用户名',
  },
};
```

## 配置Redis

与配置MySQL类似，在config/config.local.js中添加如下代码

```javascript
config.redis = {
  client: {
    db: 0,
    host: '此处填入Redis的主机地址',
    password: '此处填入访问Redis所需要的密码。如果不需要密码则保留空字符串',
    port: 6379, # 此处填入Redis的端口号，为一个数字
  },
};
```

# 启动

在cuckoo项目的根目录中运行如下命令

```shell
NODE_ENV=local npm run dev
```

# 创建定时提醒

推荐使用[Alfred Workflow](https://github.com/Liutos/cuckoo/wiki/Alfred-Workflow)和[Emacs插件](https://github.com/Liutos/cuckoo/wiki/Emacs%E6%AC%A1%E6%A8%A1%E5%BC%8Forg-cuckoo)来与cuckoo交互。
