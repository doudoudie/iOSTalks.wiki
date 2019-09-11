
### 说烂的KVC系列之进阶   

#### 一、KVC的集合操作符

KVC中的集合运算符有以下三类：

1、简单集合运算符：@avg、@sum、@max、@min、@count (ps:只能用在集合对象中，对象属性必须为数字类型)
```
    Person *p1 = [[Person alloc] initWithName:@"登登2号" age:10];
    Person *p2 = [[Person alloc] initWithName:@"登登1号" age:15];
    Person *p3 = [[Person alloc] initWithName:@"登登5号" age:20];
    Person *p4 = [[Person alloc] initWithName:@"登登2号" age:30];
    Person *p5 = [[Person alloc] initWithName:@"登登3号" age:50];
    
    NSArray *tmpAry = @[p1,p2,p3,p4,p5];
    
    // 简单集合运算符
    NSInteger avg = [[tmpAry valueForKeyPath:@"@avg.age"] integerValue];
    NSLog(@"avg - %ld",avg);
    NSInteger sum = [[tmpAry valueForKeyPath:@"@sum.age"] integerValue];
    NSLog(@"sum - %ld",sum);
    NSInteger max = [[tmpAry valueForKeyPath:@"@max.age"] integerValue];
    NSLog(@"max - %ld",max);
    NSInteger min = [[tmpAry valueForKeyPath:@"@min.age"] integerValue];
    NSLog(@"min - %ld",min);
    
    // count：取数组中元素的个数，下面 3 种写法等价
    NSInteger count = [[tmpAry valueForKeyPath:@"@count.age"] integerValue];
    NSLog(@"count.age %ld",count);
    NSInteger count1 = [[tmpAry valueForKeyPath:@"@count"] integerValue];
    NSLog(@"count %ld",count1);
    //NSInteger count2 = perArray.count;

    输出结果：
 
   2019-08-28 15:19:20.777868+0800 iOSTalks[33074:896644] avg - 26
   2019-08-28 15:19:20.778039+0800 iOSTalks[33074:896644] sum - 125
   2019-08-28 15:19:20.778143+0800 iOSTalks[33074:896644] max - 50
   2019-08-28 15:19:20.778231+0800 iOSTalks[33074:896644] min - 10
   2019-08-28 15:19:20.778325+0800 iOSTalks[33074:896644] count.age 5
   2019-08-28 15:19:20.778418+0800 iOSTalks[33074:896644] count 5

```

如果在集合对象中操作的属性，本来就是NSNumber类型，则可以像下面这样，直接用self代表值自身。

2、对象操作符：  
   @unionOfObjects：返回指定属性的值的数组，不去重   
   @distinctUnionOfObjects：返回指定属性去重后的值的数组  
  
```
    NSArray<NSString *> *nameArray = [tmpAry valueForKeyPath:@"@unionOfObjects.name"];
    NSLog(@"unionOfObjects.name %@",nameArray);
    NSArray<NSString *> *nameArray2 = [tmpAry valueForKeyPath:@"@distinctUnionOfObjects.name"];
    NSLog(@"distinctUnionOfObjects.name %@",nameArray2);

   输出的结果：去重的结果是被排序过的 (ps:应该是为了方便去重，先排的序)

   Printing description of nameArray:
   <__NSArrayM 0x600002f887b0>(
     登登2号,
     登登1号,
     登登5号,
     登登2号,
     登登3号
    )

   Printing description of nameArray2:
   <__NSArrayI 0x600002f88a80>(
      登登1号,
      登登2号,
      登登3号,
      登登5号
   )

```

3、数组操作符：跟对象操作符很相似，只不过是在NSArray和NSSet所组成的集合中工作的。   
   @unionOfArrays：返回一个数组，值由各个子数组的元素组成，不去重   
   @distinctUnionOfArrays：返回一个数组，值由各个子数组的元素组成，去重    

```
    Person *p_1 = [[Person alloc] initWithName:@"DD2号" age:18];
    Person *p_2 = [[Person alloc] initWithName:@"DD1号" age:28];
    Person *p_3 = [[Person alloc] initWithName:@"DD5号" age:38];
    Person *p_4 = [[Person alloc] initWithName:@"DD2号" age:58];
    Person *p_5 = [[Person alloc] initWithName:@"DD3号" age:68];
    
    NSArray *tmpAry2 = @[p_1,p_2,p_3,p_4,p_5];
    
    NSArray *ary_1 = [@[tmpAry,tmpAry2] valueForKeyPath:@"@unionOfArrays.name"];
    NSLog(@"unionOfArrays.name %@",ary_1);
    NSArray *ary_2 = [@[tmpAry,tmpAry2] valueForKeyPath:@"@distinctUnionOfArrays.name"];
    NSLog(@"distinctUnionOfArrays.name %@",ary_2);

   打印的结果：

   Printing description of ary_1:
   <__NSArrayM 0x600003740cf0>(
     登登2号,
     登登1号,
     登登5号,
     登登2号,
     登登3号,
     DD2号,
     DD1号,
     DD5号,
     DD2号,
     DD3号
   )

   Printing description of ary_2:
   <__NSArrayI 0x600001a30d70>(
     登登3号,
     DD5号,
     登登5号,
     DD1号,
     DD2号,
     DD3号,
     登登1号,
     登登2号
   )

```

    验证@distinctUnionOfSets返回一个包含着NSSet对象的NSSet 莫名的报错。 隔天心情好了，再试下。

#### 二、KVC-字典与对象的转换

使用 - (void)setValuesForKeysWithDictionary:(NSDictionary*)keyedValues;这样的方法批量赋值    
使用 - (NSDictionary<NSString *, id> *)dictionaryWithValuesForKeys:(NSArray<NSString *> *)keys;这样的方法，给一个keys数组，返回一个包含key和value的字典
     
定义一个Book这样的model对象，为了实现对嵌套JSON的处理，我们需要重写 -(void)setValue:(id)value forKey:(NSString *)key 方法。为了解决对象属性和JSONkey不一致导致crash的问题，必须实现 -(void)setValue:(id)value forUndefinedKey:(NSString *)key方法和 - (id)valueForUndefinedKey:(NSString *)key 。 如下：
```
#import "Book.h"

@interface Book ()
@property (nonatomic,copy) NSString *bookId;
@property (nonatomic,copy) NSString *bookName;
@property (nonatomic,strong) Author *author;

@property (nonatomic,strong) NSMutableArray<NSString *> *chapters;

@end

@implementation Book

- (void)setValue:(id)value forKey:(NSString *)key {
    
    if([key isEqualToString:@"author"]){
        if(_author) {
            [_author setValuesForKeysWithDictionary:value];
        }else {
            _author = [[Author alloc] init];
            [_author setValuesForKeysWithDictionary:value];
        }
    }else {
        [super setValue:value forKey:key];
    }
    
    if([key isEqualToString:@"id"]){
        key = @"bookId";
        [super setValue:value forKey:key];
    }
    
}

// 异常错误处理
- (void)setValue:(id)value forUndefinedKey:(NSString *)key {
    
}

- (id)valueForKey:(NSString *)key {
    if([key isEqualToString:@"author"]) {
        return @{@"name":_author.name};
    }
    return [super valueForKey:key];
}

// 异常错误处理
- (id)valueForUndefinedKey:(NSString *)key {
    return nil;
}

@end
```

实现字典与对象转换的过程：

```
NSDictionary *dictionary = @{@"bookId":@"1001",@"bookName":@"iOSBook",@"author":@{@"name":@"dengdeng"}};
Book *book = [[Book alloc] init];
[book setValuesForKeysWithDictionary:dictionary];
    
NSLog(@"编号：%@, 书名：%@ ,作者：%@",[book valueForKey:@"bookId"],[book valueForKey:@"bookName"],[book valueForKeyPath:@"author.name"]);
[book setValue:@"PythonBook" forKey:@"bookName"];
    
NSDictionary *dict = [book dictionaryWithValuesForKeys:@[@"bookId",@"bookName",@"author"]];
 NSLog(@"dictionaryWithValuesForKeys: %@",dict);

观察打印结果正是我们希望的：

2019-08-28 19:03:57.079664+0800 iOSTalks[37947:1071900] 编号：1001, 书名：iOSBook ,作者：dengdeng
2019-08-28 19:04:00.959869+0800 iOSTalks[37947:1071900] dictionaryWithValuesForKeys: {
    author =     {
        name = dengdeng;
    };
    bookId = 1001;
    bookName = PythonBook;
}

```

#### 三、KVC集合属性操作

```

有序集合对应方法如下：
 
-countOf<Key>//必须实现，对应于NSArray的基本方法count:2  -objectIn<Key>AtIndex:
 
-<key>AtIndexes://这两个必须实现一个，对应于 NSArray 的方法 objectAtIndex: 和 objectsAtIndexes:
 
-get<Key>:range://不是必须实现的，但实现后可以提高性能，其对应于 NSArray 方法 getObjects:range:
 
-insertObject:in<Key>AtIndex:
 
-insert<Key>:atIndexes://两个必须实现一个，类似于 NSMutableArray 的方法 insertObject:atIndex: 和 insertObjects:atIndexes:
 
-removeObjectFrom<Key>AtIndex:
 
-remove<Key>AtIndexes://两个必须实现一个，类似于 NSMutableArray 的方法 removeObjectAtIndex: 和 removeObjectsAtIndexes:
 
-replaceObjectIn<Key>AtIndex:withObject:
 
-replace<Key>AtIndexes:with<Key>:


无序集合对应方法如下：
 
-countOf<Key>//必须实现，对应于NSArray的基本方法count:
 
-objectIn<Key>AtIndex:
 
-<key>AtIndexes://这两个必须实现一个，对应于 NSArray 的方法 objectAtIndex: 和 objectsAtIndexes:
 
-get<Key>:range://不是必须实现的，但实现后可以提高性能，其对应于 NSArray 方法 getObjects:range:
 
-insertObject:in<Key>AtIndex:
 
-insert<Key>:atIndexes://两个必须实现一个，类似于 NSMutableArray 的方法 insertObject:atIndex: 和 insertObjects:atIndexes:
 
-removeObjectFrom<Key>AtIndex:
 
-remove<Key>AtIndexes://两个必须实现一个，类似于 NSMutableArray 的方法 removeObjectAtIndex: 和 removeObjectsAtIndexes:
 
-replaceObjectIn<Key>AtIndex:withObject:
 
-replace<Key>AtIndexes:with<Key>:

这些方法都是系统自动生成的，只要定义好他并实现就好了。

-(id)objectInChaptersAtIndex:(NSUInteger)index {
    return [self.chapters objectAtIndex:index];
}

-(NSUInteger)countOfChapters {
    return self.chapters.count;
}

- (void)addChaptersObject:(NSString *)object {
    [[self mutableArrayValueForKey:@"chapters"] addObject:object];
}

要用的时候直接这样调用就好了。

[book addChaptersObject:@"五"];
NSLog(@"%@",[book objectInChaptersAtIndex:0]);

```

至于为什么要这样做？为什么不直接向外暴露一个属性就完事 我想至少有2各方面的原因：<br>
1、分装性，方便了被调用且操作明了。   
2、安全性，别人就不可以直接操作属性。


#### 四、KVC键值验证和异常处理以及安全性检查

1、 属性验证
    在调用 KVC 前可以先进行验证 key（keyPath） 和 value 的正确性，验证通过下面两个方法进行。验证方法默认实现返回 YES，可以通过重写对应的方法修改验证逻辑。
    ps：验证方法需要我们手动调用，并不会在进行 KVC 的过程中自动调用。
```
Book *book = [[Book alloc] init];
NSError *error;
NSString *name = @"SwiftBook";
if (![book validateValue:&name forKey:@"name" error:&error]) {
    NSLog(@"%@", error);
}
```

KVC还支持对单独属性做验证，可以通过定义validate<Key>:error:格式的方法，并在方法内部实现验证代码。这样写的好处就是可以自己写验证逻辑判断。

2、KVC取值或赋值时，当未查找到对应的key或者keyPath，则会调用对应的异常方法。   
异常方法的默认实现，在异常发生时会抛出一个NSUndefinedKeyException的异常，并且应用程序Crash。   
在上面字典与对象的转换过程中，当字典的key多于对象属性时，就狠狠遇到Crash问题。 

我们可以重写下面两个方法，根据具体业务合理的处理KVC导致的异常：

在取值时，没有对应的key：
```
- (nullable id)valueForUndefinedKey:(NSString *)key;
```
在赋值时，没有对应的key：
```
- (void)setValue:(nullable id)value forUndefinedKey:(NSString *)key;
```
当通过 KVC 给某个非对象的属性赋值为 nil 时，例如使用 setValue:forkey 给 int 或 float 类型属性赋为 nil 时，会抛出 NSInvalidArgumentException 的异常并崩溃。

我们可以重写下面的方法，进行处理：
```
- (void)setNilValueForKey:(NSString *)key;
```

3、KVC存在一个问题在于，因为传入的key或keyPath是一个字符串，这样很容易写错或者属性自身修改后字符串忘记修改，这样会导致Crash。

可以利用iOS的反射机制来规避这个问题，通过@selector()获取到方法的SEL，然后通过NSStringFromSelector()将SEL反射为字符串。这样在@selector()中传入方法名的过程中，编译器会有合法性检查，如果方法不存在或未实现会报黄色警告。   

这样唯一的麻烦是需要提前定义好@selector()中要传入的方法名，不然会被检查出未定义。但好处就是安全。

```
[self valueForKey:NSStringFromSelector(@selector(getBookName))];
```
