# React Lifecycle 
https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/

# 生命周期函数
What：提供一些钩子函数来开发者在合适的时间可以介入并进行一些操作。

# Hooks
+ http://www.ruanyifeng.com/blog/2019/09/react-hooks.html

**组件最佳的写法是函数而不是类**。组件类由于使用render, props和高阶组件使得程序变得复杂。
```js
mport React from "react";
import ReactDOM from "react-dom";

import Button from './button.js';
import "./styles.css";

function App() {
  return (
    <div className="App">
      <Button/>
    </div>
  );
}

const rootElement = document.getElementById("root");
ReactDOM.render(<App />, rootElement);
```

使用函数编写组件，函数必须是纯函数，不能包含状态, 不支持生命周期，因此无法取代类。
```js
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

+ **React Hooks 的设计目的，就是加强版函数组件，完全不使用"类"，就能写出一个全功能的组件。**
+ **组件尽量写成纯函数，如果需要外部功能和副作用，就用钩子把外部代码"钩"进来。**