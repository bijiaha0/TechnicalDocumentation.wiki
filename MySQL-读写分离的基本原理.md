```
让 master 主数据库来响应事务性操作，让slave 从数据库 来响应select非事务性操作，然后再采用主从复制来把master上的事务性操作同步到slave数据库中。
```