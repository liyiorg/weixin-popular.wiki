##功能概述
API 的作用是为了融合公众平台API 与 公众号第三方平台API的共存，切换调用参数access_token 或 authorizer_access_token，一套API使用于两个平台。

##官方说明
第三方平台方在获得公众号授权后，可以使用authorizer_access_token（即授权公众号的令牌）作为凭证，代替公众号调用API，调用方式和公众号使用自身API的方式一样（只是需将调用API时提供的公众号自身access_token参数，替换为authorizer_access_token）。


##默认API模式
默认API模式为公众平台。

##API调用
2.6.0 新增
```java
   //设置默认的API模式,1 公众号平台API,2 公众号第三方平台API
   API.defaultMode(API.MODE_POPULAR);
```
```java
   //设置线程环境API模式(仅作用于当前线程，基于ThreadLocal) ,1 公众号平台API,2 公众号第三方平台API
   API.mode(API.MODE_COMPONENT)
```
线程模式不会覆盖默认模式，线程模式优先级高于默认模式。

```java
   //获取当前API模式
   API.currentMode();
```