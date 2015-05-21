#### ticket 自动刷新初始化 间隔119分钟
```java
//TicketManager 依赖 TokenManager，确保TokenManager.init 先被调用
TokenManager.init(appid,secret);
TicketManager.init(appid);


//在程序关闭时调用,取消刷新
TicketManager.destroyed();
```

#### 获取 ticket 
```java
TicketManager.getTicket (appid);
```

#### 获取 ticket 适用于单一微信号
```java
TicketManager.getDefaultTicket();
```