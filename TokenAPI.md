## access_token

access_token 是其它API调用的必要参数   
access_token 是全局唯一的，有效期为 2 小时。

## Example
```java
   TokenAPI tokenAPI = new TokenAPI();
   Token token = tokenAPI.token("appid","secret");
```
