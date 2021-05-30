# Antd Design 实战教程
https://antd-course.ulivz.com/intro.html#%E5%BC%80%E5%A7%8B%E5%AD%A6%E4%B9%A0

# Antd Design Components
https://ant.design/components/card/

# 开发调试工具
Redux DevTools(Chrome Extension Tool): 展示了中 state 的内容

# Umijs3 use dva
Umijs3内置了dva， 模型放在models中。

**models/count.js**
```js
function asyncInit() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve(100);
        }, 1000);
    });
}
export default {
    namespace: "count", // 可省略
    state: JSON.parse(localStorage.getItem("count")) || 99, // 初始状态：缓存或空数组
 
    effects: {
        // generactor 这玩意还再用，我也是醉了
        //这个执行异步操作，这玩意是* 生成器函数？？
        * init(action, { call, put }) {
            let payload = yield call(asyncInit);
            yield put({ type: "setCount", payload });
        }
 
    },
    reducers: {
        add(state, action) {
            return state + action.payload;
        },
        minus(state, action) {
            return state - action.payload;
        },
        setCount(state, action) {
            state = action.payload;
            return state;
        }
 
    }
};
```
**pages/hello.js**
```js

import React from 'react';
import styles from './Hello.css';
import { connect } from 'dva'
import { Button } from 'antd'
 
 
const hello = (props) => {
  const { count, add, init } = props;
  return (
    <div>
      <h1 className={styles.title}>Page Hello</h1>
      <p>{count}</p>
      <Button onClick={() => { add(100) }}>+</Button> & nbsp;& nbsp;
      <Button onClick={() => { init(90) }}>-</Button>
    </div >
  )
}
 
const mapStatetoprops = state => ({
  count: state.count
});
 
const actionCreater = {
  add: (payload) => ({ type: "count/add", payload }),
  minus: (payload) => ({ type: "count/minus", payload }),
  init: (payload) => {
    return {
      type: "count/init", payload
    }
  }
}
 
export default connect(mapStatetoprops, actionCreater)(hello);
```