点名功能在`PC端`操作，`SDK`负责处理相关回调；
集成此模块需要设置`GSBroadcastManager`代理`broadcastRoomDelegate`；

![](https://github.com/net263/Document/blob/master/Resources/chat-pc/rollcall.png)

设置点名时间后即可开始；

- 点名倒计时

```c
- (void)broadcastManager:(GSBroadcastManager*)manager checkinRequestCountingDownFrom:(NSInteger)number;
```

Number表示倒计时的时间（秒）

- 用户回应点名

```c
- (void)broadcastManager:(GSBroadcastManager*)manager checkinRequestResponsedUser:(long long)userID;
```
