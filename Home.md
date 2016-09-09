
# 为何objc_msgSend必须用汇编实现
******http://tutuge.me/2016/06/19/translation-why-objcmsgsend-must-be-written-in-assembly/******
``````oc中调用一个对象的实例方法就是向该对象发送消息。
在编译阶段都会转化为一次对objc_msgSend的调用，调用的参数不仅有原消息的所有参数，还有接受者receiver和对影的方法selector
例如
[receiver message:foo beforeDate:bar];
编译为
objc_msgSend(receiver, @selector(message:beforeDate:), foo, bar);
objc_msgSend函数本质传入一个receiver和方法selector,它就会按照步骤执行：
1. 获取receiver的类class
2. 在class的方法列表method table里查找对影的selector的实现方法，
3. 找到的话就调用，返回
4. 找不到就在其父类中找，重复前面的步骤 （知道没有父类位置）
