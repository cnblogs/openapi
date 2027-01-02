## 根据类型获取闪存列表

请求地址：
`GET https://api.cnblogs.com/api/statuses/@{type}?pageIndex={pageIndex}&pageSize={pageSize}&tag={tag}`

请求参数头：


|参数名|参数值|
|:---:|:---:|
|Authorization|Bearer {token}|

所需令牌：应用级令牌可访问 `@all`；`@my`、`@following` 实测应用级令牌下返回 HTTP 500 ProblemDetails，需用户级令牌后复测。


请求参数说明：

|参数名|类型|必须|描述|示例 e.g.|
|:---:|:---:|:---:|:---:|:---:|
|type|string|是|列表类型：`all`（全部）、`my`（我的）、`following`（关注）|all|
|pageIndex|number|是|页码|1|
|pageSize|number|是|页容量|10|
|tag|string|否|标签，不传则不过滤|Swift|

返回示例（线上实测字段为 PascalCase）：

```
[
  {
    "Id": 3633466,
    "Content": "告诉你了，工作的时候称职务",
    "IsPrivate": false,
    "IsLucky": false,
    "CommentCount": 0,
    "DateAdded": "2026-12-28T15:50:35.663",
    "UserAlias": "CSE-kun",
    "UserDisplayName": "干饭啦",
    "UserIconUrl": "https://pic.cnblogs.com/face/2199737/20201220131903.png",
    "UserId": 2199737,
    "UserGuid": "c7c3d5d2-…",
    "SendFrom": 6,
    "Icons": ""
  }
]
```

返回参数说明：

|参数名|描述|类型|
|:---:|:---:|:---:|
|Id|闪存编号|number|
|Content|内容（纯文本，可能包含 HTML 链接）|string|
|IsPrivate|是否私有|boolean|
|IsLucky|是否幸运闪存|boolean|
|CommentCount|评论数|number|
|DateAdded|发布时间|string|
|UserAlias|用户别名|string|
|UserDisplayName|用户显示名称|string|
|UserIconUrl|用户头像地址|string|
|UserId|用户编号|number|
|UserGuid|用户 Guid|string|
|SendFrom|发布来源|number|
|Icons|图标|string|

> 说明：响应无 `total` 字段；`tag` 过滤生效，不存在的标签返回 `[]`；实测 `pageIndex` 越界时会返回最后一页内容（重复），翻页时需注意去重。以上基于 2026-12-28 实测，具体以服务端为准。
