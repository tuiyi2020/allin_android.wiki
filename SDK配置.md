## 配置项目AndroidManifest.xml 
### 添加权限
```xml
<uses-permission android:name="com.asus.msa.SupplementaryDID.ACCESS" />
<uses-permission android:name="freemme.permission.msa" />
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```
集成穿山甲需要添加以下权限
穿山甲将通过此权限在Android R系统上判定广告对应的应用是否在用户的app上安装，避免投放错误的广告
```xml
<uses-permission android:name="android.permission.QUERY_ALL_PACKAGES"/>
```
### 在application标签下添加
```xml
<application
    android:networkSecurityConfig="@xml/network_security_config"
    android:requestLegacyExternalStorage="true"
    tools:replace="android:networkSecurityConfig" //爱奇艺需要添加
    android:usesCleartextTraffic="true">
```
### 在res/xml目录下，新建一个xml文件network_security_config
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="true" />
</network-security-config>
```
### 如果您选择中含有穿山甲平台请添加
```xml
<provider
      android:name="com.bytedance.sdk.openadsdk.TTFileProvider"
      android:authorities="${applicationId}.TTFileProvider"
      android:exported="false"
      android:grantUriPermissions="true">
      <meta-data
           android:name="android.support.FILE_PROVIDER_PATHS"
           android:resource="@xml/file_paths" />
</provider>
<provider
      android:name="com.bytedance.sdk.openadsdk.multipro.TTMultiProvider"
      android:authorities="${applicationId}.TTMultiProvider"
      android:exported="false" />
```
### 在res/xml目录下，新建一个xml文件file_paths，在该文件中添加如下代码：
```xml
<?xml version="1.0" encoding="utf-8"?>
<paths xmlns:android="http://schemas.android.com/apk/res/android">
   <!--为了适配所有路径可以设置 path = "." -->
   <external-path name="tt_external_root" path="." />
   <external-path name="tt_external_download" path="Download" />
   <external-files-path name="tt_external_files_download" path="Download" />
   <files-path name="tt_internal_file_download" path="Download" />
   <cache-path name="tt_internal_cache_download" path="Download" />
</paths>
```
### 添加混淆

`minSdkVersion >= 15`
`Sdk`不能再次混淆，否则可能会造成无法计费。  
如需要混淆需要在`proguard-rules.pro`文件中加入
```pro
-keep class cn.imeiadx.jsdk.** {*;}
-keep class cn.imeiadx.jsdk.**
-keep class com.bun.miitmdid.core.** {*;}
-keep class com.tuiyi.allin.** {*;}
-keep class com.tuiyi.allin.**
```
