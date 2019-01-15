log4j2三个重要组件
- appenders，log event的destination，即日志记录到哪里
- layouts，log的格式
- filters，根据给定条件过滤数据

## log4j2配置

log4j2的默认配置如下：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN">
  <Appenders>
    <Console name="Console" target="SYSTEM_OUT">
      <PatternLayout pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n"/>
    </Console>
  </Appenders>
  <Loggers>
    <Root level="error">
      <AppenderRef ref="Console"/>
    </Root>
  </Loggers>
</Configuration>
```
1. 根节点

  配置从根节点`Configuration`开始。在根节点可以配置几个属性：status、monitorInterval、package等。
  - status，log4j2这个日志框架本身也会有一些日志可以打印，这个参数就是用来指定这部分日志的打印级别
  - monitorInterval，log4j2支持自动监测配置文件的变化，并对配置的变化动态的对日志打印做出修改。这个参数用来指定监测的时间间隔，单位为秒，最小为5s
  - package，用于自定义插件，在初始化时会到package指定的包下扫描自定义的插件
2. Appenders节点

  Appenders节点中定义日志记录器的配置，用于定义日志记录到什么位置、日志的格式、日志的过滤条件等。常用的有Console、RollingFile等。这个节点中可以定义多个Appender，定义后要想使用还需要在Loggers节点中添加配置。默认配置中添加了一个Console日志记录器
  - Console，命令行输出
    - name，这个输出器的名字，下面在Loggers节点中会用到
    - target，命令行使用哪个输出
    - PatternLayout，输出格式
3. Loggers节点

  用来定义日志记录器。日志记录器可以有多个，具体的配置在上面的Appenders节点中添加。这里可以配置日志记录器的日志最低级别，程序中只会打印出高于这个级别的日志。Loggers节点有两个子节点：
  - Logger，一般用于给某个类或包单独指定日志记录器。比如项目中用到了一些底层框架，想要屏蔽底层框架的输出的话，就可以把底层框架的包单独指定一个logger
  - Root，根日志记录器，对于没有指定的包(下面的类)，统一使用这个记录器输出。

### Appenders
Appender负责将日志记录发送到指定的目的地。几种常见的Appender有Console、File、RollingFile，log4j2还提供了支持写到Cassandra、JDBC、Flume、Kafka等的插件。
##### 1. RollingFileAppender
将日志输出到文件，并根据配置的policy，进行文件的切换。RollingFileAppender需要两种配置：TriggeringPolicy和RolloverStrategy。
###### Triggering Policies
TriggeringPolicy决定何时触发一个rollover，有两种常见的触发方式：
  - 按时间触发，以一定的时间间隔触发，切换文件。时间单位由date pattern指定
  - 按文件大小触发，当文件达到一定大小后，切换文件

###### Rollover Strategies
Rollover Strategies决定在触发一个Rollover后，如何处理，有几种常见方式：
- Default Rollover Strategy
  默认的处理方式，通过在RollingFileAppender的`filePattern`属性中指定格式，如：
  ```xml
  <RollingFile name="RollingFile" fileName="${LOG_HOME}/rollingfile.log"
                        filePattern="${LOG_HOME}/$${date:yyyy-MM}/rollingfile-%d{MM-dd-yyyy}-%i.log.gz">
                        ...
  ```
  在`filePattern`中可以包括时间属性，会以当前的时间进行填充；可以包含数字，这个数字在切换文件时会递增；可以通过后缀包含压缩方式，决定如何处理Rollover文件。上面的定义中，当Rollover触发后，当前的文件会被重命名为rollingfile-时间-1.log，并进行压缩，放到相应的目录下，新建一个rollingfile.log文件，并将接下来的日志记录到这个文件中。
  另外可以通过`max`指定最多保留多少个文件，如：
  ```xml
  <DefaultRolloverStrategy max="20"/>
  ```
- DirectWrite Rollover Strategy
  待看

### Filters
使用Filter判断一条Log Event是否应该被发布，以及如何进行发布。这一过程通过调用Filter的某一个filter方法来完成，filter方法返回3个结果之一：`ACCEPT`，`DENY`或`NEUTRAL`。

#### 定义位置
Filter可以在以下几个地方定义：
1. 在根节点Configuration下直接配置。这种Filter是针对全局的，log事件会首先被这种filter进行过滤，被过滤掉的log不会被传递到loggers中进一步处理。但是如果某个log事件被一个全局性的filter判定通过，那么这条log日志就不需要再使用其他全局性的filter或者logger的level级别进行二次判定了。
2. Logger Filter，在某个具体的Logger中配置，只针对当前的Logger有效。
3. Appender Filter，在某个具体的Appender中配置
4. Appender Reference Filter，用于判定Logger是否需要将这条日志路由到这个Appender

#### Filters类型
几种常用的Filters：
1. ThresholdFilter

  指定一个级别，并分别定义不低于与低于这个级别的动作(是否接受)，如：
  ```
  <ThresholdFilter level="WARN" onMatch="ACCEPT" onMismatch="DENY" />
  ```
2. Burst
