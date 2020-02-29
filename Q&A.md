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

## Q有没有比较适合从参数范围建议事项?
A:虽然身为作者,但是调节参数对于我仍然是一件很头疼的事情,这里我简单介绍一下关于各个属性的一些个人见解.  
Friction:没什么用,之后添加plane碰撞体之后对于拯救point在平面上由于没有摩擦力停不下来的问题.  
windScale:mmd没什么用,个人游戏适合拉出一个随机的风力.  
Gravityscale:建议保持在1,如果始终都调节不好,或者需要快速的复位效果可以适当的增加一些,海飞丝可以适当减少.  
AirResistance:**划重点,跟随Fixed点所导致的阻力,头发乱飞请戳这里**,作用是向着Fixed移动的相反方向添加一个惯性,由于最终的计算结果会受到质量的影响,所以像是1之类的值往往会导致头发乱飞,而裙子纹丝不动的情况,这个值建议是在0.3或者0.4之间,并且单调递减.  
Mass:海飞丝专用参数,需要怠速请看我,值得一提的是这个值会受到迭代次数的影响(正相关),建议值在1.0或0.95f,0.9f就可以让你的头发彻底失去活力.  
Lazy:**划重点,跟随上一个点所导致的阻力,头发扭的像是克苏鲁一样的罪魁祸首**,作用向着parent移动的相反方向添加一个惯性,由于某种莫名其妙的bug(我至今都没找到),这个值会在超过0.5的时候导致头发不断扭动,这个值除非你有特殊需求(比如要求裙子持续抖动),请保持在0-0.5范围以内.   
Freeze:让布料看上去更加的坚硬一些,建议的推荐范围为0-0.1f,注意,过高会导致以极高的频率(每帧)抖动,看上去很不正常.  

ConsirantScale:划重点,**约束杆件的调节专属**,杆件再骨骼布料中就好比架子在风筝中的表现一样,不同的架子会有不同的效果.你可以设置让他弯曲很容易,但是拉伸非常难,没有特殊需求建议保持为1,在一些特殊的场合(比如由于下落而导致裙子上翻)可以设置成0.5-0.1避免裙子翻不回来(另外一个更好的解决方案是套一个collider),或者在保持头发拉伸的时候设置成0.05f允许头发向内弯曲同时带有一定的刚性,这些都需要事先脑补一下效果再考虑是否要调节,真实运行也基本上与其保持差不多.  

Constraint Force:不同杆件的基础值,很少(几乎不)用到  

Iscompute XXX:同上,脑补一风筝,看看是否结构稳固.   
虽然这样很繁琐,但是还是列一下,常见的组合有(1,4)(头发),(1,6)(头发),(1,2,3)(naizi),(1,2,4,5)(裙子),(1,3)裙子,(2,3)裙子,(1)(完全受重力的头发),(4)(完全受重力的裙子).数字对应相应选项.  
值得一提的是,只有打开的约束才能计算collider,如果你又想算collider又不想要约束,请参考上面将scale置零.   

IsLoopPoint:断开首尾相连部分的Constraint,强迫症杀手,某些极端情况(一直有collider与布料冲突)可以考虑选择一下.  
IsCompute Virtual:见说明,没啥好说的,值得一提的是生成的新的constraint并不能发生碰撞.   
Gravity不讲,By Area不讲,这两个选项都不建议管.  
ColliderChoice:划重点,参考说明里的ColliderCHoice规则,在一些只有单独一种constraint需要某个collider的时候回有奇效.  

 
  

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
