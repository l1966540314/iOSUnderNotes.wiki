### 什么是runtime
运行时(中意)，C、c++、汇编实现的一套api(全称Application Programming Interface,即应用程序编程接口)，为OC(Objective C)提供运行时功能

`#import <objc/runtime.h>`

`objc_msgSend (id 消息接受者 , sel)`  发送消息 

`class_getInstanceSize([p class])` 获取对象开辟空间大小

![](https://github.com/l1966540314/iOSUnderNotes/blob/master/1.png?raw=true)
#### alloc、init到底做了什么
`alloc`实例化对象

`init`父类没做任何事情，主要用于用户自定义需求初始化参数，一种设计模式上的自由

![](https://github.com/l1966540314/iOSUnderNotes/blob/master/alloc%E6%B5%81%E7%A8%8B%E5%9B%BE.png?raw=true)
#### LLVM 优化
LLVM是构架编译器(compiler)的框架系统，以C++编写而成，用于优化以任意程序语言编写的程序的编译时间(compile-time)、链接时间(link-time)、运行时间(run-time)以及空闲时间(idle-time)，对开发者保持开放，并兼容已有脚本。

xcode 有运行优化设置
### 分析问题查找
苹果API、[开源源码](https://opensource.apple.com/tarballs/)`https://opensource.apple.com/tarballs/`、文档`https://opensource.apple.com/`

看汇编，Debug->Debug Workflow->Always Show Disassembly

![](https://github.com/l1966540314/iOSUnderNotes/blob/master/191227Preview.jpg?raw=true)

### 调试流程
![打开汇编调试](https://github.com/l1966540314/iOSUnderNotes/blob/master/191228%E6%89%93%E5%BC%80debug.png?raw=true)
![打开value显示](https://github.com/l1966540314/iOSUnderNotes/blob/master/191228%E6%98%BE%E7%A4%BAvalue%E4%BF%A1%E6%81%AF.png?raw=true)
`register read`读取寄存器

`register read r11`读取某个寄存器

`po 0x000000010561b690`读地址对象

`p 0x12`读地址

`x 0x152448950`看结构