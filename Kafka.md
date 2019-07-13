kafka的消息：Topic由分区组成，每个分区运行在不同的Broker上。

一个group内，消费者比partition多的话，就是浪费【多余的消费者不会去消费】。

partition的数量正好是消费者数量的整数倍【一个消费者可以去消费两个到三个】。

如果consumer从多个partition上读到数据，是不保证顺序性的【跨分区是不保证顺序性的】。



