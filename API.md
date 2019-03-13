本页面将会介绍 Pigeon API 使用方式

Token 可以在你登陆后，网站右侧查看。

## 消息发布
Endpoint：`POST /?s=newpost&token=<你的 Token>`

POST 字段

| 字段 | 介绍 | 必须 | 可选值 |
| ---- | ---- | ---- | ---- |
| content | 消息内容 | 是 | 无 |
| ispublic | 消息类型 | 是 | 0 所有人可见 / 1 登录后可见 / 2 仅自己可见 |

返回 `Successful`，错误会返回错误原因。

## 消息删除
Endpoint：`GET /?s=deletepost&id=<消息 ID>&token=<你的 Token>`

返回 `Successful`，错误会返回错误原因。

## 更改消息类型
Endpoint：`GET /?s=changepublic&id=<消息 ID>&newstatus=<新的消息类型>&token=<你的 Token>`

消息类型：0 所有人可见 / 1 登录后可见 / 2 仅自己可见

## 获取消息

还没写