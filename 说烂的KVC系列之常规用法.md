
### 说烂的KVC

### 定义
KVC 全称Key-Value Coding(键值编码)，提供了一种间接访问其属性方法或成员变量的机制，可以通过字符串来访问对应的属性方法或成员变量。
 
常见的API有:

- (void)setValue:(nullable id)value forKey:(NSString *)key;
- (void)setValue:(nullable id)value forKeyPath:(NSString *)keyPath;
- (nullable id)valueForKey:(NSString *)key;
- (nullable id)valueForKeyPath:(NSString *)keyPath;

### 用法

#### 1、forKey的用法

定义一个通过KVC访问对象的代码如下:

```Objective-C

@interface DC_KVCObject : NSObject

- (instancetype)initDC_KVCObjectWith:(NSString *)name title:(NSString *)title;
@property (nonatomic,strong) NSString *name;
@property (nonatomic,strong,readonly) NSString *title;

@end

```

```Objective-C
#import "DC_KVCObject.h"

@interface DC_KVCObject ()
@property (nonatomic,strong) NSString *dept;
@end

@implementation DC_KVCObject

- (instancetype)initDC_KVCObjectWith:(NSString *)name title:(NSString *)title
{
    self = [super init];
    if (self) {
        _name = name;
        _title = title;
    }
    
    return self;
}

@end

```

通过KVC来对DC_KVCObject的实例对象中的属性或成员变量来进行访问

```Objective-C

- (void)testKVCExample {
    // This is an example of a functional test case.
    DC_KVCObject *dcObject = [[DC_KVCObject alloc] initDC_KVCObjectWith:@"登登" title:@"iOS 开发"];
    // 属性值的存取
    [dcObject setValue:@"iOS开发Leader" forKey:@"title"];
    NSString *title = [dcObject valueForKey:@"title"];
    NSLog(@"%@",title);
    //私有熟悉的存取
    [dcObject setValue:@"开发部" forKey:@"dept"];
    NSString *dept = [dcObject valueForKey:@"dept"];
    NSLog(@"%@",dept);
}

```

NSLog打印出的结果如下：

```Objective-C

2019-08-14 15:46:46.692549+0800 iOSTalks[4382:189652] iOS开发Leader
2019-08-14 15:46:48.861635+0800 iOSTalks[4382:189652] 开发部

```

结论： 不管是成员变量还是readonly修饰的属性 都可以使用KVC进行访问 (ps:私有属性也可以访问 自己可以尝试下)。

#### 2、forKeyPath的用法

基于之前定义的KVC访问的DC_KVCObject的实例对象 通过KeyPath的方式访问如下：

```Objective-C

- (void)testKVCForKeyPathExample {
    // This is an example of a functional test case.
    self.dcObject = [[DC_KVCObject alloc] initDC_KVCObjectWith:@"登登" title:@"iOS 开发"];
    // 属性值的存取
    [self.dcObject setValue:@"iOS开发Leader_" forKeyPath:@"title"];
    NSLog(@"属性值：%@",self.dcObject.title);
    NSString *title_ = [self.dcObject valueForKeyPath:@"title"];
    NSLog(@"valueForKeyPath:%@",title_);
    
    [self setValue:@"iOS开发Leader" forKeyPath:@"dcObject.title"];
    NSLog(@"属性值：%@",self.dcObject.title);
    NSString *title = [self valueForKeyPath:@"dcObject.title"];
    NSLog(@"valueForKeyPath:%@",title);
    //私有熟悉的存取
    [self setValue:@"开发部" forKeyPath:@"dcObject.dept"];
    NSString *dept = [self valueForKeyPath:@"dcObject.dept"];
    NSLog(@"%@",dept);
}

```

NSLog打印出的结果如下：

```Objective-C

2019-08-14 16:16:21.062991+0800 iOSTalks[4779:206490] 属性值：iOS开发Leader_
2019-08-14 16:16:21.933956+0800 iOSTalks[4779:206490] valueForKeyPath:iOS开发Leader_
2019-08-14 16:16:22.731505+0800 iOSTalks[4779:206490] 属性值：iOS开发Leader
2019-08-14 16:16:23.710111+0800 iOSTalks[4779:206490] valueForKeyPath:iOS开发Leader
2019-08-14 16:16:25.582771+0800 iOSTalks[4779:206490] 开发部

```

结论： 两者的效果是一样的。在用法上KeyPath,除了对当前对象的属性进行访问外，还可以通过“.”运算符逐层访问对象属性。

### 原理

#### 1、KVC赋值的实现
  KVC在调用setValue:forKey:的方法时，看下他的执行查找的步骤：

  ![](https://github.com/doudoudie/iOSTalks/blob/master/iOSTalks/images/kvc_setValue.png)

  首先:setValue:forKey:会先去查找setKey:方法(),如果有就执行方法调用;如果没有再去查找_setKey:方法.<br>

  其次:如果没有找到_setKey:方法,就去查看accessInstanceVariablesDirectly方法的返回值。<br>
  这个方法的意思是: 是否允许直接进入对象的成员变量? ,如果返回YES,就按照_key,_isKey,key,isKey的顺序查找成员变量,<br>
  如果找到就直接给变量赋值;如果没找到就抛出异常NSUnknownKeyException.<br>

  如果accessInstanceVariablesDirectly方法直接返回NO(默认返回YES),就直接抛出异常NSUnknownKeyException.

为了验证上述步骤：在DC_KVCObject的类中注释调dept属性 改写dept为成员变量 重写了下setKey方法,

```Objective-C

@interface DC_KVCObject ()
{
    NSString *_dept;
   //NSString *_isDept;
   //NSString *dept;
   //NSString *isDept;
   NSString *isSex;
}

//@property (nonatomic,strong) NSString *dept;

@end

- (void)setDept:(NSString *)dept {
    _dept = dept;
    NSLog(@"setDept被调用");
}

- (void)_setDept:(NSString *)dept {
    NSLog(@"_setDept被调用");
}

```

调用了 dcObject对象的setValue:方法之后 控制台打印：

```Objective-C

2019-08-14 20:13:23.921595+0800 iOSTalks[18364:344736] setDept被调用

```

当我们真的把setDept:(NSString *)dept方法注释调 控制台打印就变成：

```Objective-C

2019-08-14 20:13:23.921595+0800 iOSTalks[18364:344736] _setDept被调用

```

当我们真的连 _setDept:(NSString *)dept方法都注释调 就会调用到系统方法的如下方法 

```Objective-C

+ (BOOL)accessInstanceVariablesDirectly {
    // Make sure KVC doesn't use instance variables.
    return YES;
}

```

这个时候使用默认的返回结果YES， 我们再来看下对象上成员变量的值有什么改变.? 通过下图发现成员变量确实是被赋值了

 ![](https://github.com/doudoudie/iOSTalks/blob/master/iOSTalks/images/kvc_setValue3.png)

如果重写系统accessInstanceVariablesDirectly方法 返回NO 就回看到完成不一样的结果：真的直接报错了 

![](https://github.com/doudoudie/iOSTalks/blob/master/iOSTalks/images/kvc_setValue5.png)

#### 2、KVC取值的实现

KVC在调用取值的方法时,方法查找的执行步骤同赋值如出一辙, 见下图：

![](https://github.com/doudoudie/iOSTalks/blob/master/iOSTalks/images/kvc_valuefor.png)

具体的验证代码见[iOSTalks](https://github.com/doudoudie/iOSTalks/tree/master/iOSTalks)工程

### KVC性能

据上KVC的实现原理，我们可以看出KVC的性能并不如直接访问属性快，虽然这个性能消耗是微乎其微的。所以在使用KVC的时候，建议最好不要手动设置属性的setter、getter，这样会导致搜索步骤变长。

### 参考

https://www.jianshu.com/p/351fde2a7cc9

<br>
<br>
