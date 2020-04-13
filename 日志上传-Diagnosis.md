# 日志上传
此模块代码请参考`GSDiagnosisViewController`，日志上传模块输入`GSCommonKit`的功能，需要导入头文件`#import <GSCommonKit/GSDiagnosisInfo.h>`，日志上传分为2种：

1. 代码主动上传
2. 网页获取日志

# 代码主动上传

第一步，需要在`application:didFinishLaunchingWithOptions: `方法中调用`[[GSDiagnosisInfo shareInstance] redirectNSlogToDocumentFolder]`;

作用为将控制台输出输出到文件（此操作会导致控制台无日志输出，我们做了判断，故当手机连接`xcode`调试时，不会输出到文件，文件内容为空）

> 致歉：日志系统是拦截xcode日志输出的方式，我们后续会使用`ASL`来重定向，尽量不影响用户的开发日志

第二步，在触发事件中调用下列方法（仅供参考）
```c
    __block MBProgressHUD *hud = nil;
    [GSDiagnosisInfo shareInstance].upLoadResult = ^(GSDiagnosisType type, NSString *errorDescription) {
        [hud hide:YES];
        if (type == GSDiagnosisUploadSuccess) {
            [MBProgressHUD showHint:@"上传成功"];
        }else if (type == GSDiagnosisUploadNetError) {
            [MBProgressHUD showHint:@"文件上传发生错误"];
        }else if (type == GSDiagnosisPackError) {
            [MBProgressHUD showHint:@"文件打包出错"];
        }else if (type == GSDiagnosisSubmitXMLInfoError){
            [MBProgressHUD showHint:@"提交回执数据出错"];
        }
        hud = nil;
    };
    [[GSDiagnosisInfo shareInstance] ReportDiagonseEx];
    hud = [MBProgressHUD showMessage:@"发送日志中"];
```
即先设置`block回调`，再进行`ReportDiagonseEx`日志上传


# 网页获取日志
第一步，需要在`application:didFinishLaunchingWithOptions:` 方法中调用`[[GSDiagnosisInfo shareInstance] redirectNSlogToDocumentFolder]`;

第二步，登陆`gsis`相关站点（此处以`http://gsis.gensee.com/gsis/site`为例）

 ![](https://github.com/net263/Document/blob/master/Resources/room/diagonise_1.png)

点击日志获取，选择你要获取日志的方式即可（`3.7`之后支持`PlayerSDK`）
 
![](https://github.com/net263/Document/blob/master/Resources/room/diagonise_2.png)

操作完即可获取日志，刷新页面即可
# 本地xcode提取

对于链接xcode测试的app，直接在控制台中可以去掉，且不会记录到日志文件中。

👇只对不链接xcode的情况进行说明：

1.	手机链接`xcode`
2.	`选择xcode顶部编辑栏->Window->Devices and Simulators`
3.	选择对应的应用，并下载`container`
4.	在取下来的`Container`中，`AppData/Documents/Diagnosis`目录下即可找到日志文件，`zip`后缀为历史日志，`log`后缀为当前次日志