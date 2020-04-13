# 桌面共享
集成此模块需要设置`GSBroadcastManager`代理`desktopShareDelegate`； 
1. 桌面共享开启
```c
- (void)broadcastManager:(GSBroadcastManager*)manager didActivateDesktopShare:(long long)userID
```

由于桌面共享的优先级也大于直播，这里如果有直播视频，需要取消订阅
```c
    if (activeUserId != 0) {
        [self.manager undisplayVideo:activeUserId];
    }
```
同时这里需要显示桌面共享视图；

2. 软解数据回调

```c
- (void)broadcastManager:(GSBroadcastManager*)manager renderDesktopShareFrame:(UIImage*)videoframe
```
这里需要将数据传给视图
3. 硬解回调
```c
- (void)OnAsData:(unsigned char*)data dataLen: (unsigned int)dataLen width:(unsigned int)width height:(unsigned int)height
```
这里需要将数据传给视图
```c
[_ASView hardwareAccelerateRender:data size:dataLen dwFrameFormat:0];
```

备注：硬解软解取决于`GSBroadcastManager`的配置`hardwareAccelerateASDecodeSupport`，当`YES`为硬解，`NO`为软解；

4. 桌面共享关闭代理
```c
- (void)broadcastManagerDidInactivateDesktopShare:(GSBroadcastManager*)manager
```
这里需要移除相关的桌面共享视图，同时恢复之前取消订阅的直播视频；
```c
    [_ASView removeFromSuperview];

    // 如果桌面共享前，有摄像头视频在直播，需要在结束桌面共享后恢复
    if (activeUserId != 0) {
        [self.manager displayVideo:activeUserId];
    }
```
4. 当收到`didSetVideo: active:`某一路视频激活回调时，如果此时处于`桌面共享`，则作废此次操作，因为桌面共享`优先级`大于直播（仅当单路视频时这样处理）

 
