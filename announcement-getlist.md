获取公告列表。

## 请求地址与要求
`GET api/announcement/getlist`

要求登录用户为人事部员工（限全公司可见的公告）或部门经理（限所在部门内可见公告）。

## 参数与请求体
不需要任何参数。

## 返回体
当请求成功时，会返回 `200 OK` 状态码，并附成功的提示。

```
{
  "状态": "成功",
  "数据": [
    {
      "id": 1,
      "标题": "关于公司内部开展 Vainglory 比赛的通知",
      "发布者": {
        "姓": "Astrian ",
        "名": "Zheng",
        "头像": "https://wx.qlogo.cn/mmopen/vi_32/DYAIOgq83eqJk7FDzP17ZckWI4MmiawpBh5stAwauUmicWlqnibePZLIaox0V8wjk2Le9VxoPRuD8ecaaL0ticozBw/0"
      },
      "发布时间": 1493798299283
    }
  ]
}
```

当请求失败时，可能的错误如下：

- `401` 错误：
  - `0`：用户未登录
- `500` 错误：
  - `0`，未知的服务器错误
  - `1`，数据库连接错误