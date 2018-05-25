### 参数(Apache Tomcat 7)

maxThreads:(int) The max number of active threads in this pool, default is `200`

minSpareThreads:(int) The minimum number of threads always kept alive, default is `25`

maxIdleTime:(int) The number of milliseconds before an idle thread shutsdown, unless the number of active threads are less or equal to minSpareThreads. Default value is `60000`(1 minute)

maxQueueSize:(int) The maximum number of runnable tasks that can queue up awaiting execution before we reject them. Default value is `Integer.MAX_VALUE`

prestartminSpareThreads:(boolean) Whether minSpareThreads should be started when starting the Executor or not, the default is `false`

### 最大处理能力

The number of maximum parallel connections you should set depends on your expected tomcat usage and also on the number of cores on your server. More cores on your processor => more parallel threads that can be executed.

最大并发量取决于两点：

1. Tomcat的使用方式，即应用要解决的问题本身。
2. 服务器本身的core数，CPU的Core越多，则可并行处理的线程越多。

