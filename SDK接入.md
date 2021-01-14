### 1.配置maven仓库
在`project`的`build.gradle` 添加
```gradle
repositories {

             maven { url 'http://nexus.51tuiyi.com/repository/maven-releases/' }

             }
```
### 2.配置项目依赖
在`app`的`build.gradle`添加依赖
```gralde
dependencies {
    //allin核心库（必选）
    implementation 'com.tuiyi.sdk:allin:1.0.0'
    //oaid（建议选择可能会影响广告计费，自集成oaid不选）
    implementation 'com.tuiyi.lib:oaid:1.0.1'
    //推易sdk（根据注册情况可选）
    implementation 'com.tuiyi.sdk:jsdk:1.0.7'
    //广点通sdk（根据注册情况可选）
    implementation 'com.tuiyi.lib:gdt:1.0.0'
    //京准通sdk（根据注册情况可选）
    implementation 'com.tuiyi.lib:jd:1.0.0'
    //穿山甲sdk（根据注册情况可选）
    implementation 'com.tuiyi.lib:tt:1.0.0'
}
```
### 3.配置项目AndroidManifest.xml 
添加权限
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
在application标签下添加
```xml
<application
    android:networkSecurityConfig="@xml/network_security_config"
    android:requestLegacyExternalStorage="true"
    android:usesCleartextTraffic="true">
```
如果您选择中含有穿山甲平台请添加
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
在res/xml目录下，新建一个xml文件file_paths，在该文件中添加如下代码：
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
