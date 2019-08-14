
 ## 说烂的KVO原理

### 定义
  KVO 全称:Key-Value Observing，是苹果提供的一套事件通知机制。<br> 允许对象监听另一个对象特定属性的改变，并在改变时接收到事件。  一般继承自NSObject的对象都默认支持KVO。
  
  KVO可以监听单个属性的变化，也可以监听集合对象的变化。<br> 通过KVC的mutableArrayValueForKey:等方法获得代理对象，当代理对象的内部对象发生改变时，会回调KVO监听的方法。集合对象包含NSArray和NSSet。

### 原理
在使用KVO对一个对象A添加观察者模式的时候，系统会动态创建了一个A对象的子类NSKVONotifying_A，并为这个被观察的KeyPath重写了setter方法。此时的A对象的isa指针会指向这个新建的NSKVONotifying_A类中。当你调用set方法后，系统就会向已注册的观察者发送一条消息。当删除观察者模式时，又会将isa的指针修改回来

### 实现
#### 1、KVO动态创建的子类
```Objective-C
- (void)testKVOExample {
    // This is an example of a functional test case.

    // 创建类对象
    DC_KVOObject *dcObject = [[DC_KVOObject alloc] init];
    dcObject.name = @"登登";
    //打印isa和superclass
    [dcObject printObjctInfo:@"添加监听前"];
    [dcObject addObserver:self forKeyPath:@"name" options:NSKeyValueObservingOptionNew context:nil];
    
    dcObject.name = @"黄登登";
    //打印isa和superclass
    [dcObject printObjctInfo:@"添加监听后"];
    
    [dcObject removeObserver:self forKeyPath:@"name"];
    //打印isa和superclass
    [dcObject printObjctInfo:@"监听移除后"];
}

// 监听会掉
-(void)observeValueForKeyPath:(NSString *)keyPath ofObject:(id)object change:(NSDictionary<NSString *,id> *)change context:(void *)context{
    if ([keyPath isEqualToString:@"value"]) {
        NSLog(@"name is changed! new = %@",[change valueForKey:NSKeyValueChangeNewKey]);
    }
}

```
  
DC_KVOObject类中的printObjctInfo实现如下:

```Objective-C

#import <objc/runtime.h>

- (void)printObjctInfo:(NSString *)pre_info{
    NSLog(@"%@:isa %@ - supper class %@",pre_info,NSStringFromClass(object_getClass(self)),class_getSuperclass(object_getClass(self)));  
}

```
  
printObjctInfo中输出的结构是：

```Objective-C

2019-08-13 15:43:53.914074+0800 iOSTalks[56513:3132193] 添加监听前:isa DC_KVOObject - supper class NSObject
2019-08-13 15:43:55.488493+0800 iOSTalks[56513:3132193] name is changed! new = 黄登登
2019-08-13 15:43:58.441534+0800 iOSTalks[56513:3132193] 添加监听后:isa NSKVONotifying_DC_KVOObject - supper class DC_KVOObject  
2019-08-13 15:44:01.697840+0800 iOSTalks[56513:3132193] 监听移除后:isa DC_KVOObject - supper class NSObject

```
  
根据以上打印结果 不难看出：<br>
在注册完观察者模式之后，isa指向动态创建的子类NSKVONotifying_DC_KVOObject，在删除观察者模式之后又变回原来的DC_KVOObject。

#### 2、 重写子类的setter方法又是怎么回事呢？
KVO在子类中重写了被观察属性的setter方法，其实是利用了willChangeValueForKey:和didChangevlueForKey:这两个方法。<br>
在被观察属性发生改变之前，会调用willChangeValueForKey:，通知系统该 keyPath 的属性值即将变更；<br>
当改变发生后， 则会调用didChangeValueForKey: ，通知系统该 keyPath 的属性值已经变更；<br>
这两个方法最终都会被调用到observeValueForKeyPath:ofObject:change:context:方法中。

下图可以清楚的看出KVO调用栈的顺序：

![](https://github.com/doudoudie/iOSTalks/blob/master/iOSTalks/images/1565693247658.jpg)<br>

而重写子类中属性的setter方法是这样的：

```Objective-C
- (void)setName:(NSString *)newName {
    [self willChangeValueForKey:@"name"];
    [super setName:newName];
    [self didChangeValueForKey:@"name"];
}
```

#### 3、 手动调用KVO
KVO在属性发生改变时是自动被调用的。我们在一些特殊的需求下，需要手动来触发调用KVO，这又是咋样的呢？
```Objective-C
- (void)setName:(NSString *)name {
    if(![name isEqualToString:_name]){
        [self willChangeValueForKey:@"name"];
        _name = name;
        [self didChangeValueForKey:@"name"];
    }
}
```
如上，只有在name值发生改变的时候 才需要去重新调用KVO触发回调。 
这样的手动调用KVO还有一个前提：<br>
就是需要重写系统的类方法 automaticallyNotifiesObserversForKey 来判断需要手动调用的key值返回NO即可。
```Objective-C
+ (BOOL)automaticallyNotifiesObserversForKey:(NSString *)key{
    BOOL automatic = NO;
    if ([key isEqualToString:@"name"]) {
        automatic = NO;
    }else {
        automatic = [super automaticallyNotifiesObserversForKey:key];
    }
    return automatic;
}
```