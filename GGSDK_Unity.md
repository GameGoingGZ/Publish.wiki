# GGBase Unity Plugin Integration

Version:2.6.0

```js
当前聚合版本
Firebase v9.1.0
Appsflyer v6.5.4
IronSource v7.2.3.1
Max v5.4.4
```

## 环境要求

2020.3.41 及以后版本

2021.3.12 及以后版本

⚠️**请勿使用2022版本，会出现一些第三方广告源的兼容性问题。**

### Android

`Minimum API Level`: Android 5.0(API level 21)+ 及以上

`Target API Level`:(API level 32)+ 及以上

### iOS

Xcode12及以上；

cocoapods；

首次对接，终端执行：

```c#
pod repo update 
```

## 集成

导入`GGBase_Unity_Plugin_xxxx.unitypackage`。

### 基础配置

点击 `GameGoing/基础配置` 进入配置界面，具体信息由运营提供。

### 广告源配置

##### 增删广告源

点击`Applovin/Integration Manager`，在弹出界面进行增删广告源操作。

![](https://github.com/GameGoingGZ/Publish/blob/main/pic/network_delete.png)

增删广告源后，执行菜单栏 `Assets` > `External Dependency Manager` > `Android Resolver` > `Force Resolve`

##### 开启Ad Review

Android 平台，点击`Applovin/Integration Manager`，在弹出界面进行操作：


![](https://github.com/GameGoingGZ/Publish/blob/main/pic/ad_review.png)

iOS平台，运营提供 `AppLovinQualityServiceSetup-ios.rb` 文件，放在xcode project 工程目录下，打开终端，进入目录文件夹下，执行：

```shell
ruby AppLovinQualityServiceSetup-ios.rb
```

##### 开启调试界面

```c#
GameGoing.Ad.ShowMaxMediationDebugger();//正式发布请勿调用
```

##### 注意事项

1.配置 ProjectSettings > Publishing Settings里启用 `Custom Main Gradle Template` 和 `Custom Gradle Properties Template`

2.增删广告源后，执行菜单栏 `Assets` > `External Dependency Manager` > `Android Resolver` > `Force Resolve`

3.iOS平台，请在 `Assets` > `External Dependency Manager` > `iOS Resolver` > `Settings` 中，下图的选项确保没有勾选：

![](https://github.com/GameGoingGZ/Publish/blob/main/pic/max_ios_resolver_setting.png)


### Firebase配置导入

导入具体平台的 Firebase 配置文件，配置文件从运营同学获取。

- **对于 Android** - 点击**下载 google-services.json**。

- 对于**iOS**平台，是**GoogleService-Info.plist**

  **重要提示**：使用 iOS 版 Firebase Unity SDK 时**请勿停用方法调配 (Method Swizzling)**。SDK 需要调配，如果禁止调配，关键的 Firebase 功能（如 FCM 令牌处理）将无法正常运行。

然后将您的配置文件移到 `Assets` 文件夹中。

（注意：firebase需要在安装了googleplaye上运行，不然会报错“Could not resolve all Firebase dependencies:UnavailableInvalid”错误信息）

### 发布配置

如图勾选。

![](https://github.com/GameGoingGZ/Publish/blob/main/pic/build_setting.png)


⚠️：若开发者有自定义的AndroidManifest.xml ，可不勾选"Custom Main Manifest"，并参考以下链接，兼容fireabase cloud messaging。

https://firebase.google.com/docs/cloud-messaging/unity/client#configuring_a_custom_entry_point_activity



## 接口使用

### 初始化

返回的`UserInfo`是基于GameGoing体系的用户信息，若开发者已有自己的用户体系，可忽略。

```c#
GameGoing.SDK.Init((GameGoing.UserInfo userInfo) => {
    if(userInfo.reward)
    {
        Debug.Log("激励用户");
    }
    else
    {
        Debug.Log("非激励用户");
    }
});
```

其中[UserInfo](#UserInfo)是用户信息。

### 事件监听

#### 全局广告展示

```c#
GameGoing.Events.onAdShowEvent += (bool show) => {

        if(show)
        {
            Debug.Log("广告界面展示，开发者可关闭音乐/音效、暂停游戏");
        }
        else
        {
            Debug.Log("广告界面关闭，开发者可打开音乐/音效、开始游戏");
        }
    };
```

#### 获取转化数据

需初始化之前添加。

```c#
GameGoing.Events.onConversionDataFinish += (GameGoing.ConversionData data) => {
    Debug.Log("获取转化数据：" + data.conversionData);
};
```

其中[ConversionData](#ConversionData)是转化数据。

#### Firebase 

需初始化之前添加。

```c#
GameGoing.Events.onFirebaseTokenReceived += (string token) => {
    Debug.Log("获取Firebase token:" + token);
};
```

#### 推送

需初始化之前添加。

```c#
GameGoing.Events.onRemoteKVReceived += (KeyValuePair<string, string> keyValuePair) => {
	Debug.Log("收到推送 键/值:" + keyValuePair);
};

GameGoing.Events.onRemoteMessageReceived += (string title,string body) => {
	Debug.Log("收到推送 消息: title" + title + "_ body:" + body);
};
```

### 广告

#### 激励视频

展示

```c#
/**
 * @param sceneId 场景Id（具体数值联系运营人员,或者各自策划提供）
 **/
GameGoing.Ad.ShowVideo("sceneId", () => {

            //激励用户，给用户奖励

        }, () => {

            //广告展示失败
        });
```

#### 插屏

展示

```c#
/**
 * @param sceneId 场景Id（具体数值联系运营人员,或者各自策划提供）
 **/
GameGoing.Ad.ShowInterstitial("sceneId", () => {

            //广告关闭

        }, () => {

            //广告展示失败

        });
```

#### Banner

展示

```c#
/**
 * @param sceneId 场景Id（具体数值联系运营人员）
 **/
GameGoing.Ad.Banner.Show("test", (adUnitId) => {
            //展示成功
        }, (adUnitId) => {
            //展示失败
        });
```

关闭

```c#
//隐藏
GameGoing.Ad.Banner.HideBanner();

//销毁
GameGoing.Ad.Banner.DestroyBanner();
```



### 统计

不带参数

```c#
GameGoing.Analytics.Track("event_name");



GameGoing.Analytics.TrackImmediately("event_name");//实时上报，谨慎使用，频繁调用将导致带宽压力
```

附带拓展参数

```c#
Dictionary<string, string> dict = new Dictionary<string, string>();
dict.Add("test_key","test_value");

GameGoing.Analytics.Track("event_name", dict);
//或
GameGoing.Analytics.Track("event_name", "test_key","test_value");//拓展参数必须以键值对出现
```

### 定时推送

添加定时任务

```c#
/// <summary>
///  添加推送
/// </summary>
/// <param name="uniqueId">唯一标志，开发者自定义，重复ID将会更新任务</param>
/// <param name="delay">延迟多久发送，单位：秒</param>
/// <param name="title">标题</param>
/// <param name="body">正文</param>
/// <param name="data">键值对数据，如果玩家点击通知栏进入游戏，则会收到此数据，格式：a;b,1;2(表示a=1,b=2),若无可为空</param>
/// <param name="onNetComplete">完成回调</param>
GameGoing.SDK.AddNotification("uniqueId", 20, "A Notification Title", "Hello,Gamegoing!","",(success, errorMsg) => {
  
      Debug.Log($"添加推送：{success}_{errorMsg}");

});
```

删除任务

```c#
/// <summary>
/// 移除推送
/// </summary>
/// <param name="uniqueId">唯一标志</param>
/// <param name="onNetComplete">完成回调</param>
GameGoing.SDK.RemoveNotification("uniqueId", (success, errorMsg) => {
            Debug.Log($"取消推送：{success}_{errorMsg}");
});
```

### 获取邀请链接

```c#
GameGoing.Social.FetchInviteLink("邀请码", (string inviteLink) => {
	Debug.Log("获取邀请链接：" + inviteLink);
});
```

### 网络接口

⚠️ ***注意：所有接口请在初始化完成后调用。***



#### 获取游戏配置

```c#
/// <summary>
/// 请求游戏配置
/// </summary>
/// <param name="bizCodes">请求的业务编码，多个之间使用半角逗号分隔</param>
/// <param name="completeAction"></param>
GameGoing.SDK.FetchGameConfig(string bizCodes, System.Action<bool, List<GameConfig>> completeAction)
```



## 其他功能

### 发送邮件

```c#
/// <summary>
/// 发送邮件，会调起系统邮件程序
/// </summary>
/// <param name="address">地址</param>
/// <param name="title">标题</param>
/// <param name="content">内容,可空</param>
GameGoing.SDK.SendEmail("xxx@xxx.com", "title", "content");
```

### 设备信息

```c#
GameGoing.PhoneInfoWrapper
```

其中[PhoneInfoWrapper](#PhoneInfoWrapper)是设备数据。

## 数据结构

### UserInfo

```c#
public class UserInfo
{
    /// <summary>
    /// 是否激励用户
    /// </summary>
    public bool reward;
    /// <summary>
    /// 用户ID
    /// </summary>
    public string uk;
    /// <summary>
    /// 活跃天数
    /// </summary>
    public int activeDays;
    /// <summary>
    /// 注册天数
    /// </summary>
    public int registerDays;
    /// <summary>
    /// 服务器时间戳
    /// </summary>
    public double serverTimeStamp;
}
```

### ConversionData

```c#
public class ConversionData
{
    /// <summary>
    /// 是否成功
    /// </summary>
    public bool success;
    /// <summary>
    /// 错误信息
    /// </summary>
    public string errorMsg;
    /// <summary>
    /// 原始数据
    /// </summary>
    public string conversionData;
    /// <summary>
    /// 渠道
    /// </summary>
    public string channel;
    /// <summary>
    /// 代理
    /// </summary>
    public string agency;
    /// <summary>
    /// 如果此安装来自邀请链接，此参数表示邀请者的邀请码
    /// </summary>
    public string inviteCode;
}
```

### PhoneInfoWrapper

```c#
//google id
string gaid { get; }

string oaid { get; }

string batid { get; }

string imei { get; }

string androidId { get; }

string country { get; }

string getOsVersionCode { get; }

string getOsVersionName { get; }

bool getAppInstall(string pkgName);

bool isVpn { get;  }

bool isRoot { get;  }

bool isNetAgency { get;  }

bool isChannelAgency { get; }

string VersionCode { get;  }

string VersionName { get;  }

string afInfo { get; set; }

string idfa { get; }

string idfv { get;  }

```

 

## 常见问题

**Q:Android 导入vungle广告源后打包报错；**

执行 【GameGoing--Android-解决Vungle冲突】进行修复。

**Q:首次打包“卡死”；**

android会下载依赖文件，iOS会执行pod install，造成“卡死”。

如果网络原因导致处理失败，可寻求对接同学帮助，提供下载好的依赖文件；

其中，android 平台将aar放入***Assets/Plugins/Android***目录下；iOS将文件放入***~/Library/Caches/CocoaPods/Pods/***下。

**Q:Android 打包报错;**

```xml
D8: Program type already present: com.google.firebase.unity.BuildConfig
java.lang.RuntimeException: java.lang.RuntimeException: com.android.builder.dexing.DexArchiveMergerException: Error while merging dex archives: 
Learn how to resolve the issue at https://developer.android.com/studio/build/dependencies#duplicate_classes.
Program type already present: com.google.firebase.unity.BuildConfig
```

将项目里面的Plugins/FirebaseApp.androidlib和FirebaseCrashlytics.androidlib里面改一下AndroidMainfest里面的package 属性。

把`FirebaseApp.androidlib`的包名改成 com.google.firebaseApp.unity,

`FirebaseCrashlytics.androidlib`里面的包名改成 com.google.firebaseCrashlyics.unity

**Q:Android平台下解决依赖时出现resolve失败提示;**
可能网络环境问题，在不需要翻墙的情况下，静等待大约30min可以解决。

**Q:为什么没有广告;**
可能Ironsource的广告没有进行配置。

**Q:出现报错信息Could not resolve all Firebase dependencies:UnavailableInvalid;**
可能设备中没有装GooglePlay服务。

**Q:Ironsource版本发现新版本是否需要升级;**
不需要。

**Q:更新SDK后打包出现报错;**
删除旧版本重新导入。


