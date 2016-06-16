概述

服务器端编程经常需要构造高性能的IO模型，常见的IO模型有四种：

1. 同步阻塞IO（Blocking IO）：即传统的IO模型。
1. 同步非阻塞IO（Non-blocking IO）：默认创建的socket都是阻塞的，非阻塞IO要求socket被设置为NONBLOCK。注意这里所说的NIO并非Java的NIO（New IO）库。
1. IO多路复用（IO Multiplexing）：即经典的Reactor设计模式，有时也称为异步阻塞IO，Java中的Selector和Linux中的epoll都是这种模型。
1. 异步IO（Asynchronous IO）：即经典的Proactor设计模式，也称为异步非阻塞IO。

同步和异步的概念描述的是用户线程与内核的交互方式：同步是指用户线程发起IO请求后需要等待或者轮询内核IO操作完成后才能继续执行；而异步是指用户线程发起IO请求后仍继续执行，当内核IO操作完成后会通知用户线程，或者调用用户线程注册的回调函数。
阻塞和非阻塞的概念描述的是用户线程调用内核IO操作的方式：阻塞是指IO操作需要彻底完成后才返回到用户空间；而非阻塞是指IO操作被调用后立即返回给用户一个状态值，无需等到IO操作彻底完成。

Reactor设计模式

场景一：公交车在路途上，有人上车有人下车，但是乘客总是希望能够在客车上得到休息。
公交车做法：每一个站，司机或售票员询问：“**站到了，有下车的没有？”，为了确保乘客都能在自己的目的地下车（假设乘客都在睡觉），司机或售票员需要对每一个乘客询问是否下车。

场景二：火车卧铺车厢，有人上车有人下车，但是乘客总是希望能够在客车上得到休息。
火车做法：火车卧铺车厢是乘客访问的主体（Reactor），乘客上车后，到售票员（acceptor）处登记，之后乘客便可以休息睡觉去了，当到达乘客所要到达的目的地后，售票员将其唤醒即可。

线程模型
![](http://note.youdao.com/yws/public/resource/24a8bb9631d607c958ab0367b1250f42/BCB275CFC0DD4EA5AB7FDD965434A28F)

实践：
基于NIO编写网络echo程序，这里用到Reactor模型：
类图：
![](http://note.youdao.com/yws/public/resource/24a8bb9631d607c958ab0367b1250f42/F417D9739B8A49AFBC6DB360A02E73A1)

职责说明：

Reactor:响应读写事件，readWorker监听Selector

Handle:处理内容，解析协议，进行逻辑处理

Acceptor:监听绑定端口，注册accept事件到selector,建立连接

Connnection:读取socket内容，注册read、write事件到selector


流程：
建连

![](http://note.youdao.com/yws/public/resource/24a8bb9631d607c958ab0367b1250f42/D1A8849D6E6D4273A26A13223997BB2D)

响应读

![](http://note.youdao.com/yws/public/resource/24a8bb9631d607c958ab0367b1250f42/1C0C247718C54E5BA7BDC6669D224DB7)

处理写

![](http://note.youdao.com/yws/public/resource/24a8bb9631d607c958ab0367b1250f42/C85488AAEEEB4E1D89BB04234A83F50A)

==【完】==

若有收获，感谢+star