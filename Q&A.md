## Q:物理系统对穿模的抗性怎么样
A:**我觉得穿模主要分为两个问题**,一个是collider没有包住skin,一个是collider运动过快导致没有检测到.  
**第一个问题**我的解决方案是,可以在editor模式下Generate全身的Collider,然后慢慢调节,自动生成的collider是按照大致的比例计算的,并不意味着十分精确.所以手动调整下是个不错的选择.   

**第二个问题**实际上是个迭代的问题(笑),通常来讲,迭代次数越高,物理系统就不会让你失望,这是迭代48次的场景(相当等于24m/s):
![](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/QA1.gif)

***

## Q:为什么我的布料一直在抖动?(比如裙子各种飞,头发震颤)?
A:建议依次检查以下几个方面:  
**是否有有约束在碰撞体的范围内**:常见于裙子这种有需要约束围一圈的情况,目前经常出现的情况有盆骨附近的collider过大导致挤压了skirt的collider,有的话请关闭ADBSetting的isLoop或者把collider移下面去或者调小一点.     
**Lazy或Freeze是否超过0.5**,这两个值超过0.5会出现震颤的现象.  
**骨骼命名是否符合规范**:如果存在间断的命名(比如一长串hair里面夹杂了一个叫做gameobject的父级),则会导致不可预见的错误.  
**尝试提高一点重力,降低一点风力/空气阻力影响**:过于高的风力与空气阻力数值会导致一些奇怪的问题.  

***

## Q为什么我的Collider无效?  
A:参考[ColiderChoice规则](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/%5B%E8%BF%9B%E9%98%B6%5DADBSetting%E4%BB%8B%E7%BB%8D#colliderchoice)与[collider导入注意事项](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/ADBEditorCollider%E4%BB%8B%E7%BB%8D#%E4%BD%BF%E7%94%A8%E4%BA%8B%E9%A1%B9),如果你不小心把isopen关了或者父物体关了,则同样会不起作用(即便你在游戏当中会打开)  

***

## Q:文件包里的miku可以用吗?
A:模型一作是DigitrevX大佬,我是二作,经过大佬同意,可以在非商业的模式下使用该模型,商业需求请上D站联系DigitrevX大佬,我这里只需要认可MIT协议.  

## Q为什么我的裙子/头发会消失?
A:存在两个及其接近的点导致出现及其小的weight,尝试关闭ADBSetting中的[IsComputeQuanlityByArea选项](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/%5B%E8%BF%9B%E9%98%B6%5DADBSetting%E4%BB%8B%E7%BB%8D#iscomputequantitybyarea)  
如果仍然存在请发issue.   

***

## Q:性能方面具体怎么样?
A: 说出来你们可能不大相信,在jobs+brust这件事上我成功做到了**15倍的优化**   
测试用例可以在项目的场景中找到,这里采用hair模型迭代64次.相当等于16个同样的hair迭代4次.     
这是在主线程强制完成所有计算的运行截图(约75帧/s,计算用时15ms)   
![](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/30.2.png)  
`具体怎么强制的呢?在DataPakage类有调试用的代码哦 `  

这是在jobs完成所有计算的效率(约**1000帧/s**,计算耗时1ms,几乎忽略不计)  
![](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/30.1.png)  

并且理论上**CPU核心越多,带来的优化也就越高.**
