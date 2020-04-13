# 用户状态
用户监听哪些用户进入，退出、以及状态改变信息；
集成此模块需要设置`GSBroadcastManager`代理`broadcastRoomDelegate`；

## 用户进入

```c
- (void)broadcastManager:(GSBroadcastManager *)manager didReceiveOtherUser:(GSUserInfo *)userInfo
```

有用户加入了直播，会调用此代理

## 用户退出

```c
- (void)broadcastManager:(GSBroadcastManager *)manager didLoseOtherUser:(long long)userID
```

有用户离开了直播，会调用此代理

## 用户状态改变

```c
- (void)broadcastManager:(GSBroadcastManager *)manager didUpdateUserInfo:(GSUserInfo *)userInfo updateFlag:(GSUserInfoUpdate)flag
```

用户的状态改变，会从此回调返回；

## 用户数目
统计总人数需要自行记录，通过用户进入，用户退出接口；
