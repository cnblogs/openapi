## 找找看接口

请求地址：
`GET https://api.cnblogs.com/api/ZzkDocuments/{category}?keyWords={keyWords}&pageIndex={pageIndex}&startDate={startDate}&endDate={endDate}&viewTimesAtLeast={viewTimesAtLeast}&includeAvatar={includeAvatar}`

请求参数头：

|参数名|参数值|
|:---:|:---:|
|Authorization|Bearer {token}|

请求参数说明:

|参数名|类型|说明|示例|
|:---:|:---:|:---:|:---:|
|category|string|搜索类别|可选参数(Blog,News,Question,Kb)|
|keyWords|string|搜索关键字|.net|
|pageIndex|number|要返回的页次,如果不提供页次,则为默认值1|1|
|startDate|date|开始时间,如果不提供日期,则显示所有搜索结果日期格式: 2015-09-09|2015-09-09|
|endDate|date|结束日期,如果不提供日期,则截止到当前日期日期格式: 2015-09-09|2015-09-09|
|viewTimesAtLeast|string|搜索浏览次数在此以上的内容|10|
|includeAvatar|boolean|是否返回作者头像，`true` 时返回头像地址，`false` 或不传时头像字段为 `null`|true|

> 说明：接口不支持/忽略 `pageSize`，响应无 `total`；各分类各页返回条数可能不稳定，翻页请以返回数组是否为空判断是否继续。实测无结果时返回空数组 `[]`，`Uri` 末尾可能带空格。以下基于 2026-12-28 实测，具体以服务端为准。

返回示例:

```
[
  {
    "Title": "sample string 1",
    "Content": "sample string 2",
    "UserName": "sample string 3",
    "UserAlias": "sample string 4",
    "PublishTime": "2017-06-25T10:03:46.4250727+08:00",
    "VoteTimes": 6,
    "ViewTimes": 7,
    "CommentTimes": 8,
    "Uri": "https://www.cnblogs.com/eagle927183/p/3842476.html",
    "Id": "3842476",
    "Avatar": "https://pic.cnblogs.com/face/u40749.jpg?id=03144458"
  },
  {
    "Title": "<strong>Swift</strong>培训 - Gof Lee",
    "Content": "sample string 2",
    "UserName": "gof lee",
    "UserAlias": null,
    "PublishTime": "2017-06-25T10:03:46.4250727+08:00",
    "VoteTimes": 6,
    "ViewTimes": 7,
    "CommentTimes": 8,
    "Uri": "https://www.cnblogs.com/eagle927183/p/3842476.html",
    "Id": "3842476",
    "Avatar": "https://pic.cnblogs.com/face/u40749.jpg?id=03144458"
  }
]
```

返回参数说明:

|参数名|描述|类型|
|:---:|:---:|:---:|
|Title|查询内容的标题|string|
|Content|查询内容摘要|string|
|UserName|作者|string|
|UserAlias|博客地址|string|
|PublishTime|发布时间|string|
|VoteTimes|被推荐次数|number|
|ViewTimes|浏览次数|number|
|CommentTimes|评论次数|number|
|Uri|页面链接|string|
|Id|内容id（字符串）|string|
|Avatar|作者头像地址（`includeAvatar=true` 时有值，否则为 `null`）|string|

> 注意：线上实测头像字段名为 `Avatar`（不是 `AvatarUrl`），`includeAvatar=true` 时返回头像地址，`includeAvatar=false` 或不传时为 `null`。如服务端后续调整字段名，以实际响应为准。

