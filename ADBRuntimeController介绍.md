# 概述
(ADB控制主面板)ADBRuntimeController是你与ADB物理核心进行交互的地方.  
ADBRuntimeController负责收集和生成各种节点,杆件以及碰撞体,并提供了各种用于生成的选项.  
ADB控制主面板分为运行时与未运行状态
## 未运行状态
![](https://s1.ax1x.com/2020/08/02/atmnM9.png)

![4](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/A4.png)
## 选项介绍
### name
名字,默认为transform.name.  

***

### parent Transform
默认为transform,可以更改为你想识别角色的transform.  

***

### NameKeyword
识别作用的[关键词](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/%E7%BB%86%E8%8A%82%E8%A1%A5%E5%85%85#%E5%85%B3%E9%94%AE%E8%AF%8D),**作为用于识别transform的判断条件**,包含该关键词的节点将会被识别,不区分大小写.

***
  
### Transform BlackList 
优先级高于keyword的transform的黑名单,被标记的transform将不会被识别与搜索子节点

***

### Name Keyword BlackList
优先级高于NameKeyword的黑名单,包含被标记的关键词讲不会被识别与搜索子节点

***

### Generate Point
根据条件生成的point与constraint,如果生成正确,你可以看到不同颜色的线条所代表的Constraint.**该项在runtime时无效**.


***

### Generate Collider
识别与生成collider,如果不勾选IsGenerate Collider Automatic,则只是识别子节点上的ADBColliderEditor并输出到一个list中,如果勾选且目标为humaniod,则自动生成可以包括全身的ADBEditorCollider.**该项在Runtime时无效**.  
* Tip1:先使用Generate Point再运行Generate Collider可以让自动生成的collider拥有更合适的半径(不会挤压到生成的point)  
* Tip2:如果你恰好苦恼与某处自动生成的碰撞体不太满意,那么这个选项在适合不过了. 

***

### Remove All Collider
移除掉所有的ADBEditorCollider,**包括被识别的Collider**,**该选项不可撤销**

***

### IsGenerate Collider Automatic
如上面所提到的,勾选它可以通过Generate Collider**生成可编辑的ADBEditorCollider**,或者**运行游戏来自动生成不可编辑的内部物理Collider**.  

值得一提的是,由于是根据骨骼之间比例进行计算的,生成的collier大部分情况下会出现偏大或者偏小的情况,这个时候可以**配合Generate Collider来进行修改**,如果你的工作需求非常挑剔,那么这个选项再适合不过你了.

* Tip1:请**不要**通过Generate Collider生成全身的ADBEditorCollider之后,把自动关掉的IsGenerate Collider Automatic重新勾选,会导致重复的添加.  

### IsGenerate By FixedPoint
这是一个很特殊的选项,在介绍它之前,容我插入部分代码.  
```C# 
            headColliderRadiu = CheckNearstPointToSegment(0.5f * torsoWidth, headCenterPoint, Vector3.zero, ColliderChoice.Head, allPointTrans);
            runtimeColliders.Add(new SphereCollider(headColliderRadiu, new Vector3(0, 0.5f * torsoWidth, 0),ColliderChoice.Head, head));
```
显然,在创建一个collider的时候,**脚本会自动判断碰撞体与一系列点是否在参考距离内**,如果出现包含的情况则会选择最小距离作为半径,由于collider包含point会导致大量的计算消耗,这显然不是大家想看到的,所以这个选项应声而生.  

它的工作方式有两种,**勾选按照**[FixedPoint](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/%E7%BB%86%E8%8A%82%E8%A1%A5%E5%85%85#fixedpoint)**进行判断**,**或者不勾选按照所有的point进行判断**.  

fixedPoint的判断结果通常比allPoint的结果**半径更大**,但是会出现一些意外的挤压;allPoint则**避开了所有的点**,但是可能会暴露一部分皮肤在外.这需要你自己去权衡.  

另外,collider与点的判断方式符合[ColliderChoice](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/%5B%E8%BF%9B%E9%98%B6%5DADBSetting%E4%BB%8B%E7%BB%8D#colliderchoice)判断方式,也就是说,如果你的关键词设置中屏蔽了这部分collider,那么在生成这个Collider的过程当中也会屏蔽这部分关键词的Point.

***

### refresh Point
用于复位所有的点,使用后将会让运动中的点回到最初始的位置上,请在runtime中使用.

***

### force refresh point
在运行的时候复位所有的point的同时,重新从setting文件中导入数据,并按照最初始的过程重新生成一遍point.这可以使你在运行的时候调试Setting文件,组合出自己想要的效果.

*** 

### Global Setting
用于导入GlobalSetting文件,可不填.
如果你没有特殊需要(比如由于关键词冲突需要更换GlobalSetting),可以不用在意它.

***

### isDebug
画出所有的点,线,collider以及各种杂七杂八的东西

***

### Iteration number
**迭代次数**,核心功能.更高的迭代次数可以减少额外的拉升,增加仿真的精确程度,提高碰撞的精确性,但是会增计算量.一个有用的小技巧是你角色移动的最大速度(m/s)等于这个数值.低于16次迭代所带来的性能消耗忽略不计.   
![](https://s1.ax1x.com/2020/08/01/aGFCVJ.gif)
***

### delay time
运行前的准备延迟,如果你需要延迟一点时间运行可以调节它.

***

### windForcePower
给与骨骼一个随机的风力

***

### Collision Quantity
用于计算碰撞的方式,其中:  
Accuate是计算整个constraint,精确但是计算量大.  

Fast是计算Constraint的两端,快但是不精确(容易穿模)  

Null是不计算collider.适合大众NPC使用.
***

## 如何在runtime的时候添加该脚本
```C#
    createPhysicalControll = animatorObj.AddComponent<ADBRuntimeController>();
    createPhysicalControll.generateKeyWordWhiteList = new List<string>() { "hair", "bang", "etc" };
    //OYM：默认为hair,skirt,置空则会采用ADBGlobalSetting文件的default key
    createPhysicalControll.generateKeyWordBlackList = new List<string>() { "mesh"};//OYM：默认为ik,可不填
    createPhysicalControll.blackListOfGenerateTransform = new List<Transform>();//OYM：一般这个选项很少用到,可不填
    createPhysicalControll.iteration = 16;//OYM：默认为4,可不填
    createPhysicalControll.windScale = 0.2f;//OYM：默认为0.5,可不填
    createPhysicalControll.isGenerateColliderAutomaitc = true;//OYM：默认为true,可不填
    createPhysicalControll.isGenerateByFixedPoint = false;//OYM：默认为true,可不填
    //OYM：最好在Awake当中运行,在start当中可能会出现抢跑现象
```
## 已知存在的问题
如果你认为通过单个父物体可以给多个角色添加物理效果的话,**请尽量不要这么做**!  
对于ADBColliderController来说,这代表着"所有角色的colldier会与所有角色的constraint/point发生碰撞哦",**计算量会以n^2的方式上升**.  
如果你希望两个角色相互之间有交互,你可以按照:  
如上的解决方式(x)  
   