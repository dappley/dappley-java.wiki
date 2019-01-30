# FAQ
* 接入SDK后APP编译报错？
	
	> Error: Cannot fit requested classes in a single dex file (# methods: 124709 > 65536)

	在APP的build.gradle文件中添加：

	```xml
	android {
	    defaultConfig {
	        multiDexEnabled true
	    }
	}
	```

	在APP的Application文件中覆写attachBaseContext方法：
	
	```java
	@Override
    protected void attachBaseContext(Context base) {
        super.attachBaseContext(base);
        MultiDex.install(base);
    }
	```
* 不同语言的助记词之间是否可以相互转换？
	
	理论上是可以支持的，不过SDK中并未提供相应的API。建议开发者不要混合使用多语言版本，目前的SDK中，不同语言的助记词所生产的钱包地址是不同的，无法相互推导。