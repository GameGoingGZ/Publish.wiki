# TYFSDK Integration

Version:2.6.1

## 集成

1.将 TYFBase_xxx.aar 放入libs 目录下。

2.app 级别 gradle 下增加

```xml
plugins {
    id 'com.android.application'
    id 'com.google.gms.google-services'
		id 'com.google.firebase.crashlytics'
}
```

```xml
repositories {
    flatDir {
        dirs 'libs'
    }
    mavenCentral()
    mavenLocal()

    google()
    maven { url "https://android-sdk.is.com" }
    maven { url "https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea" }
    maven { url "https://artifact.bytedance.com/repository/pangle" }
    maven { url "https://sdk.tapjoy.com" }
    maven {
        url "https://maven.google.com"
    }
}
```

```xml
dependencies {
    implementation fileTree(include: ['*.jar','*.aar'], dir: 'libs')
    
    
    implementation 'com.applovin:applovin-sdk:+'
    // Import the Firebase BoM
    implementation platform('com.google.firebase:firebase-bom:31.0.2')

    // When using the BoM, you don't specify versions in Firebase library dependencies

    // Add the dependency for the Firebase SDK for Google Analytics
    implementation 'com.google.firebase:firebase-analytics'
    implementation 'com.google.firebase:firebase-messaging'
    implementation 'com.google.firebase:firebase-crashlytics'

    implementation 'com.google.code.gson:gson:2.10'

    implementation 'com.appsflyer:af-android-sdk:6.9.0'
    implementation "com.android.installreferrer:installreferrer:2.2"

    implementation 'androidx.webkit:webkit:1.5.0'
}
```

 

```xml
apply plugin: 'applovin-quality-service'
applovin {
    apiKey 'xxxxxx'
}
```

其中apikey 由运营提供，也称为“ad review key”。

3.project 级别gradle  下增加：

```xml

buildscript {
    repositories {
        google()
        jcenter()
        mavenCentral()
        mavenLocal()

        maven { url "https://android-sdk.is.com" }
        maven { url "https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea" }
        maven { url "https://artifact.bytedance.com/repository/pangle" }
        maven { url "https://sdk.tapjoy.com" }
        maven {
            url "https://maven.google.com"
        }
        maven { url 'https://artifacts.applovin.com/android' }
        maven { url "https://jitpack.io" }

        maven { url "https://maven.google.com" }
    }
    
    dependencies {
       
        classpath "com.applovin.quality:AppLovinQualityServiceGradlePlugin:+"

        classpath 'com.google.gms:google-services:4.3.14'

				classpath 'com.google.firebase:firebase-crashlytics-gradle:2.9.2'

    }
}

allprojects {
    repositories {
        google()
        jcenter()
        maven { url "https://jitpack.io" }

    }
}

```

4.AndroidManifest.xml 增加

```xml
 <meta-data
            android:name="applovin.sdk.key"
            android:value="[xxxxxx]" />

        <service
```

其中 applovin sdk key  [xxxxxx] 由运营提供。

5.从运营获得 **google-services.json** 文件，放入app 根目录下。

6.proguard 规则添加：

```

-keep class com.tyf.**{*;}
-keep class com.appsflyer.** { *; }
-keep public class com.android.installreferrer.** { *; }


##---------------Begin: proguard configuration for Gson  ----------
# Gson uses generic type information stored in a class file when working with fields. Proguard
# removes such information by default, so configure it to keep all of it.
-keepattributes Signature

# For using GSON @Expose annotation
-keepattributes *Annotation*

# Gson specific classes
-dontwarn sun.misc.**
#-keep class com.google.gson.stream.** { *; }

# Application classes that will be serialized/deserialized over Gson
-keep class com.reward.wall.easy.bean.** { <fields>; }

# Prevent proguard from stripping interface information from TypeAdapter, TypeAdapterFactory,
# JsonSerializer, JsonDeserializer instances (so they can be used in @JsonAdapter)
-keep class * extends com.google.gson.TypeAdapter
-keep class * implements com.google.gson.TypeAdapterFactory
-keep class * implements com.google.gson.JsonSerializer
-keep class * implements com.google.gson.JsonDeserializer

# Prevent R8 from leaving Data object members always null
-keepclassmembers,allowobfuscation class * {
  @com.google.gson.annotations.SerializedName <fields>;
}

# Retain generic signatures of TypeToken and its subclasses with R8 version 3.0 and higher.
-keep,allowobfuscation,allowshrinking class com.google.gson.reflect.TypeToken
-keep,allowobfuscation,allowshrinking class * extends com.google.gson.reflect.TypeToken

##---------------End: proguard configuration for Gson  ----------
```

## 增加广告源

https://dash.applovin.com/documentation/mediation/android/mediation-adapters 

在这个网址中，勾选运营要求的广告源，将自动生成的dependencies 复制到app 级别的gradle 文件中即可。

#### Ad Manager

注意，如果需要添加  Ad Manager,需要在 `AndroidManifest.xml` 文件中添加：

```
  <meta-data
      android:name="com.google.android.gms.ads.AD_MANAGER_APP"
      android:value="true"/>
```

指定Ad Manager Adapter 版本：

```
implementation 'com.applovin.mediation:google-ad-manager-adapter:21.2.0.0'
```

#### Ad Mob

如果需要添加Ad Mob,需要在 `AndroidManifest.xml` 文件中添加：

```
<manifest>
    <application>
        <!-- Sample Ad Manager app ID: ca-app-pub-3940256099942544~3347511713 -->
        <meta-data
            android:name="com.google.android.gms.ads.APPLICATION_ID"
            android:value="ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy"/>
    </application>
</manifest>
```

从运营处可获得；

#### Bigo[new]

```
implementation 'com.bigossp:max-mediation:3.0.3.0'
```

#### NetMarvel [new]

将  NMSDK-vx.x.x.aar和 MaxApater-vxxxxx.aar 放入libs 目录下。

## 接口使用

### 初始化

配置参数。

在 Application 中添加

```java
public class MyApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
      
       	TYFLib.getInstance().onApplicationCreate(this);//追踪create

        TYFConfig.getInstance()
                .setAppKey("xx")
                .setAppSecret("xx")
                .setUmkAppId("xx")
                .setAfDevKey("xx")//appsflyer dev key
                .setOneLinkID("xx")//appsflyer one link id
                .setVideoUnitId("xx")//视频ID
                .setInsUnitId("xx")//插屏ID
          			.setAppOpenUnitId("xx")//开屏ID
          			.setNmKey("xxxx")//nm 广告源的key,运营提供，如不需要可不填
                .setServerUrl("xx")//业务域名，https://开头
                .setStatUrl("xx")//统计域名，https:// 开头
                .setDebug(false)//是否测试环境
                .setPrintLog(true);//是否打印sdk log


    }

    @Override
    public void onTerminate() {
        super.onTerminate();

        TYFLib.getInstance().onApplicationTerminate(this);//追踪Terminate
    }
}

```

在最先启动的 activity 中调用初始化接口：

```java

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.xxxxx);


        TYFLib.getInstance().init(this, new ActionCallback<UInfo>() {
            @Override
            public void OnCompleted(boolean success, UInfo responseBean) {
                
								//初始化完成


            }
        });
        
    }
}
```

其中UInfo 结构如下

```java
    /// <summary>
    /// 是否激励用户
    /// </summary>
    public boolean reward ;
    /// <summary>
    /// 用户ID
    /// </summary>
    public String uid;
    /// <summary>
    /// 活跃天数
    /// </summary>
    public int huoyueDays;
    /// <summary>
    /// 注册天数
    /// </summary>
    public int zhuceDays;
    /// <summary>
    /// 服务器时间戳
    /// </summary>
    public long  serverTimeStamp ;

    /// <summary>
    /// 服务器时间
    /// </summary>
    public String now;

    /// <summary>
    /// 国家
    /// </summary>
    public String local;
    /// <summary>
    /// 注册时间
    /// </summary>
    public long createTimeStamp ;


    /// <summary>
    /// 邀请码
    /// </summary>
    public String yaoqingma;
```

### 广告

#### 激励视频

```java
    /**
     * 展示激励视频广告
     *
     * @param scene    广告场景，开发者自定义，用于统计不同场景的广告表现
     * @param listener 回调事件
     */
TYFLib.getInstance().showVideo("test_video", new GGRewardVideoListener() {
            @Override
            public void onFialed() {

            }

            @Override
            public void onReward() {
                Log.d("开发者奖励用户");
            }
        });
```

#### 插屏

```java


 /**
     * 展示插屏广告
     *
     * @param scene    广告场景，开发者自定义，用于统计不同场景的广告表现
     * @param listener 回调事件
     */
TYFLib.getInstance().showInterstitial("test_ins", new GGInterstitialListener() {
            @Override
            public void onFialed() {

              //展示失败
            }

            @Override
            public void onHide() {

							//关闭
            }
        });
```

#### 开屏

不支持自动关闭

```java
//展示开屏广告
TYFLib.getInstance().showAppOpen("app_open_ad",new GGAppOpenListener() {
    @Override
    public void onFialed() {
			//展示失败，可以执行进入应用逻辑
    }

    @Override
    public void onHide() {


    }
});

```

#### 原生[new]

```java
//展示
/**
 * 显示原生广告【模版样式】
 *
 * @param context   
 * @param scene     广告场景，开发者自定义，用于统计不同场景的广告表现
 * @param container 广告容器 FrameLayout
 * @return
 */
nativeAdapter = TYFLib.getInstance().showNativeAd(MainActivity.this,  "test", nativeAdLayout, new GGNativeAdListener() {
            @Override
            public void onFialed() {
                
            }

            @Override
            public void onShow() {

            }
        });

//销毁
nativeAdapter.destroy();
nativeAdapter = null;

```

原生广告有 【小】和【中】（Small 和 Medium）两种尺寸，【小】最小尺寸为 300 * 120dp ，【中】最小尺寸为 300 * 250dp。当然，高度越高，广告的媒体信息显示越完整。

### 统计

```java
  /**
   * 统计
   *
   * @param eventName 事件名
   */
TYFLib.getInstance().track("eventName");
```

```java
  /**
   * 即时统计
   *
   * @param eventName 事件名
   * @param args      键值对，最终将以 map 形式上报
   */
TYFLib.getInstance().track("eventName","info_key1","info_value1","info_key2",222);
```

注意，trackImmediately 的事件将即时上报，**除了核心打点外，建议少用**，尤其有保活方案的应用。

```java
/**
打点到 appsflyer
*/
TYFLib.getInstance().trackToAF(String eventName,@Nullabl Map<String, Object> obj);

```

```java
/**
打点到 firebase
*/
TYFLib.getInstance().trackToFirebase(String eventName,@Nullable Bundle bundle);
```

### 网络接口

#### 获取游戏配置

```java
/**
 * 获取远程配置
 *
 * @param bizCodes 配置ID，可用逗号','拼接，如config1,config2,config3
 */
TYFLib.getInstance().fetchRemoteConfig("id1,id2", new ActionCallback<SettingInfo[]>() {
      @Override
      public void OnCompleted(boolean success, SettingInfo[] responseBean) {
          if (success && responseBean != null && responseBean.length != 0) {
              for (SettingInfo item : responseBean) {
                  if (item.code.equals("id1")) {
											//item.setting.toString() 属于id1配置
											
                  }
              }
          } 
                  
      }
});
```

#### 获取策略

```java
/**
 * 获取远程策略
 *
 * @param bizCodes 策略ID，可用逗号','拼接，如config1,config2,config3
 */
TYFLib.getInstance().fetchRemoteStrategy("id1,id2", new ActionCallback<ABData[]>() {
    @Override
    public void OnCompleted(boolean success, ABData[] responseBean) {
        if (success) {
            for (ABData item : responseBean) {
                for (ABField field : item.fields) {

                    if (field.fkey.equals("id1")) {
                        //field.fvalue 属于id1 的策略，字符串
                    } 
                }

            }

        }

    }

});
```

#### 添加定时Firebase推送

先保证配置时有添加此配置： TYFConfig.*getInstance*().setUmkAppId("umkid") 

其中umkid 从运营获得。

```java
/**
 * 添加定时推送
 *
 * @param uniqueId 唯一标识，可以是随机字符串,同个标识再次调用会刷新
 * @param delay    延迟几秒发送，单位（秒）
 * @param title    推送标题
 * @param body     推送正文
 * @param data     数据，可为空
 * @param callback     回调，可为空
 */
TYFLib.getInstance().addNotification("uniqueId",100,"title","content",null,callback);
```

#### 删除定时Firebase推送

```java
/**
 * @param uniqueId 唯一标志
 * @param callback 回调，可为空
 * @description 取消推送
 */
TYFLib.getInstance().removeNotification("uniqueId",callback)
```

### 其他

#### 监听内置事件

内置了一些事件，通过EventBus分发

```java
@Override
public void onStart() {
   super.onStart();
   TYFBus.register(this);
}

@Override
public void onStop() {
   super.onStop();
   TYFBus.unregister(this);
}


@Subscribe(threadMode = ThreadMode.MAIN)
public void onSDKEvent(TYFEvent event) {

    if(event.type == TYFEvent.TYPE.AD_ON_INITIALIZED)
    {
        nativeLayout.setVisibility(View.VISIBLE);

    }
    else if(event.type == TYFEvent.TYPE.AD_ON_OPEN_READY)
    {
        
    }
}

//其中事件类型如下
 public enum TYPE
{
    /**
     * 广告展示
     */
    AD_ON_SHOW,
    /**
     * 广告关闭
     */
    AD_ON_HIDE,
    /**
     * 广告初始化完成
     */
    AD_ON_INITIALIZED,
    /**
     * 开屏广告加载成功，仅触发一次
     */
    AD_ON_OPEN_READY,
    /**
     * 开屏广告加载失败
     */
    AD_ON_OPEN_FAILED,
    /**
     * sdk初始化完成
     */
    ON_SDK_INITIALIZED,
    /**
     * 本地货币发生变化，
     */
    ON_BALANCE_MODIFY,
}

```

#### 分发事件

```java
//如：资产发生改变
TYFBus.post(new TYFEvent(TYFEvent.TYPE.ON_BALANCE_MODIFY));
```

#### 获取渠道

sdk 初始化完成后

```
TYFLib.getInstance().getChannel();
```

#### 获取GAID

sdk 初始化完成后

```
TYFLib.getInstance().getGAID();
```

## 版本记录

### v2.6.1

> 发布时间 2023/7/11
>
> 1.升级Bigo聚合；
>
> 升级说明：
>
> ```
> implementation 'com.bigossp:max-mediation:3.0.3.0'
> ```
