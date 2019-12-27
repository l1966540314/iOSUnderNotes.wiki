### 什么是runtime
运行时(中意)，C、c++、汇编实现的一套api(全称Application Programming Interface,即应用程序编程接口)，为OC(Objective C)提供运行时功能

objc_msgSend (id 消息接受者 , sel) ---  发送消息 --
#### alloc、init到底做了什么
`alloc`实例化对象

`init`父类没做任何事情，主要用于用户自定义需求初始化参数，一种设计模式上的自由

### 分析问题查找
苹果API、[开源源码](https://opensource.apple.com/tarballs/)`https://opensource.apple.com/tarballs/`、文档`https://opensource.apple.com/`

看汇编，Debug->Debug Workflow->Always Show Disassembly