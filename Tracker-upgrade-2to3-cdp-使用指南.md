# Tracker-upgrade-2to3-cdp 使用指南

仅适用于想使用`运营SDK 2.0`，且只想使用`埋点SDK CDP 3.0`的用户。

## 集成步骤

1. 删除工程下的 `GrowingCDPCoreKit.framework` ，并在Podfile文件中添加

```c
pod 'GrowingAnalytics-upgrade/Tracker-upgrade-2to3-cdp'
pod 'GrowingAnalytics-cdp/Tracker'
```
并且pod不要使用动态库格式，请注释掉 `use_frameworks!`
```c
#use_frameworks! 
```

2. 在`application:didFinishLaunchingWithOptions:`方法中，且在初始化方法之前，调用`[Growing upgrade]` ，并修改初始化方法为 `GrowingTracker`类的接口。

```c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
    [Growing upgrade];
    GrowingTrackConfiguration *config = [[GrowingTrackConfiguration alloc] initWithProjectId:@"a500f222e29e3b0c"];
    config.dataSourceId = @"b4a81e6c07645691";
    config.debugEnabled = YES;
    [GrowingTracker startWithConfiguration:config launchOptions:launchOptions];
   
  	...
    return YES;
}
```

3. 参考 [无埋点 SDK集成文档](https://github.com/growingio/growingio-sdk-ios-autotracker-cdp/wiki/%E6%97%A0%E5%9F%8B%E7%82%B9-SDK%E9%9B%86%E6%88%90%E6%96%87%E6%A1%A3) 进行进行后续集成。

