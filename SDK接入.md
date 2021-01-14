## 1.配置maven仓库
### 在`project`的`build.gradle` 添加
```gradle
repositories {

             maven { url 'http://nexus.51tuiyi.com/repository/maven-releases/' }

             }
```
## 2.配置项目依赖
### 在`app`的`build.gradle`添加依赖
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