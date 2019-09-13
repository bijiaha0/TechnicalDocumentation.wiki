```
1、在一个类中定义另外一个类，这个类就叫做内部类或内置类。inner class 是一个独立的个体，与放在 outer class 外是一样的，分别占有不同的内存空间。所以内部类可以随意访问外部类中所有的方法和成员变量。
2、内部类可以让我们将逻辑上相关的一组类组织起来，并由外部类来控制内部类的可见性(外部类.内部类)。在外部使用inner class对象不能直接用new产生，内部类如果想访问某个外部类成员，必须先生成一个外部类对象，然后通过这个对象再生成一个内部类对象。
3、当我们建立一个inner class时，其对象就拥有了与外部类对象之间的一种关系，这是通过一个特殊的this reference形成的，使得内部类对象可以随意的访问外部类中所有的成员。内部类可以放在其它语句和方法中，无论嵌套多深，皆可随意访问外部类中所有成员。 
4、在方法中定义的内部类，如果要访问方法中定义的本地变量或方法的参数，则变量必须被声明final。 
5、内部类可以声明为private或protected；还可以声明为abstract或final。若为private，则只能在outer class内访问，不能在外部直接使用。 
6、内部类可以声明为static的，但此时就不能再使用外部类的非static的成员变量和非static的成员方法；相当于切断了与outer class成员的联系，只能访问outer class中的静态成员或静态方法。 
7、非static的内部类中的成员不能声明为static的，只有在顶层类或static的内部类中才可声明static成员。 
```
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
