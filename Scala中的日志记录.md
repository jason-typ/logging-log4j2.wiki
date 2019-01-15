# Scala中的日志记录
***

在Java日志组件中介绍了slf4j、log4j、log4j2及logback的关系。概括来说：slf4j提供了统一的日志接口，屏蔽了各种不同的日志系统的具体实现；而log4j、log4j2及logback则都是具体的日志系统的具体实现。

在Scala中，提供了一个slf4j的封装模块，便于更简洁高效的使用slf4j。[GitHub链接](https://github.com/lightbend/scala-logging)

## 1. scala-logging

`scala-logging`在上层封装了`slf4j`，提供了一个更方便、快捷的Logger。(Scala Logging is a convenient and fast logging library wrapping SLF4J.)

### 1.1 配置

由于`scala-logging`是对`slf4j`的封装，因此底层使用的日志系统必须要与`slf4j`兼容。使用`scala-logging`，并且底层日志系统为`logback`的sbt配置为：

```
val logback = "ch.qos.logback" % "logback-classic" % "1.2.3"
val scala_logging = "com.typesafe.scala-logging" %% "scala-logging" % "3.9.0"

lazy val loggingObjConfig = (project in file("."))
  .settings(
    name := "testObject",
    version := "0.1",
    libraryDependencies ++= Seq(scala_logging, logback)
  )
```

### 1.2 使用

`com.typesafe.scalalogging`包下的`Logging`类中封装了一个底层的`slf4j` logger。要创建一个`Logger`，

1. 传递一个`String`作为名字：

	```
	trait DefaultLogger {
		val logger = Logger("scheduler")
	}
	```
2. 传入一个`slf4j` logger实例：

	```
	val logger = Logger(LoggerFactory.getLogger("scheduler"))
	```
3. 传入一个类：

	```
	val logger = Logger(classOf[MyClass])
	```

4. using the runtime class wrapped by the implicit class tag parameter

	```
	val logger = Logger[MyClass]
	```

scala代码：

```
import com.typesafe.scalalogging.Logger
import org.slf4j.LoggerFactory

trait DefaultLogger {
  val logger = Logger("scheduler")
  // val logger = Logger(LoggerFactory.getLogger("scheduler"))
}

object testLoggingObj extends App with DefaultLogger {
  logger.info("hello")
}
```

## 2. akka-slf4j

Akka这个实现了Actor原型的模块，也提供了一个基于SLF4J的封装管理模块，能够以异步事件驱动的方式记录日志(传递给另一个Actor，专门处理日志，需要在Actor中才能使用，因此还需要加入Akka Actor的依赖包)。[Akka Logging链接](https://doc.akka.io/docs/akka/2.5/logging.html#slf4j)

### 配置

```
val akka-slf4j = "com.typesafe.akka" %% "akka-slf4j" % "2.5.17"
val logback = "ch.qos.logback" % "logback-classic" % "1.2.3"

libraryDependencies ++= Seq(akka-slf4j, logback)
```
