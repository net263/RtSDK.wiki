# 文档
文档模块
## 文档显示
```c
    _docView = [[GSDocView alloc]initWithFrame:CGRectMake(8, 64+20,Width-16,(Width-16)*3/4)];
    [_docView setBackgroundColor:0.5 green:0.5 blue:0];
    self.docView.showMode = GSDocViewShowModeHeightFit;
    [self.view addSubview:_docView];
    self.docView.delegate = self;
```

文档视图设置显示模式是靠`showMode`设置，设置背景颜色使用
```c
- (void)setBackgroundColor:(int)red
                     green:(int)green
                      blue:(int)blue;
```
同时需要将文档视图赋值给`GSBroadcastManager`，`self.broadcastManager.documentView = self.docView`;
到此显示文档视图逻辑完成。
# 文档发布
## 发布白板
- 第一步：创建白板
```c
 _state.isWhite = 1; //标记白板flag
 [self.broadcastManager publishDocNewWhiteboard:@"docTest" createOnce:NO];
```
其中`docTest`表示文档名称，`createOnce`是否创建单例

- 第二步：处理回调
```c
// 文档打开代理
- (void)broadcastManager:(GSBroadcastManager *)manager didOpenDocument:(GSDocument *)doc
{
    if (_state.isWhite) {
        [self.broadcastManager publishDocGotoPage:doc.docID pageId:0 sync2other:YES];
    }
}
```
在文档打开代理中，调用`publishDocGotoPage`方法(转到该文档某页)，即可显示白板
## 发布图片
- 第一步：获取`图片image`，并压缩成`JPEG`
```c
NSData *imageData = UIImageJPEGRepresentation(image,0.93);
```
- 第二步：命名文档
```c
unsigned int m_docId= [self.broadcastManager publishDocOpen:@"文档名称"];
```
- 第三步：传输数据

```c
BOOL isSuccess=   [self.broadcastManager publishDocTranslataData:m_docId pageHandle:0 pageWidth:imageW pageHeight:imageH bitCounts:32 titleText: @"" fullText:@"" aniCfg: @""pageComment: @""data:imageData];
[self.broadcastManager publishDocTranslateEnd:m_docId bSuccess:isSuccess];
```

- 第四步：显示文档
```c
[self.broadcastManager publishDocGotoPage:m_docId pageId:0 sync2other:YES];
```
调用`publishDocGotoPage`方法(转到该文档某页)，即可显示图片
# 文档代理
1. 文档模块初始化反馈代理
```c
- (void)broadcastManager:(GSBroadcastManager*)manager didReceiveDocModuleInitResult:(BOOL)result;
```
2. 文档打开代理
```c
- (void)broadcastManager:(GSBroadcastManager *)manager didOpenDocument:(GSDocument*)doc;
```
3. 文档关闭代理
```c
- (void)broadcastManager:(GSBroadcastManager *)manager didCloseDocument:(unsigned)docID;
```
4. 文档切换代理
```c
- (void)broadcastManager:(GSBroadcastManager*)manager didSlideToPage:(unsigned)pageID ofDoc:(unsigned)docID step:(int)step;
```
5. 文档收到标注代理
```c
- (void)broadcastManager:(GSBroadcastManager*)manager didReceiveAnno:(GSAnnoBase*)anno onPage:(unsigned int)pageID ofDoc:(unsigned int)docID ;
```
6. 文档删除标注代理
```c
- (void)broadcastManager:(GSBroadcastManager*)manager didRemoveAnno:(long long)annoID onPage:(unsigned int)pageID ofDoc:(unsigned int)docID;
```
7. 文档页加载完成代理
```c
- (void)broadcastManager:(GSBroadcastManager*)manager didFinishLoadingPage:(GSDocPage*)page ofDoc:(unsigned int)docID;
```
8. 文档是否保存到服务器代理
```c
- (void)broadcastManager:(GSBroadcastManager*)manager doc:(unsigned int)docID savedOnServer:(BOOL)bSaved bySelf:(BOOL)isBySelf;
```

# 主动绘制标注
需要主动绘制标注的用户，参考下面所述：
```c
//标注的类型
typedef NS_ENUM(NSInteger, GSDocumentAnnoType){
    GSDocumentAnnoTypeNull = 0x00,//空标注
    GSDocumentAnnoTypePoint,//点标注
    GSDocumentAnnoTypeFreePen,//自由笔标注
    GSDocumentAnnoTypeCleaner,//橡皮擦
    GSDocumentAnnoTypeText,//文字标注
    GSDocumentAnnoTypeCircle,//圆标注
    GSDocumentAnnoTypeRect,//矩形标注
    GSDocumentAnnoTypeLine,//直线标注
    GSDocumentAnnoTypeLineEx,//加强版直线标注
    GSDocumentAnnoTypePointEx,//加强版点标注
    GSDocumentAnnoTypeFreePenEx,//加强版自由笔标注
};
```
`RtSDK`支持`标注绘制`，可显示的标注类型见上述枚举。其中`点标注`、`加强版点标注`是无法绘制；`文字标注`需要在`PC端`进行；
开始标注的步骤：

1. 创建相关的`GSDocView`视图，设置好代理，同时以组织者的身份进入

2. 设置`GSDocView`的标注模式为`YES`，`isAnnomationMode`置为`YES`

3. 设置`GSDocView`的标注类型，使用方法`-(void)setDocAnnoType:(GSDocumentAnnoType)docAnnoType`

完成3步后，手指触动，绘制对应图形。

数据传递到服务器，上述操作只会在本地绘制`图形`，若需同步各个端的标注内容，需要上传到服务器。在下述`代码1`收到标注的`GSDocView`代理方法中，发布标注。

```c
代码1
- (void)docView:(GSDocView*)docview anno:(GSAnnoBase*)anno pageID:(unsigned int)pageID docID:(unsigned int)docID {//主动绘制标注时数据回调
    if ([anno isKindOfClass:[GSAnnoCleaner class]]) {
        GSAnnoCleaner *cleaner = anno;
        if (cleaner.removedAnnoID == 0) { //删除全部标注
            [[GSBroadcastManager sharedBroadcastManager] publishDocRemoveAllAnnotation:docID pageId:pageID];
        }else{ //删除单条
            [[GSBroadcastManager sharedBroadcastManager] publishDocRemoveAnnotation:docID pageId:pageID GSAnnoBase:cleaner];
        }
    }
    [[GSBroadcastManager sharedBroadcastManager] publishDocAddAnnotation:docID pageId:pageID GSAnnoBase:anno];
}
```

到此，标注数据同步完毕，各个端看到的标注内容一致；
# 标注删除

1. 使用橡皮擦删除

即设置`isAnnomationMode`为`YES`
`setDocAnnoType`为`GSDocumentAnnoTypeCleaner`
然后即可点击标注清除

2. 根据自身角色全部删除

调用`GSDocView`的`[self.docView cleanAllAnnos]`方法，之后会在

```c
- (void)docView:(GSDocView*)docview anno:(GSAnnoBase*)anno pageID:(unsigned int)pageID docID:(unsigned int)docID
```

方法中收到删除全部标注的回调，即`代码1`的处理

3. 撤回操作

调用`GSDocView`的`undo（撤回操作`）与`redo（恢复操作）`方法

# 文档视图代理
1. 主动绘制标注时数据回调
```c
- (void)docView:(GSDocView*)docview anno:(GSAnnoBase*)anno pageID:(unsigned int)pageID docID:(unsigned int)docID;
```
请在此处处理删除单个标注，全部标注，和添加标注的逻辑，代码见`代码1`


2. 返回当前页文档包含的动画步骤
```c
- (void)docView:(GSDocView *)docview pageAnimationCount:(int)animationCount;
```
3. 返回`undo redo`数组中的记录数量

```c
- (void)docView:(GSDocView *)docview undoCount:(int)undoCount redoCount:(int)redoCount;
```

4. 检测到文档向左滑动(自己触发的)

```c
- (void)docViewSlideToLeft:(GSDocView*)docView;
```

此处可以根据当前的`GSDocPage`进行翻页
5. 检测文档向右滑动(自己触发的)
```c
- (void)docViewSlideToRight:(GSDocView *)docView;
```
此处可以根据当前的`GSDocPage`进行翻页
用户可以通过代理实现其自定义需求。

6. 文档打开完成
```c
- (void)docViewOpenFinishSuccess:(GSDocPage*)page docID:(unsigned)docID;
```
# 文档翻页
先获取文档实体
```c
// 文档打开代理
- (void)broadcastManager:(GSBroadcastManager *)manager didOpenDocument:(GSDocument *)doc
{ 
    _document = doc;
}
```
操作文档翻页，在左滑回调中
```c
- (void)docViewSlideToLeft:(GSDocView*)docView {  //<--- 左滑  文档向前翻页 + 1
    if (_document.pages.count > 1) {
        if (_document.currentPageIndex + 1 <  _document.pages.count) {
            BOOL success = [self.manager publishDocGotoPage:_document.docID pageId:(_document.currentPageIndex + 1) sync2other:YES];
            if (success) {
                _document.currentPageIndex ++;
            }
        }
    }
}
```
在右滑回调中

```c
- (void)docViewSlideToRight:(GSDocView *)docView { //--> 右滑  文档向后翻页 - 1
    if (_document.pages.count > 1) {
        if (_document.currentPageIndex - 1 >= 0) {
            BOOL success = [self.manager publishDocGotoPage:_document.docID pageId:(_document.currentPageIndex - 1) sync2other:YES];
            if (success) {
                _document.currentPageIndex --;
            }
        }
    }
}
```
`_document`为当前文档实体
 
