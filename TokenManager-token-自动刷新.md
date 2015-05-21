#### token 自动刷新初始化 间隔118分钟
```java
//调用一次即可
TokenManager.init(appid,secret);


//在程序关闭时调用,取消刷新
TokenManager.destroyed();
```

#### 获取 token
```java
TokenManager.getToken(appid);
```

#### 获取 token 适用于单一微信号
```java
TokenManager.getDefaultToken();
```