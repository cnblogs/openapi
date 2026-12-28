## 根据Id获取闪存

请求地址：
`GET https://api.cnblogs.com/api/statuses/{id}`

请求参数头：


|参数名|参数值|
|:---:|:---:|
|Authorization|Bearer {token}|

所需令牌：**用户级令牌**（`authorization_code`）。实测 2026-12-28 使用应用级令牌调用返回 HTTP 403 ProblemDetails `Forbidden`；需用户级令牌复测，具体返回字段以服务端为准。


请求参数说明：

|参数名|类型|必须|描述|示例 e.g.|
|:---:|:---:|:---:|:---:|:---:|
|id|string|是|闪存编号||


返回参数说明：

> 应用级令牌下无法获取该接口响应，返回字段待使用用户级令牌复测确认。
