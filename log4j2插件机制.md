[原文链接](https://github.com/OuZhencong/log4j2/wiki/Log4j-2%E7%9A%84%E6%8F%92%E4%BB%B6%E6%9C%BA%E5%88%B6)
[原文链接](https://logging.apache.org/log4j/2.x/manual/plugins.html)

Log4j 2提供了一个比Log4j1的时候更好的扩展机制。在Log4j1中，如果一个组件，比如说希望自定义一个新的日志格式的转换器，那么做法只能是说通过继承PatternLayout来扩展它，然后通过代码来实现这个转换器的新增。但是在Log4j2中，将会通过插件的机制来大大地增强其日志库的扩展能力。

Log4j2的这个扩展机制的主要实现方式是：通过Plugin注解将一个类声明为log4j2的插件，并在初始化时调用PluginManager，扫描在配置文件中声明的那些packages，如果找到了相应的被注解为Plugin的类，就会按照注解加载这些类。在配置文件中的配置方式如：
```xml
<configuration status="debug" name="XMLConfigTest" packages="org.apache.logging.log4j.test">
</configuration>
```
通过这个配置，在log4j2初始化时，`PluginManager`会去扫描`org.apache.logging.log4j.test`这个包。假如有一个类声明如下：
```Java
@Plugin(name = "SqsAppender", category = "Core", elementType = "appender", printObject = true)
public class SqsAppender extends AbstractAppender {
```
PluginManager就会知道这是一个Appender，名称为SqsAppender，类别为Core。配置文件中名称为SqsAppender的Appender的配置就会传到这个类中。

`PluginManager`会从5个地方查找插件：
1. classpath中，包含序列化的插件名称的文件。这些文件会在build时自动生成
2. Serialized plugin listing files in each active OSGi bundle(不懂)
3. 属性`log4j.plugin.packages`指定的`package`的位置
4. 使用静态方法`PluginManager.addPackages`传入的package下
5. log4j2配置文件的`packages`声明

对于所有的plugin，类别共有四种：Core，Converter、KeyProvider和LookUp。

#### Core
Core Plugin是指在配置文件中可以直接看到的一个元素，如Appender、Logger、Layout或Filter。

每个Core Plugin都必须声明一个使用注解`@PluginFactory`或`@PluginBuilderFactory`修饰的的静态方法。前者用作一个工厂方法，提供各种选项作为方法的参数；后一种作用？and the latter is used to construct a new Builder<T> class whose fields are used for injecting attributes and child nodes。为了使配置文件中的参数正确的传递到方法中，方法中的参数都需要使用以下几个注解来修饰：
- PluginAttribute

  参数的类型需要能够使用`TypeConverter`从`String`类型转换的来。大部分Java内置的类型都可以。
- PluginElement

  表示一个复杂的对象，这个对象本身也有一些参数可以被配置。
- PluginConfiguration

  表示当前的`Configuration`对象，整个被传进来当做一个参数
- PluginNode

  Node整体。（Node这个概念不理解）
- PluginValue

  Node的值，或者名为value的属性的值

另外，注解中还需要添加上名字，并且与配置文件中的名字保持一致，这样才能把配置文件中传递的参数与方法签名中的参数匹配起来。
