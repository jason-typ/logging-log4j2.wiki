目前，我司Data团队线上问题的报警主要用的是Slack。但Slack消息的及时发现性不强，导致线上问题解决速度严重拖慢。因此最近希望将Data团队这边的报警整理一下。

目前初步的方案是设计一个主动式监控服务，主动查询Data团队的各个服务(暂称为Keeper)，如Spark、Kylin、GraphQL等，这里Keeper负责监活。另外，对于代码内部的其他报警级别，由代码内部直接发送log信息到AWS SQS。Keeper中不断读取SQS中的消息，在收到符合条件的日志消息后，使用DevOps团队提供的接口，发出报警。

关于代码内部主动发送消息到SQS这一部分，目前使用的底层日志框架各不相同，现希望统一上层使用slf4j接口，底层使用log4j2日志框架来完成。log4j2的可扩展性很高，目前需要实现一个发送日志文件到SQS的Appender。

这里的Wiki主要用来记录log4j2的学习笔记。

- [Java日志组件](https://github.com/jason-typ/logging-log4j2/wiki/Java%E6%97%A5%E5%BF%97%E7%BB%84%E4%BB%B6)
- [log4j配置](https://github.com/jason-typ/logging-log4j2/wiki/log4j%E9%85%8D%E7%BD%AE)
- [log4j配置文件实例](https://github.com/jason-typ/logging-log4j2/wiki/log4j.properties)
- [Scala中的日志记录](https://github.com/jason-typ/logging-log4j2/wiki/Scala%E4%B8%AD%E7%9A%84%E6%97%A5%E5%BF%97%E8%AE%B0%E5%BD%95)
- [log4j2整体学习](https://github.com/jason-typ/logging-log4j2/wiki/log4j2%E6%95%B4%E4%BD%93%E5%AD%A6%E4%B9%A0)
- [ log4j2日志等级](https://github.com/jason-typ/logging-log4j2/wiki/log4j2%E6%97%A5%E5%BF%97%E7%AD%89%E7%BA%A7)
- [log4j2插件机制](https://github.com/jason-typ/logging-log4j2/wiki/log4j2%E6%8F%92%E4%BB%B6%E6%9C%BA%E5%88%B6)
- [log4j2配置文件实例](https://github.com/jason-typ/logging-log4j2/wiki/log4j2.xml)