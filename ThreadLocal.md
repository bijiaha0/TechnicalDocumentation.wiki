## ThreadLocal 底层原理
```
Java 的实现里面ThreadLocalMap是属于Thread的(每个线程持有一个 Map 并维护了 ThreadLocal 对象与具体实例的映射)，ThreadLocal仅仅是一个代理工具类。
```
## 不容易产生内存泄漏
```
ThreadLocal的生命周期往往都比线程要长。Java 的实现中 Thread 持有 ThreadLocalMap ，而且 ThreadLocalMap 里对 ThreadLocal 的引用还是弱引用，所以只要Thread对象可以被回收，那么ThreadLocalMap就能被回收。
```
## 在线程池中使用 ThreadLocal，如果不谨慎就可能导致内存泄漏
```
线程池中线程的存活时间太长，往往都是和程序同生共死的，这就意味着Thread持有的ThreadLocalMap一直都不会被回收，再加上ThreadLocalMap中的Entry对ThreadLocal是弱引用，所以只要ThreadLocal结束了自己的生命周期是可以被回收掉的。但是Entry中的Value却是被Entry强引用，所以即便Value的生命周期结束了，Value也是无法被回收的，从而导致内存泄漏。
```
## 那在线程池中，我们该如何正确使用ThreadLocal呢？
```
既然JVM不能做到自动释放对Value的强引用，那我们手动释放就可以了。try{}finally{}
```
## 总结
```
ThreadLocal 适用于变量在线程间隔离且在方法见共享的场景。
线程本地存储模式本质上是一种避免共享的方案，没有共享，自然也就没有并发问题啦。
如果你需要在并发场景中使用一个线程不安全的工具类，最简单的方案就是避免共享。避免共享有两种方案，一种方案是将这个工具类作为局部变量使用，另外一种方案就是线程本地存储模式。这两种方案，局部变量方案的缺点是在高并发场景下会频繁创建对象，而线程本地存储方案，每个线程只需要创建一个工具类的实例，所以不存在频繁创建对象的问题。
```
