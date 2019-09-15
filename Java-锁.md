## 时间片结束，synchronized 不会释放锁
对于一个已经竞争到同步锁的线程，在还没有走出同步块的时候，即使时间片结束也不会释放锁。
另外，对于通过调用sleep或wait，notify方法主动挂起线程的情况：通过sleep方式也是不会释放同步锁的，而wait，notify是会释放锁的。

## synchronized可重入锁的实现
```
之前谈到过，每个锁关联一个线程持有者和一个计数器。当计数器为0时表示该锁没有被任何线程持有，那么任何线程都都可能获得该锁而调用相应方法。当一个线程请求成功后，JVM会记下持有锁的线程，并将计数器计为1。此时其他线程请求该锁，则必须等待。而该持有锁的线程如果再次请求这个锁，就可以再次拿到这个锁，同时计数器会递增。当线程退出一个synchronized方法/块时，计数器会递减，如果计数器为0则释放该锁。
```
## DK自带线程池的使用场景
```
newCachedThreadPool: 执行很多短期异步的小程序或者负载较轻的服务器
newFixedThreadPool: 执行长期的任务，性能好很多
newSingleThreadExecutor: 一个任务一个任务执行的场景
NewScheduledThreadPool: 周期性执行任务的场景
```
## 线程池任务执行流程
```
当线程池小于corePoolSize时，新提交任务将创建一个新线程执行任务，即使此时线程池中存在空闲线程。
当线程池达到corePoolSize时，新提交任务将被放入workQueue中，等待线程池中任务调度执行
当workQueue已满，且maximumPoolSize>corePoolSize时，新提交任务会创建新线程执行任务
当提交任务数超过maximumPoolSize时，新提交任务由RejectedExecutionHandler处理
当线程池中超过corePoolSize线程，空闲时间达到keepAliveTime时，关闭空闲线程
当设置allowCoreThreadTimeOut(true)时，线程池中corePoolSize线程空闲时间达到keepAliveTime也将关闭

```
## synchronized的锁静态方法和锁普通方法的区别

```
锁对象不同：Class对象、普通对象
```
## synchronized锁静态方法和普通方法后，会产生同步阻塞嘛？
```
不会
```
