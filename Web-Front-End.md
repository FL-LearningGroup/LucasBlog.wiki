# 技术栈
+ [ES5](https://wangdoc.com/javascript/)
+ [ES2015+(or ES6)](https://es6.ruanyifeng.com/)
+ [TypeScription](https://www.typescriptlang.org/)： JS的超集，扩展了JS,使JS语言具有面向对象语言的特性。
  - TS Handbook: https://www.typescriptlang.org/docs/handbook/2/everyday-types.html\
  - 在线教程: https://ts.xcatliu.com/introduction/index.html
+ [React](https://reactjs.org/)： 前端构建组件框架。
  - React TS Cheatsheet: https://react-typescript-cheatsheet.netlify.app/docs/basic/setup
+ [Antd](https://ant.design/docs/react/introduce-cn)： 利用React构建的组件库。
  - [Antd pro components](https://procomponents.ant.design/components/)
+ [Dva](https://dvajs.com/)： 数据流向框架，底层是redux, 进一步抽象，提供简单的API.
+ [G2](https://g2.antv.vision/zh): 可视化引擎，G2 一套面向常规统计图表，以数据驱动的高交互可视化图形语法，具有高度的易用性和扩展性。
+ [UmjJS](https://umijs.org/): 前端集成的脚手架。
  - [UmiJS3手册](https://www.bookstack.cn/read/umijs-3.x/docs-README.zh-CN.md)

# 跨越问题，CORS
跨域的问题仅仅在浏览器和服务器之间

当http协议，地址，端口号有一样不同，就会导致跨域问题

**如何解决：**
所以我们能做的就是不要使用浏览器发送请求。所以在前端开发中，一种常见的规避跨域的方法就是：把 ajax 请求发送到你的本地开发服务器，然后本地开发服务器再把 ajax 请求转发到远端去，从网络拓扑上看本地开发服务器起着「反向代理」的作用。本地服务器和远端服务器是「服务器和服务器间的通信」，就不存在跨域问题了

# Antd Design 实战教程
https://antd-course.ulivz.com/intro.html#%E5%BC%80%E5%A7%8B%E5%AD%A6%E4%B9%A0

# Antd Design Components
https://ant.design/components/card/

# 开发调试工具
Redux DevTools(Chrome Extension Tool): 展示了中 state 的内容

# Dva
提供了model和view的帮忙，使用了MVVM.
+ namespace: 标记全局ViewMode.
+ state: Mode.
+ reducer: Action处理器。
+ effect：异步处理器，最终流向reduce/action.

**connect(mapsToProps,mapsToDispatch)(View)**： 绑定View和ViewModel

## [Effects](https://juejin.cn/post/6844903958440329224)
+ call 阻塞 用于调用异步逻辑，支持 promise
+ Put 不阻塞 用于触发 action,一般来触发reducer改变state

## Bind Model and View Model
Umijs3内置了dva， 模型放在models中。

**models/puzzlecard.js**
```js
import { v4 as uuidv4 } from 'uuid';

export default {
  namespace: 'puzzlecards',
  state: [],
  effects: {
    *initCard(_, {call, put}) {
       yield call();
       yield put({type:'initDefaultCard'}); 
    }
  },
  reducers: {
    'initDefaultCard'(state) {
       ................
     }
    'addCard'(state) {
      const card = {
        id: uuidv4(),
        setup: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit,',
        punchline: 'sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.',
      };
      return state.concat(card)
    },
    'removeCard'(state, {payload: id}) {
      return state.filter(item => item.id != id);
    },
  }
};
```
**pages/PuzzleCard.js**
```js
import React, { Component } from 'react';
import { Card, Button } from 'antd';
import { connect } from 'dva';
import { EditOutlined, DeleteOutlined } from '@ant-design/icons';

const namespace = 'puzzlecards';

const mapStateToProps = (state) => ({
  cardList: state.puzzlecards
});

const mapDispatchToProps = {
  initCard:() => ({type: "puzzlecards/initCard"}),
  addCard:() => ({type: "puzzlecards/addCard"}),
  removeCard:(id) => ({type: "puzzlecards/removeCard", payload: id}),
  updateCard:(payload) => ({type: "puzzlecards/updateCard"})
}

class PuzzleCard extends Component {
  const { cardList,addCard,removeCard,updateCard, initCard } = this.props
  comonentDidMount(){
    initCard();
  }
  render () {
	 return (
		<div>
		  {
			  cardList.map(card => {
			  return (
				<Card key={card.id}     
				actions={[
				  <EditOutlined onClick={() => updateCard()} key="edit" />,
				  <DeleteOutlined onClick={() =>{removeCard(card.id)}} key="delete"/>,
				]}
				hoverable={true}
				style={{marginBottom: '10px'}}
				>
				  <div>Q: {card.setup}</div>
				  <div>
					<strong>A: {card.punchline}</strong>
				  </div>
				</Card>
			  );
			})
		  }
		  <Button onClick={() => addCard() } size='large'>Add Card</Button>
		</div>
	  )
 }
}
export default connect(mapStateToProps,mapDispatchToProps)(PuzzleCard);
```