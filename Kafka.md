kafka的消息：Topic由分区组成，每个分区运行在不同的Broker上。

一个group内，消费者比partition多的话，就是浪费【多余的消费者不会去消费】。

partation的数量正好是消费者数量的整数倍。
