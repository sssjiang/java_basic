# java中的多态是什么意思？

Java中的多态是指同一个行为（方法调用）在不同对象中表现出不同的形态或行为的能力。具体来说，多态允许父类的引用指向子类对象，并通过这个引用调用子类重写的方法，从而在运行时动态决定执行哪个方法。多态实现的三个关键条件是继承、方法重写和向上转型（父类引用指向子类对象）。多态增强了代码的灵活性、可扩展性和可维护性，使得相同的接口可以对应不同的实现，从而简化和统一代码设计。

多态分为编译时多态（方法重载）和运行时多态（方法重写），Java中的多态主要强调运行时多态，即动态绑定调用子类的实现方法。通过多态性，程序调用同一个方法时，会根据对象的实际类型产生不同的行为体现。

简单例子：父类Animal有一个叫叫的方法，子类Dog和Cat重写了该方法，父类引用指向不同子类对象时，调用那个方法执行的版本是在运行时根据实际对象类型决定的。

### 多态的优点

- 降低代码耦合度
- 增强代码的可扩展性和灵活性
- 实现接口的统一调用，适配多种实现
- 提高代码的复用性和维护性


### 多态的实现条件

- 继承：存在父类和子类关系
- 方法重写：子类重写父类的方法
- 向上转型：父类引用指向子类对象

总结来说，多态是面向对象编程里非常关键的特性，体现了“同一接口，不同实现”的设计思想.[^1_1][^1_2][^1_3][^1_5][^1_6][^1_7]
<span style="display:none">[^1_10][^1_4][^1_8][^1_9]</span>

<div style="text-align: center">⁂</div>

[^1_1]: http://www.runoob.com/java/java-polymorphism.html

[^1_2]: https://liaoxuefeng.com/books/java/oop/basic/polymorphic/index.html

[^1_3]: https://blog.csdn.net/kuangay/article/details/81669266

[^1_4]: https://www.cnblogs.com/chenssy/p/3372798.html

[^1_5]: https://blog.csdn.net/weixin_44234912/article/details/108777673

[^1_6]: https://juejin.cn/post/7203287590254936125

[^1_7]: http://www.itheima.com/news/20210518/170634.html

[^1_8]: https://javabetter.cn/oo/encapsulation-inheritance-polymorphism.html

[^1_9]: https://www.freecodecamp.org/chinese/news/polymorphism-in-java-tutorial-with-object-oriented-programming-example-code/

[^1_10]: https://zh.wikibooks.org/wiki/Java/多态


---

# 举实际例子

以下是一个Java多态的实际例子，演示了父类引用指向不同子类对象，同时调用子类重写的方法：

```java
class Animal {
    void sound() {
        System.out.println("动物发出声音");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("狗叫：汪汪汪");
    }
}

class Cat extends Animal {
    @Override
    void sound() {
        System.out.println("猫叫：喵喵喵");
    }
}

public class TestPolymorphism {
    public static void main(String[] args) {
        Animal a;  // 父类引用

        a = new Dog();  // 父类引用指向Dog对象
        a.sound();      // 调用的是Dog类的sound方法，输出：狗叫：汪汪汪

        a = new Cat();  // 父类引用指向Cat对象
        a.sound();      // 调用的是Cat类的sound方法，输出：猫叫：喵喵喵
    }
}
```

解释：

- 父类Animal有一个方法sound()。
- Dog和Cat类分别继承Animal并重写了sound()方法。
- 在main方法中，Animal类型的引用a依次指向Dog和Cat对象，调用sound()时，执行对应子类的方法。
- 这就是多态的体现：同一个方法调用，根据引用指向的对象类型，表现出不同的行为。

通过这种方式，多态允许程序灵活地处理不同类型的对象，而不需要修改调用代码.[^2_1][^2_3][^2_10]
<span style="display:none">[^2_2][^2_4][^2_5][^2_6][^2_7][^2_8][^2_9]</span>

<div style="text-align: center">⁂</div>

[^2_1]: https://liaoxuefeng.com/books/java/oop/basic/polymorphic/index.html

[^2_2]: http://www.runoob.com/java/java-polymorphism.html

[^2_3]: https://blog.csdn.net/csdn972356101/article/details/118339967

[^2_4]: https://blog.csdn.net/zhongyili_sohu/article/details/107953665

[^2_5]: https://www.cnblogs.com/java-chen-hao/p/10344547.html

[^2_6]: https://codegym.cc/zh/groups/posts/java-polymorphism-zh

[^2_7]: https://www.freecodecamp.org/chinese/news/polymorphism-in-java-tutorial-with-object-oriented-programming-example-code/

[^2_8]: https://www.jinxuliang.com/course/java/003/Polymorphism/PPT.pdf

[^2_9]: https://www.wdbyte.com/java/polymorphism/

[^2_10]: https://www.w3cschool.cn/java/java-polymorphism.html


---

# 多太和继承什么区别？

继承和多态是Java中两个密切相关但不同的面向对象特性：

### 继承

- 继承是子类从父类获得属性和方法的机制，是类与类之间的“is-a”关系。
- 通过继承，子类可以重用父类已有的代码，减少重复，也可以扩展和修改父类行为。
- 继承主要目的是实现代码复用和建立类的层次结构。
- 例如，子类Dog继承父类Animal，Dog拥有Animal的属性和方法。


### 多态

- 多态是指相同的父类引用在运行时表现为不同子类对象的行为，即同一方法调用根据实际对象类型执行不同的实现。
- 多态依赖继承，但重点是“同一接口，不同实现”，增强了代码的灵活性和扩展性。
- 多态的实现需要继承、方法重写和向上转型（父类引用指向子类对象）。
- 多态允许使用父类类型的变量引用不同子类的对象，通过调用父类定义的方法，执行子类具体重写的版本。


### 它们的主要区别

| 方面     | 继承                     | 多态                               |
| :------- | :----------------------- | :--------------------------------- |
| 定义     | 子类继承父类属性和方法   | 父类引用指向子类对象并调用重写方法 |
| 目的     | 代码复用，建立类层次结构 | 不同子类表现不同行为，提高灵活性   |
| 关键点   | 继承关系，代码共享       | 方法重写和运行时动态绑定           |
| 依赖关系 | 无需多态即可使用继承     | 必须有继承才能实现多态             |

### 总结

继承是实现代码复用的机制，是多态的基础；多态是继承的扩展，强调运行时的动态行为表现。继承关注的是“是什么”（类的关系），多态关注的是“能做什么”（方法的多样实现和调用）.[^3_1][^3_2][^3_4][^3_5]
<span style="display:none">[^3_3][^3_6][^3_7][^3_8][^3_9]</span>

<div style="text-align: center">⁂</div>

[^3_1]: https://javabetter.cn/oo/encapsulation-inheritance-polymorphism.html

[^3_2]: https://blog.csdn.net/jianyuerensheng/article/details/51602015

[^3_3]: https://itimetraveler.github.io/2016/01/15/Java中的封装、继承与多态/

[^3_4]: https://blog.csdn.net/m0_58956056/article/details/138345594

[^3_5]: https://cloud.tencent.com/developer/article/2298274

[^3_6]: https://www.cnblogs.com/java-chen-hao/p/10344547.html

[^3_7]: https://www.cnblogs.com/xuwujing/p/8681123.html

[^3_8]: https://open.alipay.com/portal/forum/post/157801049

[^3_9]: https://developer.aliyun.com/article/1025861


---

# 用一个简短代码对比说明两者区别

下面用简短的代码对比说明继承和多态的区别：

```java
// 继承示例
class Animal {
    void eat() {
        System.out.println("动物吃东西");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("狗叫");
    }
}

public class InheritanceDemo {
    public static void main(String[] args) {
        Dog dog = new Dog();
        dog.eat();  // 继承了Animal的方法
        dog.bark(); // 自己的方法
    }
}
```

```java
// 多态示例
class Animal {
    void sound() {
        System.out.println("动物叫");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("狗叫：汪汪汪");
    }
}

class Cat extends Animal {
    @Override
    void sound() {
        System.out.println("猫叫：喵喵喵");
    }
}

public class PolymorphismDemo {
    public static void main(String[] args) {
        Animal a;

        a = new Dog();
        a.sound();  // 调用的是Dog的实现

        a = new Cat();
        a.sound();  // 调用的是Cat的实现
    }
}
```


### 说明：

- 继承示例中，Dog类继承了Animal类的方法eat()，并新增了自己的方法bark()，体现代码复用。
- 多态示例中，Animal类引用a先后指向Dog和Cat对象，调用sound()方法时表现出不同的行为，体现运行时动态绑定和多态性。

继承是“是什么”的关系，多态是“能做什么”的表现，再利用继承实现运行时的动态方法调用.[^4_1][^4_2][^4_3]

<div style="text-align: center">⁂</div>

[^4_1]: https://javabetter.cn/oo/encapsulation-inheritance-polymorphism.html

[^4_2]: https://blog.csdn.net/m0_58956056/article/details/138345594

[^4_3]: https://cloud.tencent.com/developer/article/2298274


---

# Animal a;可以不进行赋值吗？和python语言有区别

在Java中，声明一个变量如 `Animal a;` 是合法的，但此时变量a只是声明了一个引用，并没有指向任何对象（没有赋值），具体区别如下：

### Java中 `Animal a;`

- 只是声明了一个引用变量a，类型是Animal。
- 变量a尚未指向任何对象，不能直接使用a调用方法（会报空指针异常）。
- 必须给a赋值（指向一个对象实例）后，才可以调用其方法。
- 这种声明常用于多态场景中，先声明父类引用，后指向不同子类对象。


### Python中变量声明与赋值

- Python是动态类型语言，声明变量时不需要指定类型。
- 变量本质上是对象的引用，声明时必须直接赋值一个对象，否则变量名不存在。
- 如果未赋值就使用变量，会报“变量未定义”错误。
- Python没有变量类型约束，赋值后变量的类型可以随时改变。


### 对比总结

| 方面         | Java                         | Python                       |
| :----------- | :--------------------------- | :--------------------------- |
| 变量声明     | 需要声明类型，声明后可不赋值 | 不区分声明和赋值，必须先赋值 |
| 未赋值状态   | 引用存在但指向null，使用报错 | 变量不存在，使用报错         |
| 类型静态检查 | 编译时检查类型               | 运行时确定类型               |
| 动态绑定     | 通过继承和多态实现           | 通过动态类型和鸭子类型实现   |

因此，`Animal a;`在Java中可以先声明但未赋值，而Python中变量必须先赋一个值才能使用.[^5_1][^5_2][^5_8]
<span style="display:none">[^5_3][^5_4][^5_5][^5_6][^5_7][^5_9]</span>

<div style="text-align: center">⁂</div>

[^5_1]: https://blog.csdn.net/baidu_34884208/article/details/113874505

[^5_2]: https://www.cnblogs.com/zebt/articles/17157108.html

[^5_3]: https://zh.wikipedia.org/wiki/协变与逆变

[^5_4]: https://open.alipay.com/portal/forum/post/172601027

[^5_5]: https://juejin.cn/post/6905175023880044552

[^5_6]: https://doc.cherrychat.org/ts/ts文档/类型兼容性.html

[^5_7]: https://blog.csdn.net/weixin_45364220/article/details/120408332

[^5_8]: https://www.reddit.com/r/learnprogramming/comments/17ug404/god_polymorphism_in_java/

[^5_9]: https://blog.huangyuanlove.com/2024/04/30/kotlin泛型-逆变与协变/


---

# 声明一个引用变量a会占内存吗？

声明一个Java引用变量（如Animal a;）是会占用内存的，但占用的是栈上的内存空间，用于存储引用本身（即指向对象的地址），而不是对象本身。对象实例本身存在堆内存中。

具体内存占用大小：

- 引用变量在32位JVM上通常占4字节（32位指针大小）。
- 在64位JVM上，如果开启指针压缩（Compressed OOPs），一般也是4字节；不开启时则为8字节（64位指针大小）。

所以声明一个引用变量时，系统会为这个引用在栈中分配固定大小的空间，用来存储对象地址，但不涉及对象的数据内容，后者存储在堆内存中.[^6_1][^6_2][^6_5][^6_7]
<span style="display:none">[^6_3][^6_4][^6_6][^6_8][^6_9]</span>

<div style="text-align: center">⁂</div>

[^6_1]: https://blog.csdn.net/sllin/article/details/104817216

[^6_2]: https://blog.csdn.net/qq_36688143/article/details/84984699

[^6_3]: https://www.cnblogs.com/binlovetech/p/16449538.html

[^6_4]: https://www.cnblogs.com/east7/p/16905767.html

[^6_5]: https://blog.51cto.com/u_16175455/7775140

[^6_6]: https://houbb.github.io/2019/02/26/java-object-size-03

[^6_7]: https://cloud.tencent.com/developer/article/1756430

[^6_8]: https://docs.pingcode.com/baike/352538

[^6_9]: https://www.zhihu.com/question/21868528


---

# 声明的变量都叫引用变量吗？

不是所有声明的变量都叫引用变量。

在Java中，变量按照类型分为两种：

1. **基本类型变量**：存储具体的数值，如int、char、boolean等基础数据类型变量存储的是实际的数据值。
   例如：`int a;`，变量a存的是一个整数值，不是引用。
2. **引用类型变量（引用变量）**：声明时存储的是对象的地址（引用），指向堆内存中的实际对象实例。
   例如：`Animal a;`，这里的a是引用变量，它保存的是某个Animal对象在内存中的引用（地址），而不是具体对象数据。

总结：

- 声明的是基本数据类型变量，不叫引用变量，存储的是具体值。
- 声明的是类、接口、数组等引用类型变量，才叫引用变量，存储的是对象的引用（指针）。

引用变量是指向对象的“句柄”，通过它可以访问实际对象数据.[^7_1][^7_2][^7_3][^7_6][^7_8]
<span style="display:none">[^7_4][^7_5][^7_7][^7_9]</span>

<div style="text-align: center">⁂</div>

[^7_1]: https://blog.csdn.net/liliang_11676/article/details/78678009

[^7_2]: https://www.cnblogs.com/ChrisMurphy/p/4825906.html

[^7_3]: https://blog.csdn.net/weixin_35813749/article/details/52374749

[^7_4]: https://liaoxuefeng.com/books/java/quick-start/basic/var-type/index.html

[^7_5]: https://cloud.tencent.com/developer/article/1756430

[^7_6]: https://cloud.tencent.com/developer/article/2146954

[^7_7]: https://blog.51cto.com/u_16099181/6853981

[^7_8]: https://www.cnblogs.com/yichunguo/p/11831521.html

[^7_9]: https://m.aliyun.com/yunqi/zt/1273728


---

# `int a会占内存吗？即使没赋值？

Java中，声明一个基本类型变量如`int a;`是会占用内存的，即使没有赋值。

- 基本类型变量在栈中分配固定大小的内存空间，Java中`int`类型占用**4字节（32位）**内存。
- 变量声明时，JVM会为它分配这块空间，虽然变量还未初始化赋值，但内存空间已存在。
- 如果变量是成员变量（类的属性），未显式赋值时会被默认初始化（int默认值是0）。
- 如果变量是局部变量，使用前必须显式赋值，否则编译报错。

总结：`int a;`声明时会占用4字节内存空间，变量使用规范要求局部变量使用前必须赋值，否则不能读取.[^8_1][^8_4][^8_5][^8_9]
<span style="display:none">[^8_10][^8_2][^8_3][^8_6][^8_7][^8_8]</span>

<div style="text-align: center">⁂</div>

[^8_1]: https://blog.csdn.net/shijinghan1126/article/details/87950953

[^8_2]: http://www.itcast.cn/news/20230727/09414442449.shtml

[^8_3]: https://blog.csdn.net/m0_64576550/article/details/128038658

[^8_4]: https://developer.aliyun.com/article/1592781

[^8_5]: http://www.runoob.com/java/java-basic-datatypes.html

[^8_6]: https://www.cnblogs.com/rickiyang/p/14206724.html

[^8_7]: https://www.w3cschool.cn/article/76258635.html

[^8_8]: https://www.cnblogs.com/binghe001/p/13860617.html

[^8_9]: https://blog.51cto.com/u_75269/6814470

[^8_10]: https://icefrozen.github.io/article/java-mem-objecat/


---

# 引用类型变量没赋值占内存吗？赋值之后会占多少？

Java中，引用类型变量在声明时就会占用内存，但这时只分配了存储引用（地址）的空间，并未分配对象本身的数据空间。

- **未赋值的引用变量**：只分配引用变量本身的内存（一般是4字节或8字节，视JVM架构而定），但不分配对象数据空间。变量此时引用为null，不能访问对象成员。
- **赋值后（实例化）**：通过`new`关键字创建对象时，JVM会在堆上分配对象数据的内存空间，同时引用变量存储该对象的地址。对象大小取决于类的属性和JVM实现，通常包含对象头和成员变量占用的内存。

举例：

```java
Animal a;        // 只分配引用变量的内存，a为null
a = new Dog();   // 在堆中为Dog对象分配内存，a指向这个对象的地址
```

总结：引用变量声明时内存占用小（存储地址），赋值实例化后，对象本身可能占用较大堆内存，引用变量指向该内存地址.[^9_1][^9_2][^9_5][^9_6]
<span style="display:none">[^9_3][^9_4][^9_7][^9_8]</span>

<div style="text-align: center">⁂</div>

[^9_1]: https://blog.csdn.net/likunyv/article/details/75314981

[^9_2]: https://blog.csdn.net/coutamg/article/details/61924902

[^9_3]: https://www.cnblogs.com/ChrisMurphy/p/4825906.html

[^9_4]: https://blog.51cto.com/u_16099172/9987324

[^9_5]: https://www.cnblogs.com/qlqwjy/p/7814021.html

[^9_6]: https://cloud.tencent.com/developer/article/2146954

[^9_7]: https://www.reddit.com/r/learnprogramming/comments/xbnwoz/what_exactly_happens_when_a_variable_is_declared/

[^9_8]: https://www.lenovo.com/hk/zh/glossary/reference/


---

# 所以引用变量更像指针存储地址的大小即可？

是的，Java中的引用变量本质上更像是存储对象地址的指针。

- 引用变量的内存大小固定，与指针类似。
- 在32位JVM中，引用变量一般占用4字节（32位指针大小）。
- 在64位JVM中，如果开启指针压缩（Compressed OOPs），引用大小一般也是4字节；不开启时占用8字节（64位指针大小）。
- 引用变量存储的是对象在堆中的内存地址，实际对象数据存在堆内存。

因此可以把Java的引用变量类比为C/C++里的指针，存储地址大小即可.[^10_1][^10_2][^10_6][^10_8]
<span style="display:none">[^10_3][^10_4][^10_5][^10_7][^10_9]</span>

<div style="text-align: center">⁂</div>

[^10_1]: https://blog.csdn.net/sllin/article/details/104817216

[^10_2]: https://www.cnblogs.com/rickiyang/p/14206724.html

[^10_3]: https://blog.csdn.net/rzleilei/article/details/129429297

[^10_4]: https://www.zhihu.com/question/21868528

[^10_5]: https://docs.pingcode.com/baike/352538

[^10_6]: https://blog.51cto.com/u_16175455/7775140

[^10_7]: https://houbb.github.io/2019/02/26/java-object-size-03

[^10_8]: https://www.cnblogs.com/binlovetech/p/16449538.html

[^10_9]: https://arthas.aliyun.com/doc/expert/user-question-history13504.html


---

# java中的集合框架 map list是什么？

Java中的集合框架主要是用来存储和管理一组数据的结构，其中：

- **List**：是一个有序集合（序列），允许元素重复。元素按照插入顺序排列，可以通过索引访问元素。常见实现有`ArrayList`、`LinkedList`和`Vector`。适合需要保持元素顺序和允许重复的场景。
- **Map**：是键值对（key-value）的集合，键不允许重复，每个键映射一个值。Map中的键值对没有固定顺序（某些实现如`LinkedHashMap`保持插入顺序，`TreeMap`按键排序）。常见实现有`HashMap`、`TreeMap`、`LinkedHashMap`等。适合通过键快速查找对应值的场景。

总结：


| 集合类型 | 结构特点                     | 是否有序         | 是否允许重复         | 典型实现类                      | 适用场景                           |
| :------- | :--------------------------- | :--------------- | :------------------- | :------------------------------ | :--------------------------------- |
| List     | 存储单列数据，有序，允许重复 | 有序             | 允许重复             | ArrayList, LinkedList, Vector   | 需要顺序访问及重复元素的集合       |
| Map      | 存储键值对数据               | 无序（部分有序） | 键不重复，值允许重复 | HashMap, TreeMap, LinkedHashMap | 通过键快速访问对应值，管理映射关系 |

集合框架中还有Set接口，主要用来存储无序且不允许重复的元素集合。

Java集合实现了统一的接口体系，简化了数据的操作和遍历.[^11_1][^11_2][^11_3][^11_4][^11_5]
<span style="display:none">[^11_6][^11_7][^11_8][^11_9]</span>

<div style="text-align: center">⁂</div>

[^11_1]: https://blog.csdn.net/qq_31347869/article/details/107229559

[^11_2]: https://blog.csdn.net/qq_45110186/article/details/136110196

[^11_3]: https://cloud.tencent.com/developer/article/2478613

[^11_4]: https://www.cnblogs.com/ryelqy/p/14312176.html

[^11_5]: https://juejin.cn/post/6977641079902306335

[^11_6]: https://www.aliyun.com/sswb/572216.html

[^11_7]: http://www.runoob.com/java/java-collections.html

[^11_8]: https://javaguide.cn/java/collection/java-collection-questions-01.html

[^11_9]: https://www.cnblogs.com/wzh2010/p/15886677.html

