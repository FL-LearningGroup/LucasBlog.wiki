# Tutorial

# [依赖、关联、聚合、组合](https://blog.csdn.net/lwwl12/article/details/82463441)
1. 依赖关系: 假设A类的变化引起了B类的变化，则说名B类依赖于A类
```csharp
public class Driver  
{  
    public void drive(Car car)  
    {  
        car.move();  
    }  
    ……  
}  
public class Car  
{  
    public void move()  
    {  
        ……  
    }  
    ……  
}  
```
2. 泛化关系（Generalization）：A是B和C的父类，B,C具有公共类（父类）A，说明A是B,C的一般化（概括，也称泛化）
```csharp
public class Person   
{  
    protected String name;  
    protected int age;  
    public void move()   
    {  
        ……  
    }  
    public void say()   
   {  
        ……  
    }  
}  
public class Student extends Person   
{  
    private String studentNo;  
    public void study()   
    {  
        ……  
    }  
}  
```
3. 关联关系（Association）:类之间的联系，如客户和订单，每个订单对应特定的客户，每个客户对应一些特定的订单，再如篮球队员与球队之间的关联。
   + 双向关联
   + 单向关联
   + 自关联
```csharp
public class Customer  
{  
    private Product[] products;  
    ……  
}  
public class Product  
{  
    private Customer customer;  
    ……  
}  
```

4. 聚合关系： 表示的是整体和部分的关系，整体与部分 可以分开.
```csharp
public class Car  
{  
    private Engine engine;  
    public Car(Engine engine)  
   {  
        this.engine = engine;  
    }  
      
    public void setEngine(Engine engine)  
    {  
        this.engine = engine;  
    }  
    ……  
}  
public class Engine  
{  
    ……  
} 
```

5. 组合关系:也是整体与部分的关系，但是整体与部分不可以分开.
```csharp
public class Head  
{  
    private Mouth mouth;  
    public Head()  
    {  
    mouth = new Mouth();  
    }  
    ……  
}  
  
public class Mouth  
{  
    ……  
}  
```

# 图形
+ 继承: ————————|>
+ 接口实现: ------|>
+ 依赖: -------->
+ 关联: ---------
+ 聚合: ------<>
+ 组合： -------<*>