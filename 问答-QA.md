# 问答
问答模块集成，提供数据接口，界面需要用户自己开发；

集成此模块需要设置`GSBroadcastManager`代理`qaDelegate`；

## 问答实体

`GSQuestion`类。包括以下属性

```c
@property (nonatomic, strong)NSString* questionID; 问题ID
@property (nonatomic, strong)NSString* questionContent 问题内容
@property (nonatomic, assign)long long ownerID 问题发送者ID
@property (nonatomic, strong)NSString *ownerName; 问题发送者用户名
@property (nonatomic, assign)long long questionTime;问题发起时间
@property (nonatomic, strong)NSArray *answers; 问题答案
@property (nonatomic, assign)BOOL isPublished; 问题是否发布
@property (nonatomic, assign)BOOL isAssignedToPanelist; 问题是否分配给嘉宾
@property (nonatomic, assign)BOOL isNowReplyingByVoice; 问题是否语音回复中
@property (nonatomic, assign)BOOL isRepliedByVoice; 问题是否语音恢复结束
@property (nonatomic, assign)BOOL IsReplyByVoice; 问题是否已经加入语音回复
```

其中`answers`数组存储的是`GSAnswer`实体数组
```c
/**
 *  问答模式中的答案数据
 */
@interface GSAnswer : NSObject
@property (nonatomic, strong)NSString* answerID; 答案ID
@property (nonatomic, assign)long long ownerID; 答案作者的用户ID
@property (nonatomic, strong)NSString* ownerName; 答案作者的用户名
@property (nonatomic, assign)long long answerTime; 作答时间
@property (nonatomic, strong)NSString *answerContent; 答案内容
@end
```
## 回调代理
问题的状态改变代理，包括收到一个新问题，问题被发布，取消发布等
```c
- (void)broadcastManager:(GSBroadcastManager*)broadcastManager question:(GSQuestion*)question updatesOnStatus:(GSQaStatus)status
```
通过`status`判断问答类型，来分别处理

> 注：自己发送的问答数据回调也会返回，用户如需过滤，需要自行处理；

## 问答权限

1. 个人问答权限

```c
- (void)broadcastManager:(GSBroadcastManager*)broadcastManager didSetQaEnabled:(BOOL)enabled QuestionAutoDispatch:(BOOL)autoDispatch QuestionAutoPublish:(BOOL)autoPublish;
```

- enabled为YES表示可以发送问答

- autoDispatch为YES表示自动派发给嘉宾

- autoPublish为YES表示自动发布

通过`PC端`可以设置，见下图：

![](https://github.com/net263/Document/blob/master/Resources/chat-pc/person_forbid_qa_chat.png)

> 注：问答的全局设置中，返回回调暂时没有问答的key，只能设置个人问答权限；