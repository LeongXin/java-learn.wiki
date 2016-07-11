# jvm
#### 常见的jvm有以下几种：
* Sun HotSpot
* BEA Jrockit
* IBM J9
* Dalvik(Android)
其中以HotSpot应用最广泛，目前sun jdk的最新版本已经到了8。

#### Java运行时内存区:
![](http://mmbiz.qpic.cn/mmbiz/bLmy0N4HIaejOfLLTiaCv5Lf4icRIDMyKvCiaChKYX4r23K1sF8hfXAbsK5W5Jj1dricMVrTJ7RhxcezwXdKOZ2g4A/640?wx_fmt=jpeg&tp=webp&wxfrom=5&wx_lazy=1)

线程私有：
1. 程序计数器
当前线程所执行的字节码的行号指示器
2. Java虚拟机栈
Java方法执行的内存模型，每个方法被执行时都会创建一个栈帧，存储局部变量表、操作栈、动态链接、方法出口等信息。
每个线程都有自己独立的栈空间
线程栈只存基本类型和对象地址
方法中局部变量在线程空间中
3. 本地方法栈
Native方法服务。在HotSpot虚拟机中和Java虚拟机栈合二为一。

线程共享的如下：
1. Java堆
存放对象实例，几乎所有的对象实例以及其属性都在这里分配内存。
2. 方法区
存储已经被虚拟机加载的类信息、常量、静态变量、JIT编译后的代码等数据。
3. 运行时常量池
方法区的一部分。用于存放编译期生成的各种字面量和符号引用。
4. 直接内存
NIO、Native函数直接分配的堆外内存。DirectBuffer引用也会使用此部分内存。