# 环境要求

要使用下文提及的功能，你的系统必须要：

1. 安装了[Alfred](https://www.alfredapp.com/)；
2. 能够使用[Workflow](https://www.alfredapp.com/workflows/)特性。

# Workflow能做什么？

cuckoo项目的`contrib/alfred/`目录下有一系列创建Alfred Workflow所需要的脚本，综合运用它们可以实现：

1. 快速创建一个任务和提醒；
2. 查看接下来的提醒。

# Workflow的优势是什么？

与调用cuckoo的接口相比，使用Workflow更方便。只要唤出Alfred的输入框，再输入相应的关键字，就可以使用，不需要繁琐地输入不同的命令，并手动将它们的返回值与参数串接在一起。

Workflow的劣势在于：

1. 只针对特定的场景。例如，目前只支持用Workflow创建任务（含提醒），以及查看接下来的任务，暂时没有其它功能；
2. Alfred的Workflow功能是一个需要额外付费的功能。

# 安装Workflow

首先到cuckoo项目的[release页面](https://github.com/Liutos/cuckoo/releases)中点击*cuckoo-alfredworkflow-0.1.0.alfredworkflow*下载。

下载完毕后，双击这个.alfredworkflow文件即可导入到Alfred中。只需要做必要的设置就可以使用了。

# 使用Workflow

## 创建任务和提醒

调起Alfred的输入框后，通过`callback`关键字可以触发创建任务和提醒的工作流，如下列视频所演示的那样

<video controls>
  <source src="https://raw.githubusercontent.com/wiki/liutos/cuckoo/创建任务的Workflow演示.mp4" type="video/mp4">
</video>

`callback`能够接受如下几种格式的参数：

- `+1d 12:00 test`，表示创建一个标题为`test`的、在1天后的12点0分弹出的提醒；
- `2021-01-01 00:00 test`，表示创建一个标题为`test`的、在2021年的1月1日的0点0分弹出的提醒；
- `01-01 00:00 test`，表示创建一个标题为`test`的、在今年的1月1日的0点0分弹出的提醒；
- `01 00:00 test`，表示创建一个标题为`test`的、在本月1日的0点0分弹出的提醒；
- `1 test`，表示创建一个标题为`test`的、1分钟后弹出的提醒；
- `10:20 test`，表示创建一个标题为`test`的、在今天的10点20分弹出的提醒；

此外，对于上述的任何一种格式的参数，都可以在标题之后，传入如下的额外参数控制任务和提醒的其它设置：

- `*repeat_pattern`，可以指定这个提醒的重复模式。其中`repeat_pattern`支持以下的几种格式：
  - `daily`，每隔24小时重复一次；
  - `hourly`，每隔1小时重复一次；
  - `minutely`，每隔1分钟重复一次；
  - `monthly`，每隔“一个月”重复一次——具体的重复方式是由[date-arithmetic](https://www.npmjs.com/package/date-arithmetic)的`.add`方法及`month`时间单位决定；
  - `weekly`，每隔7天重复一次；
  - `yearly`，每隔“一年”重复一次，具体的时间间隔也是由`date-arithmetic`库决定的；
  - `every_X_days`，其中`X`可以为任意数字，表示每隔`X`天重复一次；
  - `every_X_hours`，表示每隔`X`个小时重复一次；
  - `every_X_minutes`，表示每隔`X`分钟重复一次；
- `\X`，可以指定这个任务的`device`属性。一般传入`\mobilePhone`，使得弹出提醒的同时可以向手机微信帐号发送通知。

## 查看接下来的提醒

调起Alfred的输入框后，输入关键字`following`可以查看接下来将会弹出的提醒。
