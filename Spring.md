## Spring 事务
编程事务：手动事务 自己去begin、commit、rollback
声明事务：使用编程式事务+反射机制进行包装。

事务是程序运行如果没有错误,会自动提交事物,如果程序运行发生异常,则会自动回滚。 
如果使用了try捕获异常时.一定要在catch里面手动回滚。
事务手动回滚代码
TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
