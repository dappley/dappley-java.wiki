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