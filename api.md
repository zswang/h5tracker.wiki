## 配置

### h5t 引入的写法

```html
<script src="../lib/inline.min.js?__inline"
  h5t-config='{"cdn":"h5tracker.js","sessionExpires":30}'></script>
```
### h5t 配置

```js
{
  sessionExpires: 30, // session 过期时间，单位：秒，默认：30秒
  storageExpires: 10 * 24 * 60 * 60, // 存储过期时间，单位：秒，默认：10天
  storageMaxSize: 1024 * 100, // 存储限制，单位：Byte，默认：100K
  cdn: 'h5tracker.js' // CDN 路径
}
```

## 创建追踪器

```js
h5t('tracker.create', {
  accept: '', // 日志接收地址

  data: { // 基准数据，即：每次上报都带上
    dm: document.location.domain,
    lo: document.location.pathname
  },

  event: { // 事件
    createSession: function () { // session 被创建

    },
    send: function (data) { // 发送日志

    },
    log: function (data) { // 记录日志

    },
  }
});
```

## 发送数据

```js
h5t('tracker.send', {
  hitType: 'pageview'
});
```

## 打印日志

```js
h5t('tracker.log', {
  level: 'error',
  message: 'error code 200'
});
```

## 监听事件

```js
h5t('tracker.on', 'send', function (data) {
  data.time = new Date.now(); // 加工数据
  delete data.dm;

  this.log('send');
});
```