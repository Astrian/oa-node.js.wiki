获取公告详情。

## 请求地址与要求
`GET api/announcement/getdetail`

要求登录用户为人事部员工（限全公司可见的公告）或部门经理（限所在部门内可见公告）。

## 参数与请求体
- `ID`：公告 ID。

```
api/announcement/getdetail?id=1
```

## 返回体
当请求成功时，会返回 `200 OK` 状态码，并附成功的提示。

```
{
  "状态": "成功",
  "数据": {
    "id": 1,
    "可见范围": -1,
    "标题": "关于公司内部开展 Vainglory 比赛的通知",
    "正文": "各部门：\n\n为了促进公司不同部门的员工交流，增进同事间友谊，现决定在 **5 月 4 日** 在全公司范围内举办 Vainglory（虚荣）比赛。\n\n每个部门的同事可以选择 3 名同事代表部门参与比赛，最终胜出的一方可获得部门内团队建设资金。\n\n希望各位同事可以在海西安城有良好的成绩！\n\n人事部\n2017-04-25",
    "发布者": {
      "姓": "Astrian ",
      "名": "Zheng",
      "头像": "https://wx.qlogo.cn/mmopen/vi_32/DYAIOgq83eqJk7FDzP17ZckWI4MmiawpBh5stAwauUmicWlqnibePZLIaox0V8wjk2Le9VxoPRuD8ecaaL0ticozBw/0"
    },
    "发布时间": 1493798299283,
    "已读清单": [
      {
        "姓": "Astrian ",
        "名": "Zheng",
        "头像": "https://wx.qlogo.cn/mmopen/vi_32/DYAIOgq83eqJk7FDzP17ZckWI4MmiawpBh5stAwauUmicWlqnibePZLIaox0V8wjk2Le9VxoPRuD8ecaaL0ticozBw/0",
        "时间": 1493802359299
      }
    ]
  }
}
```

当请求失败时，可能的错误如下：

- `400` 错误：
  - `0`：有必填项未填写
- `401` 错误：
  - `0`：用户未登录
- `404` 错误：
	- `0`：无此专案，或相应用户无权查看相应专案
- `500` 错误：
  - `0`，未知的服务器错误
  - `1`，数据库连接错误