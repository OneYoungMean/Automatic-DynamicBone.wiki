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
### Advance mode
是否采用高级的物理设定,换句话说,所有点的某项物理特性并非采用某一固定值,而是一条曲线,针对具有复杂要求的物理效果使用.  

如果选上,则计算时会所有点会根据深度对框内的曲线进行取样.取样顺序按照点所在某一条链位置与链全长的比值进行取值.   

***

### gravityScaleCurve/gravityGllobal

重力,设置成0将会使得物体不受重力影响,1将会使得物体受到gravity值的重力影响.  
建议范围[0~10];  
 
***

### FreezeScaleCruve/FreezeScaleGlobal

冻结,这个属性会添加一个返回到原始位置的力,适合用在一些不适合用重力的地方,比如裙子(大雾).  
它的工作原理稍微有些不同,当低于1时会限制力的大小,使其不随出现越远越快的奇怪现象,高于1时则会扩大力的系数,使其快速回到原始位置.  
建议范围[0~10];

***

### massCurve/massGlobal

怠速,每次update对于上一次速度的保留,设置成1将会全部保留.  
如果你的头发看上去像是一根皮鞭,那么你可以考虑把它调低一些.如果你将它设置为0,则会失去所有惯性.    
建议范围[0~1];  

***

### Move By Fixed Point Curve/Move By Fixed Point Global

速度补偿,以该点的fixedpoint的速度作为参考,提供给该point的速度的补偿的比值.如果是1则补偿一个与fixedpoint速度大小相等方向相反的值,0则不受到fixedpoint的影响.  
该选项的作用在于进行相反方向位移的模仿,当你的角色能以每秒100米的速度奔跑,那么采用该属性模仿位移则无疑是个不错的选择.  
建议配合距离补偿属性使用,你可以把该选项设置成负数.  
注意,该选项相当灵敏.  
建议范围[-0.1~0.5];

***

### distanceCompensationCruve/distanceCompensationGlobal

距离补偿,即该point的现处位置受到其fixedpoint的位移的影响的比值,如果是1则与fixedpoint保持同步移动,0则不受到fixedpoint的影响.  
当你的角色以100米每秒的速度奔跑,而头发却无法跟上的时候,你可以将他设置成0.99,以欺骗物理系统其实你只跑了1米,来避免无意义的高迭代次数.  
建议配合速度补偿使用.同样的,你可以把该选项设置成负数.  
建议范围[-1~1]

***

### frictionCurve/frictionGlobal

摩擦力比值,可以设置当碰撞到collider时所产生的怠速,设置成1将会使碰撞后几乎完全静止.  
建议范围[0-1];

***

### AddForceScaleCruve/AddForceScaleGlobal

外力比值,可以设置各个部分对于风力的敏感程度.   
建议范围[0~1];

***

### structuralShrinkVerticalScale--->structuralCircumferenceStretchScale Curve/Global

这里容我偷个懒,因为对应的设置都是(某种杆件)-(舒张还是拉伸)的组合词,所以更好的办法不是一一列举而是提供每个词的含义,在这里我准备了一个详细的介绍.   
这些值会作为计算这力的权重.这些词可以在[这里](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/%E7%BB%86%E8%8A%82%E8%A1%A5%E5%85%85#constraint)找到相关简介.此处不再过多描述.

***

## Constraint Setting部分
![](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/A21.png)

### structuralShrinkVertical--->circumferenceStretch

通过各种词组合起来,表示各种constraint的拉伸力/舒张力的基础值**,这些词可以在[这里](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/%E7%BB%86%E8%8A%82%E8%A1%A5%E5%85%85#constraint)找到相关简介.此处不再过多描述.  

***

### isComputeXXX
表示是否生成各种constraint,这些词可以在[这里](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/%E7%BB%86%E8%8A%82%E8%A1%A5%E5%85%85#constraint)找到相关简介.   
不同的约束组合具有不同的作用,如果你想要一头可以自由活动的头发,你就不应该打开任何与horizontal有关的约束.相反,如果你要的是一个裙子,那么horizontal就成了必不可少的选项.
**注意:开启太多的约束并不是一个好主意**,并且会带来**额外的性能消耗**,请适当的组合不同的约束实现效果.

***

### isCollideStructuralVertical/ isCollideStructuralHorizontal/ isCollideShear

是否计算StructuralVertical/StructuralHorizontal/Shear约束的碰撞.   

***

### isLoopRootPoints

是否首尾相连,如果你勾选上,倒数第一个fixPoint与第一个fixPoint将会有一条杆件联系起来,这样可以避免裙子到处乱飞,但是会减少裙子的活动范围.

***

### isDebugDraw
是否画出所有的杆件

***
## Other Setting选项
![](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/A22.png)

### isComputeVirtual

**如果你的头发采用rotation控制,换句话说,末尾只有一个节点,请勾选该选项以实现物理效果**  

换句话说,适用于那些**只能进行rotation运动的fixedPoint以及某些头发的最后一个point**,勾选以后会自动在最末尾节点下方0.1m处生成一个virtualpoint,用于模拟运动所产生的rotation.  
  
***

### VirtualPointRate

vituralPoint的深度值,用于曲线采样.  

***
### isAutoComputeWeight/weightcruve  

是否自动计算质量,如果是否,则会给你一个用于设置质量的曲线,设置的质量将会参与外来力与杆件拉伸的计算.  

***
### gravity
  
重力值,默认为(0,-9.81f,0);

***

### ColliderChoice

这个选项的最大作用是**允许你自定义collider对撞规则**.  

这个选项在ADBSetting与ADBEditorCollider上同时带有,在计算当中如果两者匹配,则会进行相应的collider计算.  

举个例子,如果你在hair的ADBsetting当中屏蔽其Foot选项,那么当hair的杆件或者点与foot属性的collider的时候将会跳过其计算.  

**一些适当的屏蔽可以提高性能**,比如一些超短裙几乎不会碰到小腿,头发不会碰到脚之类的.这些取决于你对于物理的要求.  

如果你想在身体与背部添加一个大号的胶囊体Collider防止背部头发穿模,但是又怕这个Collider影响到裙子,那么这个选项再适合不过了.  

自动生成的ADBEditorCollider会给出生成部位的ColliderChoice(如果想要改动,请前往ADBRuntimeColliderControll下修改对应的部分),手动添加的ADBEditorCollider的ColldierChoice则会默认为Other.   

## ADB Gloabl Setting 概述
![](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/A23.png)

### settings

用于将**不同种类的setting与关键词进行联系的设定**,用于在Controller当中设置不同关键词对应的ADBSetting.    

举个例子,当你给ADBRuntimeController脚本添加关键词"hair"的时候,系统并不知道将要对hair关键词采用哪一套ADBsetting,此时就需要前往其顶部的ADBGlobalSetting当中进行对应.    

如果你采未录入的关键词,脚本将会默认生成一套ADBSetting进行分配,这样可能会导致效果并不理想.  

***

### DefaultKeyWord

在runtime过程中添加ADBRuntimeController脚本的时候,将其中的Generate Key Word List置空(设为null),将会调用该列表的关键词进行录入,主要用于在Runtime过程中大量加载模型时省去反复的设置.  

## 有没有比较适合从参数范围的建议?

即便是身为作者,但是调节参数对于我仍然是一件很头疼的事情,这里我简单介绍一下关于各个属性的一些个人见解.  

Friction:没什么用,point在平面上由于没有摩擦力停不下来的问题.  

AddforceScale:很少用到.  

Gravityscale:建议保持在1.
  
Freeze:建议保持在1.

Mass:海飞丝专用参数,需要怠速请看我  

Move By Fixed Point Curve:**划重点,跟随Fixed点所导致的阻力,头发乱飞请戳这里**,作用是向着Fixed移动的相反方向添加一个惯性,这个值建议是在0.1或者0.2之间,并应当单调递减.  

distanceCompensationGlobal:用于设置头发的跟随程度,提高这个值可以在快速移动的时候避免头发过长.  

ConsirantScale:**划重点,约束杆件的调节专属**,杆件再骨骼布料中就好比架子在风筝中的表现一样,不同的架子会有不同的效果.你可以设置让他弯曲很容易,但是拉伸非常难,没有特殊需求建议保持为1,在一些特殊的场合(比如由于下落而导致裙子上翻)可以设置成0.5-0.1避免裙子翻不回来(另外一个更好的解决方案是套一个collider),或者在保持头发拉伸的时候设置成0.05f允许头发向内弯曲同时带有一定的刚性,这些都需要事先脑补一下效果再考虑是否要调节,真实运行也基本上与其保持差不多.  

Constraint Force:不同杆件的基础值,很少(几乎不)用到  

Iscompute XXX:同上,脑补一风筝,看看是否结构稳固.   

值得一提的是,只有打开的约束才能计算collider,如果你又想算collider又不想要约束,请参考ConsirantScale将其置零.   

IsLoopPoint:断开首尾相连部分的Constraint,某些极端情况(一直有collider与布料冲突)可以考虑选择一下.  

IsCompute Virtual:勾上就对了.  

IsAutoComputeWeight: 不建议手动设置

ColliderChoice:划重点,参考说明里的ColliderCHoice规则,在一些只有单独一种constraint需要某个collider的时候回有奇效.  