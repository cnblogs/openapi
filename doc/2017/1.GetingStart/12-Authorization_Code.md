## authorization\_code示例

---

`authorization_code`比起`client_credentials`要稍微复杂一些。`authorization_code`获取token主要分两步走：

1. [获取授权码](#11-获取授权码)
2. [获取token](#12-获取token)

> `authorization_code`授权主要针对调用需要用户登录的api时使用。如果你调用接口的时候返回`403`，很可能需要使用`authorization_code`获取的`token`。

完整的可运行示例见 [`samples/clients/csharp/SampleWebApp`](../../../samples/clients/csharp/SampleWebApp)（ASP.NET Core，演示授权跳转、`form_post` 回调、用 `code` 换取 token 以及刷新 token）。

### 1.0 前置条件

- 申请到的 OAuth 客户端需要启用 `authorization_code` 授权类型（grant type）。仅启用了 `client_credentials` 的客户端请求 `/connect/authorize` 时，实测会返回 `Invalid grant type for client`（具体错误信息以服务端返回为准）。
- `redirect_uri` 必须与客户端登记的回调地址一致（默认回调地址为 `https://oauth.cnblogs.com/auth/callback`，需要修改或新增时请联系管理员登记）。
- 上述配置不满足时，常见表现为 `unauthorized_client`、`Invalid grant type for client` 或换取 token 时返回 `invalid_grant` 等错误，请优先检查客户端授权类型和回调地址配置（以服务端返回为准）。

### 1.1 获取授权码

请求地址：  
`GET https://oauth.cnblogs.com/connect/authorize`

该请求需要在浏览器中由用户发起（GET 请求），会引导用户登录博客园并确认授权。请求参数:

| 参数名 | 类型 | 说明 | 示例 |
| :---: | :---: | :---: | :---: |
| client\_id | string | 授权Id | BDB525D7-13C9-440E-AF03-6ADF87ACC8D6 |
| scope | string | 申请的权限范围 | openid profile CnBlogsApi offline\_access |
| response\_type | string | 响应类型 | code id\_token |
| redirect\_uri | string | 回调地址，需与客户端登记的一致 | [https://oauth.cnblogs.com/auth/callback](https://oauth.cnblogs.com/auth/callback) |
| state | string | 随机字符串，用于防 CSRF 校验 | q12w2aj8627hd7 |
| nonce | string | 随机字符串，用于校验 id\_token | u17j3g73hh3hg3jh3 |
| response\_mode | string | 响应模式，建议使用 `form_post` | form\_post |

关于 `response_mode`：

- 推荐使用 `response_type=code id_token` 搭配 `response_mode=form_post`（与 `SampleWebApp` 示例一致）。授权成功后，服务端会向 `redirect_uri` 发起 POST 表单提交，表单中包含 `code`、`id_token`、`scope`、`state`、`session_state` 等字段。
- 不传 `response_mode` 时，默认以 URL fragment（`#code=...&id_token=...`）的形式重定向回 `redirect_uri`；fragment 不会发送到服务端，且默认回调页面如何解析需以服务端实际行为为准。

`response_mode=form_post` 回调示例（POST 到 `redirect_uri` 的表单字段）：

```
code=c38fee53637dea2967f123e1c92184d854b03db03dcd87323ea60675b8125b2e
id_token=eyJhbGciOiJSUzI1NiIs...
scope=openid profile CnBlogsApi
state=q12w2aj8627hd7
session_state=...
```

不传 `response_mode` 时返回示例（fragment）：

```
https://oauth.cnblogs.com/auth/callback#code=c38fee53637dea2967f123e1c92184d854b03db03dcd87323ea60675b8125b2e&id_token=eyJhbGciOiJSUzI1NiIs...&scope=openid%20profile%20CnBlogsApi&state=q12w2aj8627hd7
```

说明：

`获取授权码`需要在浏览器中测试，发送 GET 请求，需要用户登录。用户登录并授权成功后，从回调（`form_post` 表单或 fragment）中截取 `code` 参数，为下一步做准备。

> 注意：`code` 的有效时间是 10 分钟，并且一个 `code` 只能换取一次 `token`（以服务端实际行为为准）。

### 1.2 获取token

请求地址:

`POST https://oauth.cnblogs.com/connect/token`

请求头:

| 类型 | 参数 |
| :---: | :---: |
| Content-Type | application/x-www-form-urlencoded |

请求主体:

|参数名|类型|说明|示例|
|:---:|:---:|:---:|:---:|
| client\_id | string | 授权Id | BDB525D7-13C9-440E-AF03-6ADF87ACC8D6 |
| client\_secret | string | 授权秘钥 | your\_client\_secret |
| grant\_type | string | 授权方案 | authorization\_code |
|code|string|授权码|c38fee53637dea2967f123e1c92184d854b03db03dcd87323ea60675b8125b2e|
|redirect_uri|string|回调地址，需与获取授权码时一致|https://oauth.cnblogs.com/auth/callback|

返回示例:

```
{
    "id_token":"eyJhbGciOiJSUzI1NiIs...",
    "access_token": "eyJhbGciOiJSUzI1NiIs...",
    "expires_in": 86400,
    "token_type": "Bearer",
    "refresh_token": "eyJhbGciOiJSUzI1NiIs..."
}
```

参数说明:

| 参数 | 说明 |
| :---: | :---: |
| id_token | 用户信息令牌 |
| access_token | 访问令牌 |
| expires_in | 令牌有效时间 |
| token_type | 令牌类型 |
|refresh_token| 刷新令牌，用于在 access\_token 过期后换取新的令牌 |

### 1.3 refresh_token

在一些使用场景中，token 到期后如果让用户重新登录体验较差，`refresh_token` 可以解决这个问题。可以使用 `refresh_token` 换取新的 `token`。

请求地址:

`POST https://oauth.cnblogs.com/connect/token`

请求头:

| 类型 | 参数 |
| :---: | :---: |
| Content-Type | application/x-www-form-urlencoded |

请求主体:

|参数名|类型|说明|示例|
|:---:|:---:|:---:|:---:|
| client_id | string | 授权Id | BDB525D7-13C9-440E-AF03-6ADF87ACC8D6 |
| client_secret | string | 授权秘钥 | your\_client\_secret |
| grant_type | string | 授权方案 | refresh_token |
|refresh_token|string|刷新令牌|eyJhbGciOiJSUzI1NiIs...|
|redirect_uri|string|回调地址（默认）|https://oauth.cnblogs.com/auth/callback|

返回示例:

```
{
    "id_token":"eyJhbGciOiJSUzI1NiIs...",
    "access_token": "eyJhbGciOiJSUzI1NiIs...",
    "expires_in": 86400,
    "token_type": "Bearer",
    "refresh_token": "eyJhbGciOiJSUzI1NiIs..."
}
```

参数说明:

| 参数 | 说明 |
| :---: | :---: |
| id_token | 用户信息令牌 |
| access_token | 访问令牌 |
| expires_in | 令牌有效时间 |
| token_type | 令牌类型 |
|refresh_token| 刷新令牌 |
