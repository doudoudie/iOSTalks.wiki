
## KVO系列之进阶

### 一、KVO观察属性依赖


 keyPathsForValuesAffectingValueForKey


### 二、KVC为什么会触发KVO?

这个就要联系kVO和KVC两方面说说他们的原理： <br>

kVO的实现原理<br>
kVC的实现原理<br>

其中，KVO原理中一条非常重要的线索就是：KVO对被观察的KeyPath重写了其Setter方法。 而KVC原理中赋值方法的实现就是在搜索keyPath的Setter方法。换言之： KVC很好的支持了KVO的实现。

### 三、容器对象的监听

 1、使用 mutableArrayValueForKey:

  [[self.selectedsArr mutableArrayValueForKey:@"selecteds"] addObject:]];

 2、 遵从属性的 KVC 规则，实现对应操作的方法。


### 四、属性关联的监听
