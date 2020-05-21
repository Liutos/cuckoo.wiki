# 简介

cuckoo是一款运行在macOS上的定时提醒工具。它使用SQLite存储提醒事项，并基于SQLite实现延时队列，使用egg-js框架的schedule插件实现定时提醒，使用AppleScript或alerter弹出提醒，使用ControlPlane实现场景化的提醒。

# 安装

将项目克隆到本地并安装依赖即可

```shell
git clone git@github.com:Liutos/cuckoo.git
cd cuckoo
npm i
```

# 启动

在cuckoo项目的根目录中运行如下命令

```shell
NODE_ENV=local npm run dev
```

# 创建定时提醒

推荐使用[Alfred Workflow](https://github.com/Liutos/cuckoo/wiki/Alfred-Workflow)和[Emacs插件](https://github.com/Liutos/cuckoo/wiki/Emacs%E6%AC%A1%E6%A8%A1%E5%BC%8Forg-cuckoo)来与cuckoo交互。
