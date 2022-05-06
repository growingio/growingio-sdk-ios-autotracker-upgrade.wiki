# Autotracker-upgrade-2to3-cdp 使用指南

如果您属于下列两种类型之一，可以使用此upgrade
- 2.0升级用户

1. 已集成`CDP 2.x 埋点SDK`
2. 想从 `埋点SDK` 迁移至 `无埋点SDK`
3. 想迁移到`3.x版本`

- 3.0想兼容运营SDK的用户

  使用**SDK 3.0的无埋点SDK**，又想使用**GrowingIO 运营SDK**用户。

## 集成步骤

1. 删除工程下的 `GrowingCDPCoreKit.framework` ，并在Podfile文件中添加

```c
pod 'GrowingAnalytics-upgrade/Autotracker-upgrade-2to3-cdp'
pod 'GrowingAnalytics-cdp/Autotracker'
```
并且pod建议**不要使用**动态库格式，请注释掉 `use_frameworks!`
```c
#use_frameworks! 
```
如果一定要使用动态库，请参考常见问题中的Q2。

2. 在`application:didFinishLaunchingWithOptions:`方法中，修改初始化方法为 `GrowingAutotracker`类的接口。

```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
    // 复制以下初始化代码
    GrowingTrackConfiguration *config = [[GrowingTrackConfiguration alloc] initWithProjectId:@"<#YourAccountId#>"];
    config.dataSourceId = @"<#YourDatasourceId#>";
    config.debugEnabled = YES;
    [GrowingAutotracker startWithConfiguration:config launchOptions:launchOptions];
   
  	...
    return YES;
}
```

3. 参考 [无埋点 SDK集成文档](https://github.com/growingio/growingio-sdk-ios-autotracker-cdp/wiki/%E6%97%A0%E5%9F%8B%E7%82%B9-SDK%E9%9B%86%E6%88%90%E6%96%87%E6%A1%A3)进行后续集成。

## 常见问题
Q1. 运营SDK适配版本有什么要求？

A: GrowingIO 采集SDK 在3.0及以上版本，GrowingIO 运营SDK 版本建议使用1.4.7及以上。

Q2. 使用 use_frameworks! 应该会导致编译时找不到 _OBJC_CLASS_$_Growing，该如何解决？

A: 按照以下步骤进行操作：

1. 按照 Autotracker-upgrade-2to3-cdp 使用指南集成步骤集成，不注释use_frameworks!，并执行 pod install

2. 在 Project -> General -> Frameworks, Libraries, and Embedded Content 点击加号，添加 Pods/GrowingAnalytics-upgrade/Autotracker-upgrade-2to3-cdp/Frameworks 目录下的 GrowingCDPCoreKit.xcframework

3. 选择 Embed 为 Do Not Embed

4. 通过 MobileDebugger 验证无埋点/埋点事件是否正常发送

5. 同样的，如果使用了GrowingIO 运营SDK，编译时找不到 _OBJC_CLASS_$_GrowingMonitorKit 等等，也要按照以上 2、3 步骤执行，目录为 Pods/GrowingAnalytics-upgrade/Upgrade-base/Frameworks/GrowingMonitorKit.xcframework
