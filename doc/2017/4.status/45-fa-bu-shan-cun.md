## 发布闪存

请求地址：
`POST https://api.cnblogs.com/api/statuses`

请求参数头：


|参数名|参数值|
|:---:|:---:|
|Authorization|Bearer {token}|
|Content-Type|application/json|

所需令牌：**用户级令牌**（`authorization_code`）。写接口需用户登录上下文，应用级令牌下未验证（预计返回 403）。

请求参数示例：
```
{
  "Content": "sample string 1",
  "IsPrivate": true
}
```

请求参数说明：

|参数名|类型|必须|描述|示例 e.g.|
|:---:|:---:|:---:|:---:|:---:|
|Content|string|是|内容||
|IsPrivate|boolean|是|是否私有||

返回示例（待确认）：

```
{
  "Content": "sample string 1",
  "IsPrivate": true
}
```


返回参数说明：

> 写接口需用户级令牌，本轮未验证；以上返回示例仅为请求体示例，实际返回结构以服务端为准。
