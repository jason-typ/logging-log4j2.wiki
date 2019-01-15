[原文链接](https://www.jianshu.com/p/ccafda45bcea)

### 1. log4j简介
log4j有三个主要的组件：
- Loggers(记录器)，日志类别和级别
- Appenders(输出源)，日志要输出到什么地方
- Layouts(布局)，日志以何种形式输出

### 1.1 Loggers
Loggers有5个有顺序的级别：DEBUG < INFO < WARN < ERROR < FATAL，顺序用来表明这条日志信息的重要程度。log4j的规则是：**输出级别不低于设定级别的日志**。如级别设置为WARN，则只会输出WARN、ERROR和FATAL级别的日志。

#### 1.2 Appenders
log4j可以控制日志输出到不同的地方，常用的有：
- org.apache.log4j.ConsoleAppender，控制台
- org.apache.log4j.FileAppender，文件
- org.apache.log4j.DailyRollingFileAppender，每天产生一个日志文件
- org.apache.log4j.RollingFileAppender，文件大小到达指定尺寸时产生一个新日志文件
- org.apache.log4j.WriterAppender，将日志以流格式发送到任意指定的地方

Appender的配置模式为：
```
log4j.appender.appenderName = className
log4j.appender.appenderName.Option1 = value1
...
log4j.appender.appenderName.OptionN = valueN
```
#### 1.3 Layouts
log4j可以在appender后面附加layout来设定日志输出的样式。log4j提供四种日志输出样式：
- org.apache.log4j.HTMLLayout，以HTML表格形式布局
- org.apache.log4j.PatternLayout，灵活的指定布局模式
- org.apache.log4j.SimpleLayout，包含信息的级别和信息字符串
- org.apache.log4j.TTCCLayout，包含日志产生的时间、线程、类别等信息

Layout的配置模式为：
```
log4j.appender.appenderName.layout =className
log4j.appender.appenderName.layout.Option1 = value1
...
log4j.appender.appenderName.layout.OptionN = valueN
```

### 2. 配置详解
log4j使用配置文件完成对Loggers、Appenders和Layouts的配置，配置文件支持两种格式：
- XML格式
- properties属性文件

下面以properties属性文件(log4j.properties文件)为例介绍log4j的配置

#### 2.1 配置根Logger
```
log4j.rootLogger = [ level ] , appenderName1, appenderName2, …
log4j.additivity.org.apache=false：表示Logger不会在父Logger的appender里输出，默认为true
```
- **level:** 设定日志的最低级别，可以设定的级别有OFF、FATAL、ERROR、WARN、INFO、DEBUG、ALL或者自定义的级别。级别的设定用于控制程序中相应级别日志信息的开关
- **appenderName：** 可以同时指定多个输出目的地，用逗号隔开

#### 2.2 配置Appender
```
log4j.appender.appenderName = className
```
**appenderName:** 设置Appender的类的名称，可选值如1.2中所述
###### 2.2.1 ConsoleAppender选项
- Threshold=WARN：指定日志的最低输出级别，默认为DEBUG
- ImmediateFlush=true：设定所有消息都会被立即输出，设为false则不输出，默认值是true
- Target=System.err：默认值是System.out

###### 2.2.2 FileAppender选项
- Threshold=WARN：指定日志的最低输出级别，默认为DEBUG
- ImmediateFlush=true：表示所有消息都会被立即输出，设为false则不输出，默认值是true
- Append=false：true表示日志附加到文件中，false表示复写文件的所有内容，默认为true
- File=/tmp/spark.log：指定消息输出到文件的路径

###### 2.2.3 DailyRollingFileAppender选项
- Threshold=WARN：指定日志的最低输出级别，默认为DEBUG
- ImmediateFlush=true：设定所有消息都会被立即输出，设为false则不输出，默认值是true
- Append=false：true表示日志附加到文件中，false表示复写文件的所有内容，默认为true
- File=/tmp/spark.log：指定消息输出到文件的路径
- DatePattern='.'yyyy-MM：每月滚动一次日志文件，即每月产生一个新的日志文件。在当前月结束时会将当前文件重命名为`spark.log.yyyy-MM`，并重写生成一个`spark.log`文件用于存放新一个月的日志。另外，也可以指定按周、天、时、分等来滚动日志文件，对应的格式如下：
  - '.'yyyy-MM：每月
  - '.'yyyy-ww：每周
  - '.'yyyy-MM-dd：每天
  - '.'yyyy-MM-dd-a：每天两次
  - '.'yyyy-MM-dd-HH：每小时
  - '.'yyyy-MM-dd-HH-mm：每分钟

###### 2.2.4 RollingFileAppender选项
- Threshold=WARN：指定日志的最低输出级别，默认为DEBUG
- ImmediateFlush=true：表示所有消息都会被立即输出，设为false则不输出，默认值是true
- Append=false：true表示日志附加到文件中，false表示复写文件的所有内容，默认为true
- File=/tmp/spark.log：指定消息输出到文件的路径
- MaxFileSize=100KB：指定文件大小。在日志文件到达该大小时，将会自动滚动，即将原来的内容移到`spark.log.1`文件中，并产生一个新的`spark.log`文件用作日志输出。大小的后缀可以是KB, MB或者GB
- MaxBackupIndex=2：指定可以产生的滚动文件的最大数，例如，设为2则可以产生`spark.log.1`，`spark.log.2`两个滚动文件和一个`spark.log`文件

#### 2.3 配置Layout
```
log4j.appender.appenderName.layout=className
```
**className:** 指定日志输出的格式，可选值如上所述
###### 2.3.1 HTMLLayout选项
- LocationInfo=true：输出java文件名称和行号，默认值是false
- Title=My Logging： 默认值是Log4J Log Messages

###### 2.3.2 PatternLayout选项
只有一个选项：`ConversionPattern`，用格式化符号设定以怎样的格式输出日志，如

```
log4j.appender.file.layout.ConversionPattern=[%-5p] %d{yyyy-MM-dd HH:mm:ss,SSS} method:%l%n%m%n
```
**格式化符号说明如下：**
- %p：输出日志信息的优先级，即DEBUG，INFO，WARN，ERROR，FATAL
- %d：输出日志时间点的日期或时间，默认格式为ISO8601，也可以在其后指定格式，如：%d{yyyy/MM/dd HH:mm:ss,SSS}
- %r：输出自应用程序启动到输出该log信息耗费的毫秒数
- %t：输出产生该日志事件的线程名
- %l：输出日志事件的发生位置，相当于%c.%M(%F:%L)的组合，包括类全名、方法、文件名以及在代码中的行数。例如：test.TestLog4j.main(TestLog4j.java:10)
- %c：输出日志信息所属的类目，通常就是所在类的全名
- %M：输出产生日志信息的方法名
- %F：输出日志消息产生时所在的文件名称
- %L: 输出代码中的行号
- %m: 输出代码中指定的具体日志信息
- %n：输出一个回车换行符
- %x：输出和当前线程相关联的NDC(嵌套诊断环境)，尤其用到像java servlets这样的多客户多线程的应用中
- %%：输出一个"%"字符

另外，还可以在%与格式字符之间加上修饰符来**控制其最小长度、最大长度、和文本的对齐方式**，如：
- c：指定输出category的名称，最小的长度是20，如果category的名称长度小于20的话，默认的情况下右对齐
- %-20c："-"号表示左对齐
- %.30c：指定输出category的名称，最大的长度是30，如果category的名称长度大于30的话，就会将左边多出的字符截掉，但小于30的话也不会补空格

### 3. 配置实例
原文作者提供了一个较全面的配置实例
```
log4j.rootLogger=DEBUG,console,dailyFile,im
log4j.additivity.org.apache=true
# 控制台(console)
log4j.appender.console=org.apache.log4j.ConsoleAppender
log4j.appender.console.Threshold=DEBUG
log4j.appender.console.ImmediateFlush=true
log4j.appender.console.Target=System.err
log4j.appender.console.layout=org.apache.log4j.PatternLayout
log4j.appender.console.layout.ConversionPattern=[%-5p] %d(%r) --> [%t] %l: %m %x %n
# 日志文件(logFile)
log4j.appender.logFile=org.apache.log4j.FileAppender
log4j.appender.logFile.Threshold=DEBUG
log4j.appender.logFile.ImmediateFlush=true
log4j.appender.logFile.Append=true
log4j.appender.logFile.File=D:/logs/log.log4j
log4j.appender.logFile.layout=org.apache.log4j.PatternLayout
log4j.appender.logFile.layout.ConversionPattern=[%-5p] %d(%r) --> [%t] %l: %m %x %n
# 回滚文件(rollingFile)
log4j.appender.rollingFile=org.apache.log4j.RollingFileAppender
log4j.appender.rollingFile.Threshold=DEBUG
log4j.appender.rollingFile.ImmediateFlush=true
log4j.appender.rollingFile.Append=true
log4j.appender.rollingFile.File=D:/logs/log.log4j
log4j.appender.rollingFile.MaxFileSize=200KB
log4j.appender.rollingFile.MaxBackupIndex=50
log4j.appender.rollingFile.layout=org.apache.log4j.PatternLayout
log4j.appender.rollingFile.layout.ConversionPattern=[%-5p] %d(%r) --> [%t] %l: %m %x %n
# 定期回滚日志文件(dailyFile)
log4j.appender.dailyFile=org.apache.log4j.DailyRollingFileAppender
log4j.appender.dailyFile.Threshold=DEBUG
log4j.appender.dailyFile.ImmediateFlush=true
log4j.appender.dailyFile.Append=true
log4j.appender.dailyFile.File=D:/logs/log.log4j
log4j.appender.dailyFile.DatePattern='.'yyyy-MM-dd
log4j.appender.dailyFile.layout=org.apache.log4j.PatternLayout
log4j.appender.dailyFile.layout.ConversionPattern=[%-5p] %d(%r) --> [%t] %l: %m %x %n
# 应用于socket
log4j.appender.socket=org.apache.log4j.RollingFileAppender
log4j.appender.socket.RemoteHost=localhost
log4j.appender.socket.Port=5001
log4j.appender.socket.LocationInfo=true
# Set up for Log Factor 5
log4j.appender.socket.layout=org.apache.log4j.PatternLayout
log4j.appender.socket.layout.ConversionPattern=[%-5p] %d(%r) --> [%t] %l: %m %x %n
# Log Factor 5 Appender
log4j.appender.LF5_APPENDER=org.apache.log4j.lf5.LF5Appender
log4j.appender.LF5_APPENDER.MaxNumberOfRecords=2000
# 发送日志到指定邮件
log4j.appender.mail=org.apache.log4j.net.SMTPAppender
log4j.appender.mail.Threshold=FATAL
log4j.appender.mail.BufferSize=10
log4j.appender.mail.From = xxx@mail.com
log4j.appender.mail.SMTPHost=mail.com
log4j.appender.mail.Subject=Log4J Message
log4j.appender.mail.To= xxx@mail.com
log4j.appender.mail.layout=org.apache.log4j.PatternLayout
log4j.appender.mail.layout.ConversionPattern=[%-5p] %d(%r) --> [%t] %l: %m %x %n
# 应用于数据库
log4j.appender.database=org.apache.log4j.jdbc.JDBCAppender
log4j.appender.database.URL=jdbc:mysql://localhost:3306/test
log4j.appender.database.driver=com.mysql.jdbc.Driver
log4j.appender.database.user=root
log4j.appender.database.password=
log4j.appender.database.sql=INSERT INTO LOG4J (Message) VALUES('=[%-5p] %d(%r) --> [%t] %l: %m %x %n')
log4j.appender.database.layout=org.apache.log4j.PatternLayout
log4j.appender.database.layout.ConversionPattern=[%-5p] %d(%r) --> [%t] %l: %m %x %n

# 自定义Appender
log4j.appender.im = net.cybercorlin.util.logger.appender.IMAppender
log4j.appender.im.host = mail.cybercorlin.net
log4j.appender.im.username = username
log4j.appender.im.password = password
log4j.appender.im.recipient = corlin@cybercorlin.net
log4j.appender.im.layout=org.apache.log4j.PatternLayout
log4j.appender.im.layout.ConversionPattern=[%-5p] %d(%r) --> [%t] %l: %m %x %n
```

### 4. 其他
暂时没有用到，后面再学习。
[原文链接](https://www.jianshu.com/p/ccafda45bcea)
