# Java SDK

Java SDK提供了接入功能：钱包地址生成、导入；账户未花费交易及余额查询；交易转账功能（与链节点通信）等。

## Java 安装指南

### 基本要求

* 需要在JDK1.6以上平台编译运行。

### 安装引入

#### 通过Gradle（推荐）
1、添加jcenter仓库，在项目的build.gradle文件中添加仓库配置：
```xml
allprojects {
    repositories {
		...
        jcenter()
    }
}
```
或者在module的build.gradle文件中添加仓库配置：
```xml
repositories {
    ...
    jcenter()
}
```

2、在项目模块build.gradle文件里面添加依赖：
```xml
dependencies {
    implementation 'com.dappley:java-sdk:0.10-alpha'
}
```
其中0.1-alpha可替换为最新版本号。

#### 通过Maven
在项目的Pom.xml中添加依赖：
```xml
<dependency>
    <groupId>com.dappley</groupId>
    <artifactId>java-sdk</artifactId>
    <version>0.10-alpha</version>
    <type>pom</type>
</dependency>
```
其中0.10-alpha可替换为最新版本号。
#### 通过引用SDK源码

从[项目主页](https://github.com/dappley/dappley-java/tree/master/java/DappleyJavaSdk)下载项目最新源码，将其中的java-sdk目录拷贝至开发者项目中，在项目的setting.gradle中添加：
```xml
include 'java-sdk'
```

在项目模块build.gradle文件里面添加依赖：
```xml
dependencies {
    implementation project(':java-sdk')
}
```

## Java使用教程
参见[Java使用教程](java_tutorial_cn)。


