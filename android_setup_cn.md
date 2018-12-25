# Android SDK

Android SDK提供了接入功能：钱包地址生成、导入；账户未花费交易及余额查询；交易转账功能（与链节点通信）。

## Android 安装指南

### 基本要求

* 需要在API level16 以上平台运行。

### 安装引入

#### 通过Gradle（推荐）
1、添加jcenter仓库，在项目的build.gradle文件中添加仓库配置：
```xml
allprojects {
    repositories {
        jcenter()
    }
}
```
2、在项目app模块build.gradle文件里里面添加依赖：
```xml
dependencies {
    implementation 'com.dappley:android-sdk:0.2-alpha'
}
```
其中0.2-alpha可替换为最新版本号。

#### 通过引用SDK源码

从[项目主页](https://github.com/dappley/dappley-java)下载项目最新源码，将其中的sdk目录拷贝至开发者项目中，在项目app模块build.gradle文件里面添加依赖：
```xml
dependencies {
    implementation project(':sdk')
}
```

## Android使用教程
参见[Android使用教程](android_tutorial_cn)。


