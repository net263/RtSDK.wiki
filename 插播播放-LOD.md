# 插播播放（媒体共享）
插播视频的ID固定为 `0x7f00000000000000`，其他摄像头视频的`ID`是对应用户的`userID`，这里定义`宏`

```c
#define LOD_USER_ID (0x7f00000000000000)
```

# 插播逻辑

1. 当收到`didUserJoinVideo`用户加入视频时，需要判断是否是插播ID
当为插播时，需要取消订阅当前直播视频，并订阅插播

```c
if (userInfo.userID == LOD_USER_ID) {
        _state.isLod = 1;
        [self.manager undisplayVideo:activeUserId];
        [self.manager displayVideo:LOD_USER_ID];
}
```

2. 当收到`didUserQuitVideo`用户退出视频时，也需要判断是否为插播，为插播时，如果之前有直播视频则恢复订阅

```c
if (userID == LOD_USER_ID) {
        _state.isLod = 0;
        [self.manager undisplayVideo:LOD_USER_ID];
        if (activeUserId) {
            [self.manager displayVideo:activeUserId];
        }
}	
```

3. 当收到`didSetVideo: active:`某一路`视频激活`回调时，如果此时处于`插播`，则作废此次操作，因为插播优先级大于直播（仅当单路视频时这样处理）

# 插播状态

集成此模块需要设置`GSBroadcastManager`代理`lodDelegate`； 

```c

- (void) OnLodJoinConfirm:(BOOL) bRet;
- (void) OnLodFailed:(NSString*)strid;

- (void) OnLodStart:(GSLodItem*) pLiveodItem;
- (void) OnLodSkip:(GSLodItem*) pLiveodItem;
- (void) OnLodPause:(GSLodItem*) pLiveodItem;
- (void) OnLodStop:(GSLodItem*) pLiveodItem;
//这里表示有插播资源播放
- (void) OnLodPlaying:(GSLodItem*) pLiveodItem;
//由于插播资源可以随时添加删除，这里表示有插播资源添加
- (void) OnLodResourceAdd:(GSLodItem*) lodData;
//由于插播资源可以随时添加删除，这里表示有插播资源删除
- (void) OnLodResourceRemove:( NSString* ) strid;


```

相关代理请查看代码
 
