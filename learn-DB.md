#### 数据库 学习

##### 1.ES倒排索引

##### 2.ES的Nested vs Parent_Child
![比较](https://img-blog.csdn.net/20180627225358438?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dmczE5OTQ=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)


##### 3.了解MYSQL并发问题由MYSQL事务、版本控制(version)解决方案能实现的缘由
根据[参考资料](https://www.cnblogs.com/shoshana-kong/p/10516404.html)的<span style="color:red;">"知识点总结"</span> 进行深入学习,
* gap锁
* 乐观锁
分析问题Q1:A、B并发开启的事务,A修改数据并提交后B读取到的数据是新数据还是老数据,如果是老数据那这个老数据是如何存取的。
