# 名词介绍

在cuckoo中有如下的几种对象：

- 场景。表示当前的外部环境是怎样的，它们存储在`t_context`表中；
- 提醒。表示一个在系统右上角弹出通知的时机，它们存储在`t_remind`表中；
- 提醒记录。表示在右上角弹出通知的历史事件，它们存储在`t_remind_log`表中；
- 重复模式。表示下一次提醒的时机的计算规则，它们存储在`t_repeat`表中；
- 任务。表示待提醒的内容，它们存储在`t_task`表中。

# 场景

## 搜索

```
GET /context?name=${name}&sort=${sort}
```

- 可选的参数`name`表示要搜索的场景的名称（精确匹配）；
- 可选的参数`sort`表示期望的结果排序方式，默认为`create_at:desc`，即按照数据库表中的`create_at`字段递减排列；

以JSON格式返回场景对象的数组。

## 获取当前场景名

```
GET /context/current
```

以下列格式返回当前场景的名称

```json
{
  "context": "场景名"
}
```


## 新建

```
POST /context
Content-Type: application/json

{
  "name": "场景名"
}
```

创建成功后返回201状态码。

# 提醒

## 查看特定提醒

```
GET /remind/:id
```

* URL参数`id`为待查看的提醒的ID

以JSON格式返回提醒的对象。

## 更新提醒

```
PATCH /remind/:id
Content-Type: application/json

{
  "duration": 0, // 弹出提醒的展示时间
  "restricted_hours": [], // 一个长度为24的由0、1组成的数组，表示要在0~23的哪一个小时允许弹出提醒
  "timestamp": 0, // 下一次触发提醒的时刻，为秒级精度的UNIX时间戳
  "repeat_type": "重复模式的名称"
}
```

更新成功后返回204状态码。

## 新建

```
POST /remind
// 参数与上面更新提醒的接口相同
```

创建成功后返回201状态码、JSON格式的提醒对象数据。

# 提醒记录

## 搜索

```
GET /remind/log?limit=${limit}&sort=${sort}&task_id=${task_id}
```

- 可选参数`limit`为一个数字，表示要获取的提醒记录数量，默认为10；
- 可选参数`sort`为一个字符串，表示搜索结果的排序方式，默认为`create_at:desc`，即按照创建时间递减排列；
- 可选参数`task_id`为一个数字，表示只查看与该ID的任务有关的提醒的记录。

以JSON格式返回提醒记录对象的数组。

# 任务

## 删除

```
DELETE /task/:id
```

将ID为`:id`的任务从数据库中删除

## 搜索

```
GET /task?brief=${brief}&context_id=${}&detail=${}&sort=${}&state=${}
```

- 可选参数`brief`表示要求搜索结果的`brief`字段中含有该参数指定的字符串；
- 可选参数`context_id`表示要求搜索结果的`context_id`字段等于该参数的值；
- 可选参数`detail`与`brief`效果类似，但作用于`detail`字段；
- 可选参数`sort`用于控制排序，参见前文；
- 可选参数`state`与`context_id`效果类似，但作用于`state`字段。

以JSON格式返回任务对象的数组。

## 查看接下来的提醒

```
GET /task/following?contextId=${}
```

- 可选参数`contextId`表示要求搜索结果中的任务必须能够在该指定场景下被触发提醒。

以JSON格式返回任务对象的数组。

## 查看任务

```
GET /task/:id
```

查看特定的任务对象。

## 更新任务

```
PATCH /task/:id
Content-Type: application/json

{
  "brief": "",
  "context_id": 0,
  "detail": "",
  "device": "", // 若该值为"mobilePhone"，则弹出桌面提醒前还会发送通知给微信帐号
  "icon": "", // 弹出提醒时的图标
  "icon_file": "", // 在Alfred Workflow中展示的图片路径
  "remind_id": 0, // 相应的提醒的ID
  "state": ""
}
```

更新成功后返回204状态码。

## 同步任务

```
POST /task/sync
```

在MySQL和Redis间同步任务：

1. 如果在Redis中的一个任务已经不是`active`的状态了，就将其从Redis队列中删去；
2. 如果在MySQL中有`active`状态的任务没有在Redis队列中，就补充进去；
3. 如果在MySQL中的`active`状态的任务与Redis中的触发时间不一致，则修正队列中的值。

同步完后返回204状态码。

## 创建任务

```
POST /task
// 参数与上面的“更新任务”接口一致
```

创建成功后返回状态码201，以及JSON各式的任务对象。