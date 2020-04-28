# 视频参数配置

对于视频模块，当需要打开自己的摄像头时，用户可以自定配置参数，修改`GSBroadcastManager`的`videoConfiguration`属性，此属性默认为：

- `视频比例` ：`4x3`

- 视频期望分辨率大小：`640x480`

- 摄像头输出方向：`竖向`

- 摄像头前后：`采用前置摄像头`

- 美颜是否开启：`默认开启`

预览视图填充方式：`kGPUImageFillModePreserveAspectRatioAndFill`

# 视频比例

对应修改`videoConfiguration`的`cropMode`属性用户可以设置 `4x3 16x9 9x16` 三种，具体见`GSCropMode`枚举

- `GSCropMode4x3`: 在竖屏采集是，将采集的视频按 `w:h = 4:3` 的比例裁剪

- `GSCropMode16x9`:  在竖屏采集是，将采集的视频按 `w:h = 16:9` 的比例裁剪

- `GSCropMode9x16`:  在竖屏采集是，将采集的视频按 `w:h = 9:16` 的比例裁剪

如果是竖屏直播，请使用`9x16`比例，横屏直播使用`4x3`和`16x9`比例。

# 视频分辨率期望大小

表示最终发出数据的分辨率值，对应修改`videoConfiguration`的`videoSize`属性，视频分辨率大小设置一般为 `352x288 640x480 1280x720 1920x1080`，设置的分辨率会根据视频比例裁剪，例如：

设置视频分辨率期望大小为`640x480`，而视频比例设置的为`16x9`，那么视频默认会以`16x9`比例裁剪，则最终分辨率为`640x368`

# 水印设置

参考`demo`下`GSSingleVideoViewController`的`saveSettingsInfoKey`回调中有关水印代码

# 其他参数

对于帧率，最大帧间隔，是否开启美颜，水印视图，摄像头方向以及前后等，参考GSLiveVideoConfiguration属性修改，其中摄像头方向和前后，美颜效果可以实时更改，更改方法见单路视频说明，其他属性在打开摄像头前就需要设置。

# 单路视频

视频功能集成请参考`demo`中的`GSSingleVideoViewController`（单路视频），实现此模块功能前提是已经加入了直播，请参考文档快速集成部分说明。
集成此模块需要设置`GSBroadcastManager`代理`videoDelegate`；

## 创建GSVideoView视图

```c
_videoView = [[GSVideoView alloc] initWithFrame:YourFrame];
[GSBr]
```

在`3.7.2`之后的版本中，视频渲染可以选择配置硬解`OpenGL`模式，相关方法为

```c
- (instancetype)initWithFrame:(CGRect)frame renderMode:(GSVideoRenderMode)mode
_videoView.videoViewContentMode = GSVideoViewContentModeRatioFit;
```

其中`videoViewContentMode`枚举如下：

```c
typedef NS_ENUM(NSUInteger, GSVideoViewContentMode){
    GSVideoViewContentModeFill, //拉伸填充
    GSVideoViewContentModeRatioFit, //保持比例， 显示全尺寸
    GSVideoViewContentModeRatioFill //保持比例填充，会被截取
};

```

然后在数据回调中用创建的视图接收数据：

```
// 摄像头或插播视频每一帧的数据代理，软解
- (void)broadcastManager:(GSBroadcastManager*)manager userID:(long long)userID renderVideoFrame:(GSVideoFrame*)videoFrame
{
    if (_state.isLod && userID == LOD_USER_ID) {
        
    }else if (userID == activeUserId) {
        
    }else{
        return;
    }
    dispatch_async(dispatch_get_global_queue(0, 0), ^{
        // 指定Videoview渲染每一帧数据
        [_videoView renderVideoFrame:videoFrame];
    });
    
}


// 硬解数据从这个代理返回
- (void)OnVideoData4Render:(long long)userId width:(int)nWidth nHeight:(int)nHeight frameFormat:(unsigned int)dwFrameFormat displayRatio:(float)fDisplayRatio data:(void *)pData len:(int)iLen
{
    if ( userId == LOD_USER_ID) {
        
    }else if (userId == activeUserId) {
        
    }else{
        return;
    }
    
    [_videoView hardwareAccelerateRender:pData size:iLen dwFrameFormat:dwFrameFormat];
    
}
```

这里推荐使用`硬解`，`hardwareAccelerateVideoDecodeSupport`设置为`YES`

当桌面共享时，数据回调会从以下返回:

```
#if 1
//新版
- (void)broadcastManager:(GSBroadcastManager *)manager receiveSoftBuffer:(GSGLBuffer *)buffer {
    // 指定Videoview渲染每一帧数据
    if (_state.isAS) {
        [_videoView renderAsVideoByBuffer:buffer];
    }
}
#else
// 桌面共享视频每一帧的数据代理, 软解数据
- (void)broadcastManager:(GSBroadcastManager*)manager renderDesktopShareFrame:(UIImage*)videoFrame {
    // 指定Videoview渲染每一帧数据
    if (_state.isAS) {
        [_videoView renderAsVideoByImage:videoFrame];
    }
}
#endif

- (void)OnAsData:(unsigned char*)data dataLen: (unsigned int)dataLen width:(unsigned int)width height:(unsigned int)height {
    
    if (_state.isAS) {
        [_videoView hardwareAccelerateRender:data size:dataLen dwFrameFormat:0];
    }
}
```



## 摄像头操作

1. 打开自己的摄像头（任何人都可以打开自己的）

```c
- (BOOL)activateCamera:(BOOL)backCamera landscape:(BOOL)landscape
```

2. 关闭自己的摄像头

```c
- (BOOL)inactivateCamera;
```

3. 打开指定用户的摄像头（组织者操作）

```c
- (BOOL)activateUserCamera:(long long)userID;
```

4. 关闭指定用户的摄像头

```c
- (BOOL)inactivateUserCamera:(long long)userID;
```

5. 前后摄像头切换

```c
- (void)rotateCamera;
```



打开自己摄像头是属于自己的预览视图，需要设置

```
/**
 *  摄像头预览显示视图
 */
@property (nullable, nonatomic, weak) UIView *preview;
```

才会正常显示

## 音频操作

1. 打开自己的麦克风

```c
- (BOOL)activateMicrophone;
```

2. 关闭自己的麦克风

```c
- (BOOL)inactivateMicrophone;
```

3. 打开指定用户的麦克风

```c
- (BOOL)activateUserMicrophone:(long long)userID;
```

4. 关闭指定用户的麦克风

```c
- (BOOL)inactivateUserMicrophone:(long long)userID;
```

## 音频输出路由选择

通过设置`[GSBroadcastManager sharedBroadcastManager].defaultAudioOutport` 值，可以选择默认情况下的音频输出。`0`为`听筒/蓝牙`，`1`为`扬声器`。此值不会影响蓝牙耳机的连接，只会在断开蓝牙耳机后生效

1. 在插上蓝牙耳机之前，如果发生路由改变，默认使用该值代表的输出
2. 在插上蓝牙耳机之后，如果路由发生改变，还是蓝牙播放，待蓝牙耳机拔掉或失效后，默认使用该值代表的输出


# Webcast站点下的视频加载

首先，划分两个概念，在`webcast`站点上，`A`用户打开了`摄像头`（`training站点`下为`上提问席`操作），`B`用户打开了摄像头，且`B`用户被置为直播视频（`training站点`下为`上讲台`操作）。

3. 收到一路视频回调

```c
- (void)broadcastManager:(GSBroadcastManager*)manager didUserJoinVideo:(GSUserInfo *)userInfo
```

此时`A`和`B`都会在此回调中返回，你可以在此回调中订阅你需要显示的用户

订阅接口为`- (BOOL)displayVideo:(long long)userID`

4.某一路摄像头视频被激活

```c
- (void)broadcastManager:(GSBroadcastManager*)manager didSetVideo:(GSUserInfo*)userInfo active:(BOOL)active
```

此时`B`的`UserInfo`会在此回调返回，而`A`不会（由于历史原因，这个返回会重复调用1次，用户可以自行过滤）。

此时我们需要`订阅该路`视频，订阅视频表示将会收到该路视频的数据回调

订阅接口为`- (BOOL)displayVideo:(long long)userID`，对于自己的视频被激活，我们不需要订阅，只需要显示本地预览,本地预览参考`GSBroadcastManager`的`preview`属性。

5.某个用户退出视频

```c
- (void)broadcastManager:(GSBroadcastManager*)manager didUserQuitVideo:(long long)userID
```

当`A`关闭摄像头后，即会再次回调中返回，同理`B`也是，但`B`由于是`激活视频`，同时也会在回调`2`中返回，只是`active`为`NO`。


# Training小班课站点下的视频加载

在`training`站点小班课上，A用户被上提问席操作，B用户被上讲台操作。
注意：只有小班课场景不一样，大讲堂不包括在内。
所有相关回调都在一个回调函数中执行

```c
- (void)broadcastManager:(GSBroadcastManager *)manager didReceiveBroadcastInfoKey:(NSString *)key value:(long long)value
```

这里的`key`值的不同代表不同的操作

当`key`为`"user.asker"、"user.asker.1"、"user.asker.2"、"user.asker.3"`时，表示这是提问席操作，对应的`value`为`0`时表示`下提问席`，当`value`不为`0`时，则传输的是`上提问席`用户的`userId`，表示的是`上提问席`，这里的`key`在`多路视频`中使用较多。

当`key`为`"user.rostrum"`时，表示这是讲台操作，对应的`value`为`0`时表示下讲台，当`value`不为`0`时，则传输的是`上提问席`用户的`userId`，表示的是`上讲台`

上述两种操作都应该打开用户的摄像头，即调用

```c
- (BOOL)activateCamera:(BOOL)backCamera landscape:(BOOL)landscape
```

方法来打开自己的摄像头，上讲台操作需要将视频置为直播视频，但时机需要在视频`didUserJoinVideo`之后调用

```c
- (BOOL)setVideo:(long long)userID active:(BOOL)active
```

将视频激活（即置为直播视频）；

# 视频邀请互动

场景说明：现有`组织者A`在`PC`端，观看者`B`、`C`在移动端观看.

1. `A`想打开`B`的摄像头，使得`A`和`C`都能看到，故`A`在`PC端`打开`B`的视频

2. `B`收到打开视频的回调，此时`B`获取摄像头权限，获取后打开自己的摄像头，使得`A`和`C`能看到。此时`B`自己本地看到的是自己摄像头的预览视图，对于`A`和`C`来说，是通过视频数据加载而来的视频视图。

`Training`小班课下打开摄像头即为`上提问席`（直接`上讲台`也会打开摄像头）

实现步骤如下：

1.预览视图的创建，需要在打开摄像头回调之前赋值给`GSBroadcastManager`的`videoView`属性

2.对于视频邀请互动，RtSDK会在代理方法中回调

```c
-(BOOL)broadcastManagerDidStartCaptureVideo:(GSBroadcastManager*)manager

```

表示摄像头打开，并开始采集数据。

在这里或在此之前需要将`GSBroadcastManager`的`videoView`属性赋值。

小班课`下上讲台`需要先打开`摄像头`，然后在进行`setVideo`操作，故小班课需要判断`是否为上讲台`，并`setVideo`

```c
if ([self.askKey isEqualToString:@"user.rostrum"]) {
        [[GSBroadcastManager sharedBroadcastManager] setVideo:self.userId active:YES];
}
```

`非小班课(例如training下的大讲堂和webcast站点的所有直播)`可以忽略上述说明；

打开之后也会收到`didUserJoinVideo`的回调，前面有此回调说明；

3.摄像头关闭会从以下回调

```c
- (void)broadcastManagerDidStopCaptureVideo:(GSBroadcastManager*)manager
```

此次需要隐藏预览视图；

关闭摄像头之后，也会收到`didUserQuitVideo`回调，前面有此回调说明；


## 视频数据的接收

1. 软解

```c
- (void)broadcastManager:(GSBroadcastManager*)manager userID:(long long)userID renderVideoFrame:(GSVideoFrame*)videoframe
```

软解数据从此回调中返回，通过`GSVideoView`的`renderVideoFrame`接口接收，同时由于插播和桌面共享优先级大于直播视频，这里需要判断是否为插播和桌面共享，不是才能进行数据接收渲染。

2. 硬解

```c
- (void)OnVideoData4Render:(long long)userId width:(int)nWidth nHeight:(int)nHeight frameFormat:(unsigned int)dwFrameFormat displayRatio:(float)fDisplayRatio data:(void *)pData len:(int)iLen

```

硬解数据从此回调返回，插播和桌面共享判断也需要。
硬解对比软解，软解更耗费`CPU`性能，发热更严重。

软硬解的切换，通过`GSBroadcastManager`的`hardwareAccelerateVideoDecodeSupport`来配置。

可以查看 [流程图](https://github.com/net263/RtSDK/wiki/%E6%B5%81%E7%A8%8B%E5%9B%BE) 进行理解 