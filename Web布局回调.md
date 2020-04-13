# web布局回调
对于`web布局回调`，用户在客户端修改`web布局`配置时，会回调给`SDK`。
其代理方法位于`delegate`中的
```c
- (void)playerManager:(GSPPlayerManager *)playerManager didReceiveMediaModuleFocus:(GSModuleFocusType)focus
```
其中`focus`代表布局类型 ，值含义如下
```c
//0 文档为主
//1 视频最大化
//2 文档最大化
//3 视频为主
```

设置`delegate`的代理后即可回调，相关实现可参照`GSVideoViewController`代码。
