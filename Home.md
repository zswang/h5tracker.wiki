Welcome to the h5tracker wiki!

## 存储介质

当前会话数据存到：sessionStorage
持久数据存到：localStorage

## Session 数据项

```js
{
  "sessionId": ijtnmxonmr4, // session ID
  "createTime": 1453706972620 // 创建时间
  "clientVersion": "1.0", // 客户端版本
  "messages": [{
    "sessionSeq": 0, // 第几次会话
    "time": 1453706972620, // 事件发生的时间
    ""
  }]
}
```

## 前端 Session 生成方法

时间戳 + 随机数

```js
Number(new Date()).toString(36) + Math.random().toString(36).slice(2, 5)
```