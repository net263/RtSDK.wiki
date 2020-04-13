# 点赞勋章

集成此模块需要设置`GSBroadcastManager`代理`praiseDelegate`；

## 模块配置

对于点赞勋章，需要先判断是否支持

```c

- (BOOL)broadcastManager:(GSBroadcastManager *)manager saveSettingsInfoKey:(NSString *)key numberValue:(int)value
```

当`key`为`@"favour.enable"`并且`value`为`1`时，表示`点赞`可用；

当`key`为`@"medal.enable"`并且`value`为`1`时，表示`勋章`可用；

## 默认值设置

对于`点赞勋章`，需要设置默认值

`GSBroadcastManager`的`favour`和`medal`属性分别表示`点赞默认值`和`勋章默认值`，这两个属性在没有主动调用`SetPraiseInfo`时，会自动设置为其值；

在调用获取接口，或者`SetPraiseInfo`接口后，会在下述回调返回：

```c
- (void)OnPraiseInfo:(int) nResult strPraiseType:(GSPraiseType)strPraiseType userinfo:(GSPraiseUserInfo*) userinfo
```

## 获取接口

获取点赞勋章接口

```c
- (BOOL)GetPraiseInfo:(GSPraiseType) strPraiseType llUserID:(LONGLONG) llUserID
```
根据`strPraiseType`设置，来确认获取的那种信息，随后会在下述回调返回：

```c
- (void)OnGetPraiseTotal:(int) nResult strPraiseType:(GSPraiseType)strPraiseType dwTotal:(unsigned int) dwTotal
```

这里获取点赞/勋章的总数信息；

## 发送点赞/勋章

1. 发送接口

```c
- (BOOL) SendPraise:(GSPraiseType) strPraiseType userID:(LONGLONG) llToUserID strToUserName:(NSString*)strToUserName strComment:(NSString*)strComment
```

2. 发送回调

```c
- (void) OnSendPraiseNotify:(GSPraiseType)strPraiseType userID:(long long)userID toUser:(long long)toUserID time:(unsigned int)time srcUserinfo:(GSPraiseUserInfo *)src dstUserinfo:(GSPraiseUserInfo *)dst
```

## 勋章点赞排行
1. 获取点赞勋章排行
```c
- (BOOL) GetPraiseRecvList:(GSPraiseType) strPraiseType dwMaxUser:(DWORD) dwMaxUser
```
2. 获取勋章点赞排行
```c
- (void) OnGetPraiseRecvList:(int) nResult strPraiseType:(GSPraiseType)strPraiseType praises:(NSArray<GSPraiseInfo*>*) dwTotal
```
 
