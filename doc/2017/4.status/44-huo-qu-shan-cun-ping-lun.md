## 获取闪存评论

请求地址：
`GET https://api.cnblogs.com/api/statuses/{statusId}/comments?pageIndex={pageIndex}&pageSize={pageSize}`

请求参数头：


|参数名|参数值|
|:---:|:---:|
|Authorization|Bearer {token}|

所需令牌：应用级令牌可用（实测 2026-12-28 返回 200）。


请求参数说明：

|参数名|类型|必须|描述|示例 e.g.|
|:---:|:---:|:---:|:---:|:---:|
|statusId|string|是|闪存编号||
|pageIndex|number|否|页码|1|
|pageSize|number|否|页容量|10|

返回示例（线上实测字段为 PascalCase）：

```
[
  {
    "Id": 3590794,
    "Content": "好的干植物",
    "DateAdded": "2026-12-28T15:51:28.03",
    "StatusId": 3633466,
    "UserAlias": "2358001",
    "UserDisplayName": "哈哈哈哈8",
    "UserIconUrl": "https://pic.cnblogs.com/face/2358001/20251111154552.png",
    "UserId": 2358001,
    "UserGuid": "54add2d2-…"
  }
]
```

返回参数说明：

|参数名|描述|类型|
|:---:|:---:|:---:|
|Id|评论编号|number|
|Content|评论内容|string|
|DateAdded|添加时间|string|
|StatusId|闪存编号|number|
|UserAlias|用户别名|string|
|UserDisplayName|用户显示名称|string|
|UserIconUrl|用户头像地址|string|
|UserId|用户编号|number|
|UserGuid|用户 Guid|string|

> 说明：无评论时返回 `[]`。实测响应中未包含 `Floor`、`ReplyTo`、`ParentCommentId` 字段（旧版占位说明中的 HttpResponseMessage 字段 `Version/Content/StatusCode/...` 与实际响应不符，已移除）。
