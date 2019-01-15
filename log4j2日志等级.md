
### log4j2预设日志级别
log4j2预定义了8个日志等级，并用数字来标志，等级与其对应的数字分别为：
 - OFF, 0
 - FATAL, 100
 - ERROR, 200
 - WARN, 300
 - INFO, 400
 - DEBUG, 500
 - TRACE, 600
 - ALL, Integer.MAX_VALUE

各个级别之间有顺序，顺序表明这条日志的重要程度，数字越小级别越高。log4j的规则是：**输出级别不低于设定级别的日志**。如级别设置为WARN，则只会输出WARN、ERROR和FATAL级别的日志。

### 预置日志级别的方法

一般记录日志时需要指定日志的级别，如：
```Scala
val logger = LogManager.getLogger(this.getClass.getName)
logger.log(level: Level, message: String)
```
对于预置的日志级别，log4j2提供了一些快捷的方法。比如预置的debug级别，可以直接调用
```Scala
logger.debug(message: String)
```

### log4j2自定义日志级别
log4j2还允许自定义日志级别，需要提供级别的名称以及对应的级别数字。自定义日志级别有两种方式：在代码中使用`Level.forName()`方法，或直接在配置文件中指定。

###### 1. 在配置文件中定义日志级别

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN">
  <!-- Define custom levels before using them for filtering below. -->
  <CustomLevels>
    <CustomLevel name="DIAG" intLevel="350" />
    <CustomLevel name="NOTICE" intLevel="450" />
    <CustomLevel name="VERBOSE" intLevel="550" />
  </CustomLevels>

  <Appenders>
    <Console name="Console" target="SYSTEM_OUT">
      <PatternLayout pattern="%d %-7level %logger{36} - %msg%n"/>
    </Console>
    <File name="MyFile" fileName="logs/app.log">
      <PatternLayout pattern="%d %-7level %logger{36} - %msg%n"/>
    </File>
  </Appenders>
  <Loggers>
    <Root level="trace">
      <!-- Only events at DIAG level or more specific are sent to the console. -->
      <AppenderRef ref="Console" level="diag" />
      <AppenderRef ref="MyFile" level="trace" />
    </Root>
  </Loggers>
</Configuration>
```
级别需要在使用前定义，级别的顺序使用数字定义，输出规则不变。

###### 2. 在代码中配置
```Java
// This creates the "VERBOSE" level if it does not exist yet.
final Level VERBOSE = Level.forName("VERBOSE", 550);

final Logger logger = LogManager.getLogger();
logger.log(VERBOSE, "a verbose message"); // use the custom VERBOSE level

// Create and use a new custom level "DIAG".
logger.log(Level.forName("DIAG", 350), "a diagnostic message");

// Use (don't create) the "DIAG" custom level.
// Only do this *after* the custom level is created!
logger.log(Level.getLevel("DIAG"), "another diagnostic message");

// Using an undefined level results in an error: Level.getLevel() returns null,
// and logger.log(null, "message") throws an exception.
logger.log(Level.getLevel("FORGOT_TO_DEFINE"), "some message"); // throws exception!
```
