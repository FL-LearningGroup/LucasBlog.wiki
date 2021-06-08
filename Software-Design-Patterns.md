# 什么是设计模式
特定情况下，特定问题的通用解决方案。

# 为什么需要设计模式
使设计具有弹性，降低扩展和修改对已有代码的影响。

# 在哪里使用设计模式
应用在设计和编码过程，考虑使用。

# 原则
1. 依赖倒置原则: 针对接口编程，而不是针对实现编程。
2. 单一原则: 类的责任应该单一。
3. 合成复用原则: 多使用组合，少使用继承。
4. 开闭原则: 类对扩展开发，对修改关闭。
5. 接口隔离原则: 使用接口封装功能
6. 里氏替换原则: 基类出现的地方，子类都能替换。

![SoftwareDesignPatterns](https://github.com/FL-LearningGroup/LucasBlog/blob/main/SoftwarePatterns.JPG)

## 其它设计模式
+ DDD(Domain driven design):领域驱动模式
  - wiki: https://en.wikipedia.org/wiki/Domain-driven_design
+ IOC
  - 知乎: https://www.jianshu.com/p/5aaaf24e6c09
  - wiki: https://en.wikipedia.org/wiki/Inversion_of_control
+ AOP(Aspect oriented programming): 切面编程，主要作用是把一些和跟核心业务逻辑无关的功能包括日志统计、打点上报、异常处理等。把这些功能抽离出来后，再通过==动态织入==的方式掺入业务逻辑模块中。aop在js中是个被严重忽略的技术点。
  - 知乎: https://zhuanlan.zhihu.com/p/108666685
  - wiki: https://en.wikipedia.org/wiki/Aspect-oriented_programming

## MVC MVVC MVP
https://www.ruanyifeng.com/blog/2015/02/mvcmvp_mvvm.html