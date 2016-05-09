## 配置

```js
h5t('config', {
  sessionExpires: 30, // session 过期时间，单位：秒，默认：30秒
  storageExpires: 10 * 24 * 60 * 60, // 存储过期时间，单位：秒，默认：10天
  storageMaxSize: 1024 * 100, // 存储限制，单位：Byte，默认：100K
  cdn: 'http://xx.js'
});
```

## 创建追踪器

```js
h5t('tracker.create', {
  accept: '',

  data: {
    dm: document.location.domain,
    lo: document.location.pathname
  },

  event: {
    createSession: function () {

    },
    send: function (data) {

    },
    log: function (data) {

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