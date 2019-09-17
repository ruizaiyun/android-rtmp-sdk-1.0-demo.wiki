欢迎
===
### 2019-05-07 ruizaiyun-android-rtmp-sdk-1.0-demo v2.1.0

### 功能完善&bug修复
* 修复部分推流异常和无法录制声音的问题
* 兼容push-d1的域名推流
* 优化推流demo的ui交互
* 添加对聊天信息的转义处理
* 聊天信息添加支持多行显示
* 调整分享功能的文本信息
* 添加双指缩放可调整焦距
* 调整清晰度对应的推流码率
* 兼容全面屏手机的全屏适配

### 升级jar包
* polyvRTMP2.0.0.jar -> polyvRTMP2.1.0.jar
* polyvRTMPChat1.0.7.jar -> polyvRTMPChat1.0.8.jar

### 升级源码包
* polyvRTMPSources2.0.0.jar -> polyvRTMPSources2.1.0.jar



### 2018-12-14 ruizaiyun-android-rtmp-sdk-1.0-demo v2.0.0
### 重大更新
* 统一demo中的资源命名规则，都加上polyv_rtmp前缀。如果是从1.0版本升级到这个版本，所有使用到demo中的资源都需要更新。

### 新增接口
* `PolyvRTMPView`增加多个`beginLive`多态接口，用于替代以前的`capture`接口，`capture`接口可以继续使用，但不建议使用。

### 功能完善&bug修复
* 优化开始推流的逻辑。
* 取消手动设置appId和appSecret，改为由登陆接口自动获取。见`PolyvApplication`注释，和`PolyvRTMPView.capture`方法注释。
* 优化混淆配置。

### 升级jar包
* polyvRTMP1.0.8.jar -> polyvRTMP2.0.0.jar

### 升级源码包
* polyvRTMPSources1.0.8.jar -> polyvRTMPSources2.0.0.jar




---
### 2018-2-2 ruizaiyun-android-rtmp-sdk-1.0-demo v1.0.8
### 新增功能
* demo中增加断流提示，见`PolyvMainActivity`的`polyvRTMPView.setOnDisconnectionListener`示例代码。

### 新增接口
* `PolyvRTMPView`增加多个`capture`多态接口，推流后会更新推流类型。
* `PolyvRTMPView`增加`setOnCallbackSessionIdListener`接口，设置获取场次Id回调。

### 功能完善&bug修复
* 修改错误提示，见`PolyvMainActivity`的`polyvRTMPView.setOnErrorListener`示例代码。

### 升级jar包
* polyvRTMP1.0.7.jar -> polyvRTMP1.0.8.jar

### 升级源码包
* polyvRTMPSources1.0.7.jar -> polyvRTMPSources1.0.8.jar



### 2017-9-28 ruizaiyun-android-rtmp-sdk-1.0-demo v1.0.7
### 更新功能
* 修复华为手机推流ios端观看黑屏的问题。

### 升级jar包
* polyvRTMP1.0.6.jar -> polyvRTMP1.0.7.jar
* polyvRTMPChat1.0.6.jar -> polyvRTMPChat1.0.7.jar

### 升级源码包
* polyvRTMPSources1.0.6.jar -> polyvRTMPSources1.0.7.jar



### 2017-7-20 ruizaiyun-android-rtmp-sdk-1.0-demo v1.0.6
### 更新功能
* 修复推流过程中静音，然后再开启声音，仍然没有声音的问题。

### 升级jar包
* polyvRTMP1.0.5.jar -> polyvRTMP1.0.6.jar
* polyvRTMPChat1.0.5.jar -> polyvRTMPChat1.0.6.jar

### 升级源码包
* polyvRTMPSources1.0.5.jar -> polyvRTMPSources1.0.6.jar



### 2017-6-27 ruizaiyun-android-rtmp-sdk-1.0-demo v1.0.5
### 更新功能
* 修改推流界面的错误提示，从toast提示改为确认弹出框提示，断开连接提示没有修改。
* 修改推流帧率从原来的15改为20。

### 升级jar包
* polyvRTMP1.0.4.jar -> polyvRTMP1.0.5.jar
* polyvRTMPChat1.0.4.jar -> polyvRTMPChat1.0.5.jar

### 升级源码包
* polyvRTMPSources1.0.4.jar -> polyvRTMPSources1.0.5.jar



### 2017-6-13 ruizaiyun-android-rtmp-sdk-1.0-demo v1.0.4
### 新增功能
* 添加启动页。
* 4.4及以上添加沉浸式状态栏。

### 更新功能
* 更换app icon和登录页背景图。
* 修改应用名称。
* 默认的推流清晰度改为超清。

### 功能完善&bug修复
* 聊天室添加验证登录信息是否为空。
* 修复已保存的登录信息，在更改密码再次登录成功时，还是保存旧的密码的问题。

### 升级jar包
* polyvRTMP1.0.3.jar -> polyvRTMP1.0.4.jar
* polyvRTMPChat1.0.3.jar -> polyvRTMPChat1.0.4.jar

### 升级源码包
* polyvRTMPSources1.0.3.jar -> polyvRTMPSources1.0.4.jar

***
##### 欢迎来到ruizaiyun-android-rtmp-sdk-1.0-demo的Wiki。
##### 文档内容中的代码都可以从项目中找到。
##### 如果本内容与代码不符，以代码为准。
##### 如果发现内容不符，请好心的提醒我们，我们将马上修改，thanks。