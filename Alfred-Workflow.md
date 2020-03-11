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

to be continued