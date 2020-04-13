# web布局回调

对于web布局回调，用户在客户端修改web布局配置时，会回调给`SDK`。

其代理方法位于`broadcastRoomDelegate`中的

```c
- (void)broadcastManager:(GSBroadcastManager *)manager webLayoutChanged:(NSInteger)value
```

其中value代表布局类型 ，值含义如下

```c
//0 文档为主
//1 视频最大化
//2 文档最大化
//3 视频为主
```

设置`broadcastRoomDelegate`的代理后即可回调，相关实现可参照`GSSingleVideoViewController`代码。

