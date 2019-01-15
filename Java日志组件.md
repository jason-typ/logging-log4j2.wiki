[原文链接](https://www.jianshu.com/p/85d141365d39)，这篇文章详细对比了logback和slf4j2。目前的项目中，日志信息的打印比较随意，查看起来很不方便，需要学习一下日志系统规范一下日志信息的打印。

## 1. Java中日志框架的关系
### 1.1 log4j、logback与log4j2
- **log4j**
  一个拥有很长历史的优秀的Java日志框架，在2015年终止了维护，但仍有不少系统的日志框架选择了log4j。
- **logback**
  log4j的作者在公司被收购然后离开原公司后，重新开发了一套新的日志框架logback。logback吸收了log4j的经验，做了很多的改进
  logback被分为3个组件：logback-core, logback-classic以及logback-access。其中，logback-core是核心，是另外两个组件的基础。logback-classic则实现了slf4j的API(logback原生实现了slf4j的api，不需要适配层)
- **log4j2**
  在log4j被Apache Foundation收购后，重新开发的一套日志框架

### 1.2 slf4j
slf4j是一个“日志门面”（Logging Facade），而不是一个完整的日志框架。它提供了一套记录日志的api，但不提供输出日志的功能，而是通过对接如log4j、java.util.logging等日志框架，来实现日志的输出。使得项目与日志框架的具体实现解耦。

slf4j之前有另一个类似的工具，叫做Apache Commons Logging (之前叫 Jakarta Commons Logging，JCL)。改进后的slf4j有很大的优势(具体的没有去了解)。

slf4j与日志框架的集成结构：

![slf4j与日志框架](https://www.slf4j.org/images/concrete-bindings.png)

在没有日志框架搭配的情况下，slf4j没有输出功能，因此不会有日志输出。另外，由于slf4j与logback是同一个人开发的，原生实现了slf4j的api，因此不需要适配层。

slf4j的一些适配库为：
- `g:org.slf4j a:slf4j-log4j12`：使用log4j日志框架
- `g:org.apache.logging.log4j a:log4j-slf4j-impl`，使用log4j2日志框架

另外，由于历史原因，一些项目扔在使用一些旧版本的日志输出框架或日志框架抽象(JCL)，slf4j提供桥接功能，将其他日志框架的输出桥接到slf4j上，然后再输出。slf4j的一些桥接库有：
- `g:org.slf4j log4j-over-slf4j`，将使用log4j api输出的日志桥接至slf4j
- `g:org.slf4j a:jcl-over-slf4j`，将使用JCL api输出的日志桥接至slf4j
- `g:org.slf4j a:jul-to-slf4j`，将使用java.util.logging输出的日志桥接至slf4j
- `g:org.apache.logging.log4j a:log4j-to-slf4j`，将使og4j2输出的日志桥接至slf4j

(slf4j唯独没有提供log4j2的适配库和桥接库，log4j-slf4j-impl和log4j-to-slf4j都是Apache Logging自己开发的)

## 2. slf4j的使用
经过了解，日志的输出一般都使用slf4j搭配底层的日志框架来完成，主流的日志框架有`log4j2`和`logback`。
### 2.1 slf4j+log4j2基本使用

- **log4j2的sbt配置**
  ```
  libraryDependencies += "org.apache.logging.log4j" % "log4j-api" % "2.11.1"
  libraryDependencies += "org.apache.logging.log4j" % "log4j-core" % "2.11.1"
  ```
  但在maven上还有一个`org.apache.logging.log4j" % "log4j" % "2.11.1"`看上去像是上面两个包的集合。

- **slf4j的sbt配置为**

  ```
  libraryDependencies += "org.slf4j" % "slf4j-api" % "1.7.25"
  ```
- **适配层sbt配置**

  ```
  "org.apache.logging.log4j" % "log4j-slf4j-impl" % "2.11.1"
  ```
- **添加配置文件**
  在src/main/resources目录下添加配置文件，log4j2会自动搜索该配置文件(log4j2.xml或log4j2.properties)并加载。配置另外看，这里只认识结构

- **代码中使用**

```Scala
import org.slf4j.LoggerFactory

object testLog {
  def main(args: Array[String]): Unit = {
    val logger = LoggerFactory.getLogger(this.getClass.getName)
    logger.info("hello world")
  }
}
```
### 2.2 slf4j+logback基本使用
与使用log4j2的实现一样，只需要把底层框架的log4j2替换为logback即可
```
libraryDependencies += "ch.qos.logback" % "logback-classic" % "1.2.3"
```

## 进阶使用
[进阶使用](https://zhuanlan.zhihu.com/p/36554554)
