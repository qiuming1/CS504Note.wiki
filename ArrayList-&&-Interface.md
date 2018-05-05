### ArrayList
    instanceof
    System.out.println(s instanceof simple); // true;
    Wraper class:包装  int ->Ingeter; char -> String; double-> Double; 

***
## Interface
    1.接口，一个抽象类型，抽象方法的集合，一个类通过继承接口的方式从而继承接口的抽象方法
    2.接口并不是类，一类描述对象的属性和方法，接口包含要实现的方法；
    3.除非要实现的接口是抽象类，否则该类要定义接口中所有的方法。

    -contains the definition of methods or contants
    -there is no implemention of methods
    -like a ' contract'

    1.A class will " implements" the interface: a class have to provide the defination for the method
    2. can not be instantiated.
    MUST have same signature.
![interface](https://i.stack.imgur.com/dIoZ1.png)

**接口与类的区别**

    1.不能用于实例化对象。
    2.没有构造方法
    3.所有方法必须是抽象方法
    4.不能包含成员变量，除了static和final变量
**接口的特性**

    1.每一个方法也是隐式抽象的 ->public abstract
    2.可以含有变量->public static final
    3.方法不能在接口中实现，只能由实现接口的类来实现接口的方法

**Override method**

    1.类在实现接口的方法时，不能抛出强制性异常，只能在接口中，或者继承接口的抽象类中抛出强制性异常。
    2.Override method时，要保持一致的方法名，并且应该保持相同或者相兼容的返回值类型。
    3.如果实现接口的类是抽象类，那么就没有必要实现该接口的方法
**Interface 多继承**

    public interface Hockey extends Sports,Event{}
**final**

    final关键字声明类，可以把类定义为不能继承的，即最终类；或者用于修饰方法，该方法不能被子类重写；
**inheritance constructor 构造器**

    子类不能继承父类的构造器，构造方法，或者构造函数。



