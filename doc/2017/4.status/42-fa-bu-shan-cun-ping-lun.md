## 发布闪存评论

请求地址：
`POST https://api.cnblogs.com/api/statuses/{statusId}/comments`

请求参数头：


|参数名|参数值|
|:---:|:---:|
|Authorization|Bearer {token}|
|Content-Type|application/json|

所需令牌：**用户级令牌**（`authorization_code`）。写接口需用户登录上下文，应用级令牌下未验证（预计返回 403）。

请求参数示例：
```
{
  "ReplyTo": 1,
  "ParentCommentId": 2,
  "Content": "sample string 3"
}
```



请求参数说明：

|参数名|类型|必须|描述|示例 e.g.|
|:---:|:---:|:---:|:---:|:---:|
|statusId|string|是|闪存编号||
|ReplyTo|string|是|||
|ParentCommentId|string|是|||
|Content|string|是|内容||


返回参数说明：

> 写接口需用户级令牌，本轮未验证；返回结构以服务端实际响应为准。
