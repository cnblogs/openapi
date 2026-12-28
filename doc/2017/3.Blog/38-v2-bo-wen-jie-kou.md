## v2 博文接口

> 以下字段与行为基于 2026-12-28 使用应用级令牌（`client_credentials`）的实测整理，服务端可能调整，具体以实际响应为准。

v2 博文接口位于 `/api/blog/v2/blogposts` 下，返回字段为 **camelCase**（旧版 v1 接口为 PascalCase）。

请求参数头：

|参数名|参数值|
|:---:|:---:|
|Authorization|Bearer {token}|

---

### 1. 分页获取首页/频道博文列表

请求地址：
`GET https://api.cnblogs.com/api/blog/v2/blogposts/aggsites/{aggSite}?pageIndex={pageIndex}&pageSize={pageSize}`

请求参数说明：

|参数名|类型|必须|描述|示例 e.g.|
|:---:|:---:|:---:|:---:|:---:|
|aggSite|string|是|频道名：`sitehome`（网站首页）、`headline`（编辑推荐）、`mostread`（阅读排行）、`mostliked`（推荐排行）|sitehome|
|pageIndex|number|是|页码|1|
|pageSize|number|是|页容量|10|

所需令牌：应用级令牌可用（`sitehome`、`headline` 实测 200）；`mostread`、`mostliked` 实测应用级令牌下返回 500 ProblemDetails，如需使用请以服务端实际状态为准。

说明与实测行为：

- 响应无 `total` 字段；`sitehome` 在 `pageIndex=9999` 等越界情况下返回空数组 `[]`。
- `sitehome` 返回字段较完整（camelCase）：`id`、`title`、`url`、`description`、`viewCount`、`diggCount`、`commentCount`、`author`、`blogId`、`blogUrl`、`blogApp`、`avatar`、`postType`、`postConfig`、`dateAdded`、`dateUpdated`、`entryName`、`tags`。
  - `blogApp` 可能为 `null`，此时可从 `blogUrl` 路径推导博客名。
  - `tags` 可能为 `null`；`dateAdded` 可能不带时区，`dateUpdated` 可能为 `0001-01-01T00:00:00`。
- `headline` 返回极简字段：仅 `title`、`url`、`blogId`、`postId`、`dateAdded`，没有 `id`/`description`/`author`/`avatar`/统计字段；如需完整字段可通过 `url` 接口查询详情。
- `mostread`、`mostliked` 应用级令牌下实测返回 HTTP 500，响应为 ProblemDetails（`{type,title,status,traceId}`）。

返回示例（`aggsites/sitehome`，节选）：

```json
[
  {
    "id": 24099812,
    "title": "从 0 到 1 部署 DeepSeek Harness",
    "url": "https://www.cnblogs.com/onlybwj/p/24099812",
    "description": "目录 一、先搞清楚：npx 缓存不是你的个人数据…",
    "viewCount": 67,
    "diggCount": 0,
    "commentCount": 0,
    "author": "only赟",
    "blogId": 866598,
    "blogUrl": "https://www.cnblogs.com/onlybwj/",
    "blogApp": null,
    "avatar": "https://pic.cnblogs.com/face/3019595/20260505223120.png",
    "postType": 1,
    "postConfig": 16477,
    "dateAdded": "2026-12-28T14:51:00",
    "dateUpdated": "0001-01-01T00:00:00",
    "entryName": null,
    "tags": null
  }
]
```

返回示例（`aggsites/headline`）：

```json
[
  {
    "title": "如何构建一个开放式的 Personal Agent",
    "url": "https://www.cnblogs.com/zhayujie/p/24033501/open-personal-agent",
    "blogId": 382529,
    "postId": 24033501,
    "dateAdded": "2026-12-27T22:32:18.15"
  }
]
```

---

### 2. 根据博文 URL 获取博文详情

请求地址：
`GET https://api.cnblogs.com/api/blog/v2/blogposts/url/{urlencoded}?includeTags=true&includeCategories=true`

请求参数说明：

|参数名|类型|必须|描述|示例 e.g.|
|:---:|:---:|:---:|:---:|:---:|
|urlencoded|string|是|博文完整 URL，需进行 URL 编码（放在路径中）|https%3A%2F%2Fwww.cnblogs.com%2Fyinjia%2Fp%2F24046717|
|includeTags|boolean|否|是否包含标签|true|
|includeCategories|boolean|否|是否包含分类|true|

所需令牌：应用级令牌可用（实测 200）。

返回字段（camelCase）：`id`、`title`、`url`、`description`、`viewCount`、`diggCount`、`commentCount`、`author`、`avatar`、`blogId`、`blogApp`、`dateAdded`、`dateUpdated`、`body`、`tags`、`categories`。

说明与实测行为：

- `body` 为 HTML 格式的博文正文。
- `tags`、`categories` 为字符串数组，常见为空数组 `[]`。
- `dateAdded` 实测常为 .NET 默认值 `0001-01-01T00:00:00`（可视为缺失），真实时间在 `dateUpdated` 中。
- 实测 `includeTags=false` 时 `tags` 字段仍会返回；参数行为以服务端为准。
- 该接口返回博文标题、作者、浏览量、评论数、正文、标签与分类，可用于已知博文 URL 时获取详情；目前没有按 `postId` 查询详情的专用 v2 接口。

返回示例（节选）：

```json
{
  "id": 24046717,
  "title": "【高阶语法篇16-并发与异步编程】线程池与进程池…",
  "url": "https://www.cnblogs.com/yinjia/p/24046717",
  "description": "上一篇把 GIL 和选型讲清了…",
  "viewCount": 68,
  "diggCount": 1,
  "commentCount": 0,
  "author": "JasonCode编程",
  "avatar": "https://pic.cnblogs.com/face/948571/20160502202209.png",
  "blogId": 283085,
  "blogApp": "yinjia",
  "dateAdded": "0001-01-01T00:00:00",
  "dateUpdated": "2026-12-28T13:15:00",
  "body": "<p>上一篇把 GIL 和选型讲清了…</p>",
  "tags": [],
  "categories": ["AI测试与测开进阶"]
}
```

---

### 3. 分页获取我的博文列表

请求地址：
`GET https://api.cnblogs.com/api/blog/v2/blogposts?pageIndex={pageIndex}&pageSize={pageSize}`

请求参数说明：

|参数名|类型|必须|描述|示例 e.g.|
|:---:|:---:|:---:|:---:|:---:|
|pageIndex|number|否|页码|1|
|pageSize|number|否|页容量|10|

所需令牌：**用户级令牌**（`authorization_code`）。实测应用级令牌返回 HTTP 403 ProblemDetails `Forbidden`，需登录用户授权后调用。返回字段以服务端实际响应为准，可参考示例工程 `samples/clients/csharp/SampleWebApp` 中的 `BlogPost` 模型。

---

### 4. 旧版精华接口说明

旧版精华接口 `GET https://api.cnblogs.com/api/blogposts/@picked?pageIndex={pageIndex}&pageSize={pageSize}` 实测应用级令牌下返回 HTTP 200，但响应体为空（`Content-Length: 0`，多页均为空）。如需获取首页/推荐博文，建议使用上面的 v2 `aggsites/sitehome` 或 `aggsites/headline` 接口；旧接口后续行为以服务端为准。
