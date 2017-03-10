## Java 基础

### 什么是Java？

**Java** 是一门面向对象编程语言，不仅吸收了 **C++** 语言的各种优点，还摒弃了 **C++** 里难以理解的多继承、指针等概念，因此 **Java** 语言具有功能强大和简单易用两个特征。**Java** 语言作为静态面向对象编程语言的代表，极好地实现了面向对象理论，允许程序员以优雅的思维方式进行复杂的编程。

**Java** 具有 **简单性**、**面向对象**、**分布式**、**健壮性**、**安全性**、**平台独立与可移植性**、**多线程**、**动态性等特点**。**Java** 可以编写**桌面应用程序**、**Web应用程序**、**分布式系统**和**嵌入式系统应用程序**等。

### Java 的开发环境

**Java Development Kit** (**JDK**) 称为 **Java 开发包** 或 **Java 开发工具**，是一个编写 Java 的 Applet 小程序和应用程序的程序开发环境。JDK 是整个 Java 的核心，包括了 **Java Runtime Envirnment** (**JRE**) 成为 **Java运行环境**，一些 Java 工具和 Java 的核心类库。不论什么 Java 应用服务器实质都是内置了某个版本的 JDK。主流的 JDK 是 Sun 公司发布的 JDK，除了 Sun 之外，还有很多公司和组织都开发了自己的 JDK，例如，IBM 公司开发的 JDK，BEA 公司的 Jrocket，还有 GNU 组织开发的 JDK。

另外，可以把 Java API 类库中的 Java SE API 子集和 Java 虚拟机这两部分统称为 **Java Runtime Environment** (**JRE**)，JRE 是支持 Java 程序运行的标准环境。
JRE 是个运行环境，JDK 是个开发环境。因此写Java程序的时候需要 JDK，而运行 Java 程序的时候就需要 JRE。而 JDK 里面已经包含了 JRE，因此只要安装了 JDK，就可以编辑 Java 程序，也可以正常运行 Java 程序。但由于 JDK 包含了许多与运行无关的内容，占用的空间较大，因此运行普通的 Java 程序无须安装 JDK，而只需要安装 JRE 即可。

### Java 的开发工具

当前比较流行的 **Integrated Development Environment** (**IDE**) 又称 **集成开发环境** 为：**Eclipse** 和 **IntelliJ IDEA**

- **Eclipse**：一个开放源代码的、基于 Java 的可扩展开发平台。
- **NetBeans**：开放源码的 Java 集成开发环境，适用于各种客户机和 Web 应用。
- **IntelliJ IDEA**：在代码自动提示、代码分析等方面的具有很好的功能。
- **MyEclipse**：由 Genuitec 公司开发的一款商业化软件，是应用比较广泛的 Java 应用程序集成开发环境。
- **EditPlus**：如果正确配置 Java 的编译器 "Javac" 以及解释器 "Java" 后，可直接使用 EditPlus 编译执行 Java 程序。

### Java 的 main 方法

在Java中，`main()` 方法是 **Java 应用程序的入口方法**，也就是说，程序在运行的时候，第一个执行的方法就是 `main()` 方法，这个方法和其他的方法有很大的不同，比如方法的名字必须是 `main`，方法必须是 `public static void` 类型的，方法必须接收一个字符串数组的参数等等。

根据 sun 的 Java 标准，Java 的 **main** 方法一般写作：

```
public static void main(String[] args) {
	...
}
```

首先举例一个叫做 `HelloWorld` 的类：

```
public class HelloWorld {
	public static void main(String[] args) {
		System.out.println("Hello World!");
	}
}
```

#### 关于 HelloWorld 类

`HelloWorld` 类中有 `main()` 方法，说明这是个 Java 应用程序，通过 JVM 直接启动运行的程序。
既然是类，Java 允许类不加 `public` 关键字约束，当然类的定义只能限制为 `public` 或者无限制关键字（默认的）。

#### 关于 main() 方法

这个 `main()` 方法的声明为：`public static void main(String args[])`。必须这么定义，这是 **Java 的规范**。
 
为什么要这么定义？

和JVM的运行有关系。当一个类中有 `main()` 方法，执行命令 “java 类名” 则会启动虚拟机执行该类中的 `main()` 方法。
 
由于 JVM 在运行这个 Java 应用程序的时候，首先会调用 `main()` 方法，调用时不实例化这个类的对象，而是通过类名直接调用因此需要是限制为 `public static`。
 
对于 Java 中的 `main()` 方法，JVM 有限制，**不能有返回值**，因此返回值类型为 **void**。

`main()` 方法中还有一个输入参数，类型为 `String[]`，这个也是 **Java 的规范**，`main()` 方法中必须有一个入参，类细必须 `String[]`，至于字符串数组的名字，这个是可以自己设定的，根据习惯，这个字符串数组的名字一般和 sun Java 规范范例中main 参数名保持一致，取名为 `args`。
 
因此，`main()` 方法定义必须是：`public static void main(String 字符串数组参数名[])`。

#### main() 方法可以 throw Exception

`main()` 方法中可以抛出异常，`main()` 方法上也可以声明抛出异常：

```
public class HelloWorld { 
	public static void main(String[] args) throws Exception { 
		...
		throw new Exception(""); 
	} 
}
```

运行结果为：

```
...
Exception in thread "main" java.lang.Exception:    
  at maintest.TestMain.main(HelloWorld.java:11) 
  at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method) 
  at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:39) 
  at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:25) 
  at java.lang.reflect.Method.invoke(Method.java:585) 
  at com.intellij.rt.execution.application.AppMain.main(AppMain.java:90) 

Process finished with exit code 1
```

#### main() 方法的 String[] args 参数的作用

`main()` 方法中字符串参数数组作用是接收命令行输入参数的，命令行的参数之间用空格隔开。

下面我们尝试在**控制台**输出这个参数：

```
public class HelloWorld { 
    public static void main(String args[]){ 
        System.out.println("打印main方法中的输入参数："); 
        for(int i = 0; i<args.length; i++){ 
            System.out.println(args[i]); 
        } 
    } 
}
```

在控制台使用 `javac` 和 `java` 命令：

```
D:\foo>javac HelloWorld.java 

D:\foo>java HelloWorld Hi There Java 
打印main方法中的输入参数：
Hi
There
Java
```

#### static 代码块的内容会在 main() 调用前执行

```
public class HelloWorld { 
	
	static { 
		System.out.println("Hello World!"); 
	} 
	
	public static void main(String args[]){ 
		System.exit(0); 
	} 
	
}
```

`HelloWorld`类中的 `main()` 方法只有一个作用：
程序开始运行，什么都不做而结束运行。但是我们依然能够看到控制台输出了 Hello World!

**因为 `static` 代码块的内容会在 `main()` 调用前执行。**

## 总结:
`main()` 方法作为一个特殊的规范，与普通的方法有很大区别，限制很多，理解其原理需要学习 **JVM** 相关知识。是 Java 中学习中大障碍。希望大家多加练习。

关于课上内容：`猜拳小游戏`，其实会有更多的写法，有很多的简化空间，大家可以尝试 **使用最少的代码**，在 **不降低可读性** 的情况下来完成同样的功能。快去试试吧！