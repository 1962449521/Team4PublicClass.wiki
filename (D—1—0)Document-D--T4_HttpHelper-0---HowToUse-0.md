### HowToUse:
   在已引入第三方库AFNetWorking的前提下，将工程T4_HttpHelper中的T4_HttpHelper/T4_HttpHelper文件夹(只含两个文件)拷贝至自建工程，
并在[工程名]-prefix.pch引入头文件 #import "T4_HttpHelper.h" 
### ClassName:
    T4_HttpHelper
### Description:
    *对第三方库AFNetWorking做了简化使用封装；
    *在网络情况发生变化时，抛出通知，
    通知名为全局常量T4_HTTP_ACCESS_STATUS_CHANGE_NOTIFICATION；
    网络变动结果以userinfo读取，
     e.g. userInfo:@{@"isConnectionOK":@NO, @"isWiFiOK":@NO}
    *只提供了同步访问方法，如需异步，请使用GCD(dispatch_asyn)方法实现。
### Usage(同步):
    e.g.
     NSString *urlPath = @"https://api.app.net/stream/0/posts/stream/global";
    [T4HttpHelper connectAPIPath:urlPath submitParam:nil httpMethod:Get successBlock:^(NSDictionary *responseDic)     
    {
        NSLog(@"%@",responseDic);
    } errorBlock:^(NSError *error) {
        NSLog(@"%@",error.description);
    }];
### Usage(异步，ps. SVProgressHUD为三方库):
    e.g.
     NSString *urlPath = @"https://api.app.net/stream/0/posts/stream/global";
    [SVProgressHUD show];
    dispatch_async(dispatch_get_global_queue(0, 0), ^{
        [T4HttpHelper connectAPIPath:urlPath submitParam:nil httpMethod:Get successBlock:^(NSDictionary *responseDic) {
            dispatch_async(dispatch_get_main_queue(), ^{
                NSLog(@"%@",responseDic);
                [SVProgressHUD dismiss];
            });
        } errorBlock:^(NSError *error) {
            dispatch_async(dispatch_get_main_queue(), ^{
                NSLog(@"%@",error.description);
                [SVProgressHUD dismiss];

            });
        }];
    });



### params comments
 *  simple way to connect HTTP API
 *
 *  @param apiPath      eg. @"http://test.com/testAPI"
 *  @param paraDic      eg. @{@"user": @"Mitty"}
 *  @param method       eg. Get
 *  @param successBlock success handle  eg. ^(NSDictionary *responseDic) { NSLog(@"%@",responseDic);}
 *  @param errorBlock   error handle    eg. ^(NSError *error) { NSLog(@"%@",error.description); }];}
