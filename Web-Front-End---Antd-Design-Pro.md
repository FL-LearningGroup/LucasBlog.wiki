# Config


# 内置dva model
+ Loading
```js
/*
执行了dispatch({ type: 'query',  payload })后，这个叫做query的effects，以及包含这个effects的model，会被分别添加到loading的effects和models中，并受到监控

model: 关联dva model, 当model的所有effects获取结果后，该model的布尔值为false
effects: 监控model的effects,当model的effect执行完成后布尔值为false
global: 所有models的effects执行完后，布尔值位false

（true：loading，false：loaded）
*/ 
Loading = {
  global: boolean,
  effects: {},
  models:{},
}
/***example***
  loading: {
    global: false,
    models: {
      login: false
    },
    effects: {
      'login/login': false
    }
  }
*/
```

+ router

自动捕获路由变化。

```js
  router: {
    location: {
      pathname: '/user/login',
      search: '?redirect=http%3A%2F%2Flocalhost%3A8000%2F',
      hash: '',
      query: {
        redirect: 'http://localhost:8000/'
      },
      key: 'kkc9cy'
    },
    action: 'POP'
  },
```

# @connect()

```js
export default connect(({ login, loading }: ConnectState) => ({
  userLogin: login,
  submitting: loading.effects["login/login"],
}))(Login);
```
其中login, loading对应model的namespace.