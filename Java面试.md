## 谈谈你对Java平台的理解？Java是解释执行，这句话对吗？

Java本身是一种面向对象的语言，最显著的特性有两个方面：
一、所谓的书写一次，到处运行，能够非常容易地获得跨平台能力；
二、垃圾收集，Java通过垃圾收集器回收分配内存，大部分情况下，程序员不需要自己操心内存的分配和回收。
三、Java语言特性，包括泛型，Lambda等语言特性；
四、基础类库：集合、IO/NIO、网络、并发、安全等基础类库。
五、Java的类加载机制:内嵌的Class-Loader【Bootstrap、Application和Extension Class-Loader】。
六、类加载大致过程：加载、验证、链接、初始化。

Javac的编译，编译Java源码生成的.class文件里面实际是字节码，而不是可以直接执行的机器码。JDK 8 实际是解释和编译混合的一种模式，即所谓的混合模式。我们开发的Java的源代码，首先通过Javac编译成字节码，然后，在运行时，通过Java虚拟机内嵌的解释器将字节码转换为最终的机器码。但是常见的JVM都提供了JIT（Just In Time）编译器，也就是所谓的动态编译器，JIT能够在运行时将热点代码编译成机器码，这种情况下部分热点代码就属于编译执行，而不是解释执行了。

## Exception和Error有什么区别？另外，运行时异常与一般异常有什么区别？
Exception和Error都是继承了Throwable类，在Java中只有Throwable类型的实例才可以被抛出【throw】或者捕获【catch】，它是异常处理机制的基本组成类型。
Exception和Error体现了Java平台设计者对不同异常情况的分类。
Exception是程序正常运行中，可以预料的意外情况，可能并且应该被捕获，进行相应处理。
Error是指在正常情况下，不大可能出现的情况，绝大部分的Error都会导致程序处于非正常、不可恢复状态。既然是非正常情况，所以不便于也不需要捕获，常见的比如OutOfMemoryError之类，都是Error的子类。
Exception又分为可检查（checked）异常和不检查（unchecked）异常，可检查异常在源代码里必须显式地进行捕获处理，这是编译器检查的一部分；不检查异常就是所谓的运行时异常，类似NullPointerException、ArrayIndexOutOfBoundsException之类，通常是可以编码避免的逻辑错误，具体根据需要来判断是否需要捕获，并不会在编译器强制要求。













