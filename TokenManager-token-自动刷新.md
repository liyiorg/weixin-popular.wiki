#### token 自动刷新初始化 间隔118分钟
```java
TokenManager.init(appid,secret);
```

#### 获取 token
```java
TokenManager.getToken(appid);
```

#### 获取 token 适用于单一微信号
```java
TokenManager.getDefaultToken();
```