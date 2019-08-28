
### 说烂的KVC系列之进阶   

#### KVC的集合运算符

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

3、数组/集体操作符：跟对象操作符很相似，只不过是在NSArray和NSSet所组成的集合中工作的。   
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

#### KVC操作字典



#### KVC异常处理

####  