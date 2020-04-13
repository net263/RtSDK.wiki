# 举手

集成此模块需要设置`GSBroadcastManager`代理`broadcastRoomDelegate`；

## 举手操作

1. 举手

```c
- (BOOL)handUp:(nullable NSString*)extraData;
```

2. 取消举手

```c
- (BOOL)handDown;
```
## 举手回调

1. 举手回调

```c
- (void)broadcastManager:(GSBroadcastManager*)manager handUpUser:(long long)userID extraData:(NSString*)data;
```

2.取消举手回调

```c
- (void)broadcastManager:(GSBroadcastManager*)manager handDownUser:(long long)userID;
```
 
