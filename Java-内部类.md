```
1、在一个类中定义另外一个类，这个类就叫做内部类或内置类。inner class 是一个独立的个体，与放在 outer class 外是一样的，分别占有不同的内存空间。所以内部类可以随意访问外部类中所有的方法和成员变量。
2、内部类可以让我们将逻辑上相关的一组类组织起来，并由外部类来控制内部类的可见性(外部类.内部类)。在外部使用inner class对象不能直接用new产生，内部类如果想访问某个外部类成员，必须先生成一个外部类对象，然后通过这个对象再生成一个内部类对象。
3、当我们建立一个inner class时，其对象就拥有了与外部类对象之间的一种关系，这是通过一个特殊的this reference形成的，使得内部类对象可以随意的访问外部类中所有的成员。内部类可以放在其它语句和方法中，无论嵌套多深，皆可随意访问外部类中所有成员。 
4、在方法中定义的内部类，如果要访问方法中定义的本地变量或方法的参数，则变量必须被声明final。 
5、内部类可以声明为private或protected；还可以声明为abstract或final。若为private，则只能在outer class内访问，不能在外部直接使用。 
6、内部类可以声明为static的，但此时就不能再使用外部类的非static的成员变量和非static的成员方法；相当于切断了与outer class成员的联系，只能访问outer class中的静态成员或静态方法。 
7、非static的内部类中的成员不能声明为static的，只有在顶层类或static的内部类中才可声明static成员。 
```
## 2、成员内部类
```
能够访问成员内部类的唯一途径就是通过外部类的对象！ 
A、从外部类的非静态方法中实例化内部类对象。 
class Outer { 
    private int i = 10; 
    public void makeInner(){ 
        Inner in = new Inner(); 
        in.seeOuter(); 
    } 

    class Inner{ 
        public void seeOuter(){ 
            System.out.print(i); 
        } 
    } 
} 

B、从外部类的静态方法中实例化内部类对象。 
class Outer { 
    private int i = 10; 
    class Inner{ 
        public void seeOuter(){ 
            System.out.print(i); 
        } 
    } 

    public static void main(String[] args) { 
        Outer out = new Outer(); 
        Outer.Inner in = out.new Inner(); 
        //Outer.Inner in = new Outer().new Inner(); 
        in.seeOuter(); 
    } 
} 

C、内部类的this引用。 
普通的类可以用this引用当前的对象，内部类也是如此。但是假若内部类想引用外部类当前的对象呢？用“外部类名”.this；的形式,如下例的Outer.this。 
class Outer { 
    class Inner{ 
        public void seeOuter(){ 
            System.out.println(this); 
            System.out.println(Outer.this); 
        } 
    } 
} 

class Test{ 
    public static void main(String[] args) { 
        new Outer().new Inner().seeOuter(); 
    } 
} 

D、成员内部类的修饰符。 
对于普通的类，可用的修饰符有final、abstract、strictfp、public和默认的包访问。 
但是成员内部类更像一个成员变量和方法。 
可用的修饰符有：final、abstract、public、private、protected、strictfp和static。 
一旦用static修饰内部类，它就变成静态内部类了。

```
## 3、方法内部类
```
顾名思义，把类放在方法内。 
class Outer { 
    public void doSomething(){ 
        class Inner{ 
            public void seeOuter(){} 
        } 
    } 
} 
A、方法内部类只能在定义该内部类的方法内实例化，不可以在此方法外对其实例化。 
B、方法内部类对象不能使用该内部类所在方法的非final局部变量。 
因为方法的局部变量位于栈上，只存在于该方法的生命期内。当一个方法结束，其栈结构被删除，局部变量成为历史。但是该方法结束之后，在方法内创建的内部类对象可能仍然存在于堆中！例如，如果对它的引用被传递到其他某些代码，并存储在一个成员变量内。正因为不能保证局部变量的存活期和方法内部类对象的一样长，所以内部类对象不能使用它们。 
下面是完整的例子： 
class Outer { 
    public void doSomething(){ 
        final int a =10; 
        class Inner{ 
            public void seeOuter(){ 
                System.out.println(a); 
            } 
        } 
        Inner in = new Inner(); 
        in.seeOuter(); 
    } 

    public static void main(String[] args) { 
        Outer out = new Outer(); 
        out.doSomething(); 
    } 
} 

C、方法内部类的修饰符。 
与成员内部类不同，方法内部类更像一个局部变量。 
可以用于修饰方法内部类的只有final和abstract。 
D、静态方法内的方法内部类。 
静态方法是没有this引用的，因此在静态方法内的内部类遭受同样的待遇，即：只能访问外部类的静态成员。 

```
## 4、匿名内部类
```
顾名思义，没有名字的内部类。表面上看起来它们似乎有名字，实际那不是它们的名字。 
A、继承式的匿名内部类。 
class Car { 
    public void drive(){ 
        System.out.println("Driving a car!"); 
    } 
} 

class Test{ 
    public static void main(String[] args) { 
        Car car = new Car(){ 
            public void drive(){ 
                System.out.println("Driving another car!"); 
            } 
        }; 
        car.drive(); 
    } 
} 
结果输出了：Driving another car! Car引用变量不是引用Car对象，而是Car匿名子类的对象。 
建立匿名内部类的关键点是重写父类的一个或多个方法。再强调一下，是重写父类的方法，而不是创建新的方法。因为用父类的引用不可能调用父类本身没有的方法！创建新的方法是多余的。简言之，参考多态。 
B、接口式的匿名内部类。 
interface Vehicle { 
    public void drive(); 
} 

class Test{ 
    public static void main(String[] args) { 
        Vehicle v = new Vehicle(){ 
            public void drive(){ 
                System.out.println("Driving a car!"); 
            } 
        }; 
        v.drive(); 
    } 
} 
上面的代码很怪，好像是在实例化一个接口。事实并非如此，接口式的匿名内部类是实现了一个接口的匿名类。而且只能实现一个接口。 
C、参数式的匿名内部类。 
class Bar{ 
    void doStuff(Foo f){} 
} 

interface Foo{ 
    void foo(); 
} 

class Test{ 
    static void go(){ 
        Bar b = new Bar(); 
        b.doStuff(new Foo(){ 
            public void foo(){ 
                System.out.println("foofy"); 
            } 
        }); 
    } 
}
```
## 静态嵌套类
```
从技术上讲，静态嵌套类不属于内部类。因为内部类与外部类共享一种特殊关系，更确切地说是对实例的共享关系。而静态嵌套类则没有上述关系。它只是位置在另一个类的内部，因此也被称为顶级嵌套类。 
静态的含义是该内部类可以像其他静态成员一样，没有外部类对象时，也能够访问它。静态嵌套类不能访问外部类的成员和方法。 
class Outer{ 
    static class Inner{ 
        public void doSomething(){ 
            System.out.println("hongnix@163.com"); 
        } 
    } 
} 

class Test { 
    public static void main(String[] args){ 
        new Outer.Inner().doSomething(); 
    } 
} 
```