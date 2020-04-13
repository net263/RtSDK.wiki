# 多路视频
多路视频请在理解`单路视频`基础下开发，视频功能集成请参考`demo`中的`GSMutiVideoViewController（多路视频）`，实现此模块功能前提是已经`加入了直播`，请参考`加入直播`部分说明。
`多路视频`的情况下我们需要`订阅多路视频`，意味着我们需要创建`多个视图`来接收`视频数据`，此时`插播`和`桌面共享`根据目的需要来设定`优先级`，即可以同时显示`插播`和`多路视频`，或同时显示`桌面共享`和`多路视频`。对于`SDK`来说，只是多`订阅`了几路`视频通道`。

## 订阅

```c
- (void)broadcastManager:(GSBroadcastManager*)manager didUserJoinVideo:(GSUserInfo *)userInfo
- (void)broadcastManager:(GSBroadcastManager*)manager didActivateDesktopShare:(long long)userID
```
收到用户加入`视频`和`桌面共享`开启都是同一个逻辑，即以`userID`创建视图，订阅该路视频，并显示
对于小班课则是下面回调
```c
- (void)broadcastManager:(GSBroadcastManager *)manager didReceiveBroadcastInfoKey:(NSString *)key value:(long long)value
```

通过判断`key`为`"user.asker"、"user.asker.1"、"user.asker.2"、"user.asker.3"、"user.rostrum"`时，订阅视频，并以`userID`创建对应视图，然后显示；自己的视频以预览视图显示；
## 取消订阅

```c
- (void)broadcastManager:(GSBroadcastManager*)manager didUserQuitVideo:(long long)userID
- (void)broadcastManagerDidInactivateDesktopShare:(GSBroadcastManager*)manager

```

收到用户`退出视频`和`桌面共享关闭`都是同一个逻辑，即移除`userID`对应的`视图`，`取消订阅`该路视频；

对于`小班课`则是下面回调
```c
- (void)broadcastManager:(GSBroadcastManager *)manager didReceiveBroadcastInfoKey:(NSString *)key value:(long long)value
```
通过判断`key`为`"user.asker"、"user.asker.1"、"user.asker.2"、"user.asker.3"、"user.rostrum"`，`value`为`0`时，取消订阅视频，并以`userID`创建对应视图，然后显示；自己的视频以`预览视图`显示，只需要移除`预览视图`

## 视频渲染
视频渲染回调与单路视频一致，只是需要判断`userID`，来使用对应的视图接收数据；
自己的视频以`预览视图`显示时，视图`不用`接收视频数据；
