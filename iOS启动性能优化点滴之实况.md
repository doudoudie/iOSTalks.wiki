### iOS启动性能优化点滴之实况

#### 项目现状. 
启动时间 长达6s之久 <br>
1、动态库多 <br>
2、功能相似的分类多 <br>
3、重复代码多 <br>
4、main后启动时间长 <br>

#### 着手优化的几个方面.  
1、合并功能相似的动态库 （移除不需要用到的动态库）<br>
2、完全移除不用的代码 （移除不需要用到的类）<br>
3、合并功能相似的分类 （合并功能类似的类和扩展（Category））<br>
4、相同的代码整合 <br>
5、整合applicationWillFinishLaunching之后的调用 <br>
6、优化rootViewController加载 <br>