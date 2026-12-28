## 根据新闻Id分页获取新闻评论

请求地址：
`GET https://api.cnblogs.com/api/news/{newsId}/comments?pageIndex={pageIndex}&pageSize={pageSize}`



请求参数头：


|参数名|参数值|
|:---:|:---:|
|Authorization|Bearer {token}|


请求参数说明：

|参数名|类型|必须|描述|示例 e.g.|
|:---:|:---:|:---:|:---:|:---:|
|newsId|string|是|新闻id||
|pageIndex|number|是|页码||
|pageSize|number|是|页容量||


返回示例（线上实测字段为 PascalCase）：
```
[
    {
        "CommentID": 600439,
        "ContentID": 848575,
        "CommentContent": "东子 vs 库克小跟班：我两都是兄的",
        "UserGuid": "5a780d17-…",
        "UserId": 548191,
        "UserName": "南風未起",
        "FaceUrl": "https://pic.cnblogs.com/face/548191/20260225113143.png",
        "Floor": 1,
        "DateAdded": "2026-12-28T14:19:49.967",
        "AgreeCount": 0,
        "AntiCount": 0,
        "ParentCommentID": 0,
        "ParentComment": null
    }
]

```
返回参数说明：

> 线上实测返回字段为 PascalCase（`CommentID`、`CommentContent` 等）；旧文档中的 camelCase 字段名（`commentID`、`commentContent` 等）为历史写法，服务端同时兼容旧字段命名，客户端解析时建议两者兼容。无评论或不存在的新闻返回 `[]`。

|参数名|描述|类型|
|:---:|:---:|:---:|
|CommentID|评论编号|number|
|ContentID|内容编号|number|
|CommentContent|评论内容|string|
|UserGuid|用户编号|string|
|UserId|用户编号|number|
|UserName|用户名|string|
|FaceUrl|头像地址|string|
|Floor|楼层|number|
|DateAdded|添加时间|string|
|AgreeCount|赞同人数|number|
|AntiCount|反对人数|number|
|ParentCommentID|父评论编号|number|
|ParentComment|父评论|string|
