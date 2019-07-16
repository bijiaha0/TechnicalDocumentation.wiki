参考博客地址：https://www.cnblogs.com/skywang12345/p/3324958.html
## equals()方法的作用
equals()的作用是 用来判断两个对象是否相等。
equals()定义在JDK的Object.java中。通过判断两个对象的地址是否相等（即，是否是同一个对象）来区分它们是否相等。
源码如下：
```
public boolean equals(Object obj) {
    return (this == obj);
}
```
既然Object.java中定义了equals()方法，这就意味着所有的Java类都实现了equals()方法，所有的类都可以通过equals()去比较两个对象是否相等。默认的equals()方法，等价于“==”方法。因此，我们通常会重写equals()方法；若两个对象的内容相等，则equals()方法返回true；否则，返回false。
1、若某个类没有覆盖equals()方法，当它的通过equals()比较两个对象时，实际上是比较两个对象是不是同一个对象。这时，等价于通过“==”去比较这两个对象。
2、我们可以覆盖类的equals()方法，来让equals()通过其它方式比较两个对象是否相等。通常的做法是：若两个对象的内容相等，则equals()方法返回true；否则，返回fasle。


## equals()方法与==的区别是什么？
== : 它的作用是判断两个对象的地址是不是相等。即，判断两个对象是不是同一个对象。

equals() : 它的作用也是判断两个对象是否相等。但它一般有两种使用情况(前面第1部分已详细介绍过)：
                 情况1，类没有覆盖equals()方法。则通过equals()比较该类的两个对象时，等价于通过“==”比较这两个对象。
                 情况2，类覆盖了equals()方法。一般，我们都覆盖equals()方法来两个对象的内容相等；若它们的内容相等，则返回true(即，认为这两个对象相等)。


## hashCode()的作用是什么？
hashCode() 的作用是获取哈希码，也称为散列码；它实际上是返回一个int整数。这个哈希码的作用是确定该对象在哈希表中的索引位置。
也就是说：hashCode() 在散列表中才有用，在其它情况下没用。在散列表中hashCode() 的作用是获取对象的散列码，进而确定该对象在散列表中的位置。


## hashCode()和equals()之间有什么联系？
创建“类对应的散列表”。我们会在HashSet, Hashtable, HashMap等等这些本质是散列表的数据结构中，用到该类。
 在这种情况下，该类的“hashCode() 和 equals() ”是有关系的：
        1)、如果两个对象相等，那么它们的hashCode()值一定相同。
            这里的相等是指，通过equals()比较两个对象时返回true。【一关一关的过，先过了hashCode()相等那关，才能到equals()那关。】
        2)、如果两个对象hashCode()相等，它们并不一定相等。
在这种情况下。若要判断两个对象是否相等，除了要覆盖equals()之外，也要覆盖hashCode()函数。否则，equals()无效。
例如，创建Person类的HashSet集合，必须同时覆盖Person类的equals() 和 hashCode()方法。


## Java对equals()的要求。
```
1. 对称性：如果x.equals(y)返回是"true"，那么y.equals(x)也应该返回是"true"。
2. 反射性：x.equals(x)必须返回是"true"。
3. 类推性：如果x.equals(y)返回是"true"，而且y.equals(z)返回是"true"，那么z.equals(x)也应该返回是"true"。
4. 一致性：如果x.equals(y)返回是"true"，只要x和y内容一直不变，不管你重复x.equals(y)多少次，返回都是"true"。
5. 非空性，x.equals(null)，永远返回是"false"；x.equals(和x不同类型的对象)永远返回是"false"。 
```










