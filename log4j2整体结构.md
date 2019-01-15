log4j2的整体结构如图：

![log4j2整体架构](https://logging.apache.org/log4j/2.x/images/Log4jClasses.jpg)

要使用log4j2的API，首先需要使用`LogManager`创建一个Logger。`LogManager`会定位到合适的`LoggerContext`并从中获取一个Logger。当需要创建一个Logger时，需要将Logger与一个`LoggerConfig`关联起来。`LoggerConfig`需要包含以下三个之一：
- `LoggerConfig`的名称与Logger的名字相同
- package的名称
- 根logger的配置(the root LoggerConfig)

其中，`LoggerConfig`是根据配置文件中的loggers节点配置的。最终负责LogEvents输出的是LoggerConfig关联到的Appender。
