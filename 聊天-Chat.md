# 聊天
聊天模块集成，提供数据接口；
集成此模块需要设置`GSBroadcastManager`代理`chatDelegate`；

## 聊天实体
聊天数据`GSChatMessage`主要包括：
- text 消息纯文本
- richText 消息富文本
- userInfo发送者用户信息
- type聊天类型
注：`userInfo`默认没有值，需要在回调中自己将`user`设置给`userInfo`属性
## 消息发送
1. 发送私人消息给指定用户

```c
- (BOOL)sendMessage:(nonnull GSChatMessage*)msg toUser:(long long)userID;
```

2. 发送消息给嘉宾

```c
- (BOOL)sendMessageToPanelist:(nonnull GSChatMessage*)msg;
```

3. 发送公共消息

```c
- (BOOL)sendMessageToPublic:(nonnull GSChatMessage*)msg;
```

## 聊天消息回调
对于消息，需要判断发送者，相关回调如下
1. 私聊回调

```c
- (void)broadcastManager:(GSBroadcastManager *)broadcastManager didReceivePrivateMessage:(GSChatMessage *)msg fromUser:(GSUserInfo *)user
```

2. 公聊回调

```c
- (void)broadcastManager:(GSBroadcastManager *)broadcastManager didReceivePublicMessage:(GSChatMessage *)msg fromUser:(GSUserInfo *)user
```

3. 嘉宾聊天回调
```c
- (void)broadcastManager:(GSBroadcastManager *)broadcastManager didReceivePanelistMessage:(GSChatMessage *)msg fromUser:(GSUserInfo *)user
```
通过`user`实体判断消息来源，对于私聊，消息接收者为自己。
## 聊天审核
聊天审核即为`聊天消息`删除，`PC端`发起后，会从此回调返回。
1. 根据用户ID删除聊天信息
```c
- (void)broadcastManager:(GSBroadcastManager*)broadcastManager didChatCensorByUserID:(long long)userId
```
这个回调表示删除这个用户的聊天信息
2、根据消息ID删除聊天信息
```c
- (void)broadcastManager:(GSBroadcastManager*)broadcastManager didChatCensorByMsgID:(NSString*)msgID
```
这个回调表示删除该聊天消息
开启`聊天审核`在`PC端`操作

![](https://github.com/net263/Document/blob/master/Resources/chat-pc/delete_chat.png)

然后在聊天区可以删除
 

或者选择删除该用户的消息

## 房间是否禁止聊天

组织者可以设置房间是否允许聊天

```c
- (BOOL)broadcastManager:(GSBroadcastManager *)manager saveSettingsInfoKey:(NSString *)key numberValue:
```

(int)value通过此回调来返回
这个配置项在PC端可以配置，见下图

![](https://github.com/net263/Document/blob/master/Resources/chat-pc/forbit_chat.png)

## 个人是否被禁言
在直播间允许聊天的情况下，组织者可以设置某人禁言，阻止其发送消息；

相关回调为：

```c
- (void)broadcastManager:(GSBroadcastManager*)broadcastManager didSetChattingEnabled:(BOOL)enabled;
```

PC禁言操作如下：
 
![](https://github.com/net263/Document/blob/master/Resources/chat-pc/forbid_qa_chat.png)