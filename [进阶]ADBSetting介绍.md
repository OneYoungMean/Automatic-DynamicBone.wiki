# 概述
ADBSetting为一组由scriptableObject所创建的设置文件,用于可以分为两个部分:ADBSetting与ADBGlobalSetting.   

其中ADBsetting用于设置具有相同关键词的一组骨骼(比如位于同一个head上的所有hair)的物理特性,约束特性和生成约束的种类,ADBGlobalSetting用于设置不同的关键词所采用的不同ADBSetting  
![](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/A24.png)  
你可以在右键-Ceate-ADB中找到创建这两个文件的方式.同时你也可以在文件夹的/Resource/Setting目录下找到这两个文件.  

![](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/A9.5.png)
## ADBSetting文件概述
ADBSetting是用于设置设置具有相同关键词的一组骨骼(比如位于同一个head上的所有hair)  
ADBSetting大致可以分为三部分: 

## 1.Point Setting部分
![](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/A20.png)
### figure mode
是否采用单个数字设置,换句话说,所有点的某项物理特性采用同一个值,针对于快速的调试/确认合适数值而使用.   

如果选上,则计算时会所有点都会采用单一的数值,不选则会根据深度对框内的曲线进行取样.   

取样顺序按照点所在某一条链位置与链全长的比值进行取值.

***

### frictionCurve/frictionGlobal
摩擦力曲线/摩擦力值,可以设置当碰撞到collider时所产生的怠速,设置成1将会使碰撞后几乎完全静止.

***
### WindScaleCruve/WIndScaleGlobal
风力曲线,可以设置各个部分对于风力的敏感程度.  

***

### gravityScaleCurve/gravityGllobal
重力曲线,设置成0将会使得物体不受重力影响,1将会使得物体受到gravity值的重力影响.  
注意,把物体变得更重并不能影响其下落速度.但是修改重力可以.  

***

### Move By Fixed Point Curve/Move By Fixed Point Global
定义为该point的速度受到其fixedpoint的速度的影响的比值,如果是1则会被完全控制,0则不受到fixedpoint的影响.  
该选项的作用在于,你可以用固定点移动的速度作为参考,快速计算所有点应该受到的力.  
注意,该选项相当灵敏.  

***

### distanceCompensationCruve/distanceCompensationGlobal
配合上面的选项使用.  
该point的现处位置受到其fixedpoint的位移的影响的比值,如果是1则与fixedpoint保持同步移动,0则不受到fixedpoint的影响.  
该选项的作用在于,你可以用固定点移动的距离作为参考,快速设置该点是应该停留在远点还是一同发生移动.  

***

### massCurve/massGlobal
怠速,**每次迭代**后速度所保留的值,设置成1将会全部保留,通常这个值**尽量不要低于0.9f**.迭代的次数过多会导致运动变得过于懈怠.

***



### FreezeScaleCruve/FreezeScaleGlobal
冻结,这个选项会额外增加一个骨骼恢复到原位置的力,在某些情况可以保证头发的固定形状,但过高会导致不可预料的震动.  

***

### structuralShrinkVerticalScale--->structuralCircumferenceStretchScale Curve/Global
这里容我偷个懒,因为**对应的设置都是两个(某种杆件)/(舒张还是拉伸)这样的组合词**,所以更好的办法不是一一列举而是提供每个词的含义,在这里我准备了一个详细的介绍.   
这些值会作为计算这力的权重.这些词可以在[这里](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/%E7%BB%86%E8%8A%82%E8%A1%A5%E5%85%85#constraint)找到相关简介.此处不再过多描述.

***
## Constraint Setting项目
![](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/A21.png)
### structuralShrinkVertical--->circumferenceStretch
通过各种词组合起来,表示各种constraint的拉伸力/舒张力的基础值**,这些词可以在[这里](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/%E7%BB%86%E8%8A%82%E8%A1%A5%E5%85%85#constraint)找到相关简介.此处不再过多描述.

***

### isComputeXXX
表示是否生成各种constraint,这些词可以在[这里](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/%E7%BB%86%E8%8A%82%E8%A1%A5%E5%85%85#constraint)找到相关简介.   
不同的约束组合具有不同的作用,如果你想要一头可以自由活动的头发,你就不应该打开任何与horizontal有关的约束.相反,如果你要的是一个裙子,那么horizontal就成了必不可少的选项.
**开启太多的约束并不能使效果增加太多**,并且会带来**额外的性能消耗**,请适当的组合不同的约束实现效果.

***

### isCollideStructuralVertical/ isCollideStructuralHorizontal/ isCollideShear
是否计算StructuralVertical/StructuralHorizontal/Shear约束的碰撞.   
请先**勾选计算相应的杆件再勾选这个选项**,否则将不起作用,如果你只是想阻拦头发运动到身体前侧,你可以将头发设置为 isComputeStructuralHorizontal 并将其拉伸力与舒张力设置为0;

***

### isLoopRootPoints
是否首尾相连,这个选项只在Horizontal约束中起作用,如果你勾选上,倒数第一个point与第一个point将会有一条杆件联系起来,这样可以避免裙子到处乱飞,但是会减少裙子的活动范围.

***

### isDebugDraw
是否画出所有的杆件

***
## Other Setting选项
![](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/A22.png)
### isComputeVirtual
一个比较特殊的选项,适用于这个"如果这个头发刚好只有一个节点控制,并且这个节点还是个fixed point"的情况.  
换句话说,适用于那些**只能进行rotation运动的**节点,勾选以后会自动在最末尾节点下方0.1m处生成一个virtualpoint,用于模拟运动所产生的rotation.  
如果你发现有一些添加了关键词的点仍然不会运动,你可以尝试这个选项.  

***

### VirtualPointRate
Point在曲线当中取值用的比例值,通常取1.  

***
### isAutoComputeWeight/weightcruve
是否自动计算质量,如果是否,则会给你一个用于设置质量的曲线. 

### gravity
重力值,默认为y=-9.81f;

***

### isComputeQuantityByArea 
是否根据面积来确定质量,是的话则会计算每个点所分配的面积,作为该点的重量,否的话则会采用该点所相连的constraint来作为质量.
注意,这个选项与isLoopPoint会有一点关系,可能会导致一部分点质量比其他轻一点.

***

### ColliderChoice
这个选项的最大作用是**允许你自定义collider对撞规则**
如果你想在身体与背部添加一个大号的胶囊体Collider防止背部头发穿模,但是又怕这个Collider影响到裙子,那么这个选项再适合不过了.  
这个选项规范了设置的点会与哪些属性的Collider进行碰撞,举个例子,如果你在关于hair的ADBSetting上没有选上Foot,那么当判断Hair与标记为Foot的Collier是否碰撞时会跳过计算.  
一些适当的屏蔽可以提高性能,比如一些超短裙几乎不会碰到小腿,头发不会碰到脚之类的.这些取决于你对于物理的要求.  
自动生成的ADBEditorCollider会给出生成部位的ColliderChoice,手动添加的ADBEditorCollider的ColldierChoice则会默认为Other.  

## ADB Gloabl Setting 概述
![](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/A23.png)

### settings
用于将**不同种类的setting与关键词进行联系**  
如果你采用了新的关键词,而这里恰好没有建立联系,脚本将会默认生成一套ADBSetting进行分配,这样可能会导致效果并不理想,所以如果需要更好的效果,请将关键词添加到需要分配的setting下方的keyword中  

***

### DefaultKeyWord
同时,该设置还附带一个DefaultKeyWord,在runtime过程中给将Generate Key Word List置空(设为null)将会调用该列表,主要用于在Runtime过程中大量加载模型时省去反复的设置.  

## 有没有比较适合从参数范围的建议?
即便是身为作者,但是调节参数对于我仍然是一件很头疼的事情,这里我简单介绍一下关于各个属性的一些个人见解.  
Friction:没什么用,之后添加plane碰撞体之后对于拯救point在平面上由于没有摩擦力停不下来的问题.  

windScale:mmd没什么用,个人游戏适合拉出一个随机的风力.  

Gravityscale:建议保持在1,如果始终都调节不好,或者需要快速的复位效果可以适当的增加一些,海飞丝可以适当减少.极端情况3-4也问题不大.  
  
AirResistance:**划重点,跟随Fixed点所导致的阻力,头发乱飞请戳这里**,作用是向着Fixed移动的相反方向添加一个惯性,由于最终的计算结果会受到质量的影响,所以像是1之类的值往往会导致头发乱飞,而裙子纹丝不动的情况,这个值建议是在0.3或者0.4之间,并且单调递减.  

Mass:海飞丝专用参数,需要怠速请看我,值得一提的是这个值会受到迭代次数的影响(正相关),建议值在1.0或0.95f,0.9f就可以让你的头发彻底失去活力.  
Lazy:**划重点,跟随上一个点所导致的阻力,头发扭的像是克苏鲁一样的罪魁祸首**,作用向着parent移动的相反方向添加一个惯性,由于某种莫名其妙的bug(我至今都没找到),这个值会在超过0.5的时候导致头发不断扭动,这个值除非你有特殊需求(比如要求裙子持续抖动),请保持在0-0.5范围以内.   
Freeze:让布料看上去更加的坚硬一些,建议的推荐范围为0-0.1f,注意,过高会导致以极高的频率(每帧)抖动,看上去很不正常.  

ConsirantScale:**划重点,约束杆件的调节专属**,杆件再骨骼布料中就好比架子在风筝中的表现一样,不同的架子会有不同的效果.你可以设置让他弯曲很容易,但是拉伸非常难,没有特殊需求建议保持为1,在一些特殊的场合(比如由于下落而导致裙子上翻)可以设置成0.5-0.1避免裙子翻不回来(另外一个更好的解决方案是套一个collider),或者在保持头发拉伸的时候设置成0.05f允许头发向内弯曲同时带有一定的刚性,这些都需要事先脑补一下效果再考虑是否要调节,真实运行也基本上与其保持差不多.  

Constraint Force:不同杆件的基础值,很少(几乎不)用到  

Iscompute XXX:同上,脑补一风筝,看看是否结构稳固.   
虽然这样很繁琐,但是还是列一下,常见的组合有(1,4)(头发),(1,6)(头发),(1,2,3)(naizi),(1,2,4,5)(裙子),(1,3)裙子,(2,3)裙子,(1)(完全受重力的头发),(4)(完全受重力的裙子).数字对应相应选项.  
值得一提的是,只有打开的约束才能计算collider,如果你又想算collider又不想要约束,请参考上面将其置零.   

IsLoopPoint:断开首尾相连部分的Constraint,强迫症杀手,某些极端情况(一直有collider与布料冲突)可以考虑选择一下.  

IsCompute Virtual:见说明,没啥好说的,值得一提的是生成的新的constraint并不能发生碰撞.   

Gravity不讲,By Area不讲,这两个选项都不建议管.  

ColliderChoice:划重点,参考说明里的ColliderCHoice规则,在一些只有单独一种constraint需要某个collider的时候回有奇效.  