## 获取最新一条闪存内容（应用级令牌不可用）

请求地址：
`GET https://api.cnblogs.com/api/statuses/recent`


请求参数头：

|参数名|参数值|
|:---:|:---:|
|Authorization|Bearer {token}|

所需令牌：**用户级令牌**（`authorization_code`）。实测 2026-12-28 使用应用级令牌（`client_credentials`）调用返回 HTTP 403 ProblemDetails `Forbidden`；需用户级令牌复测，具体返回字段以服务端为准。

返回参数说明：

> 应用级令牌下无法获取该接口响应，返回字段待使用用户级令牌复测确认。
