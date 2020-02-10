# 概述
## 概观
ADBRuntimeController负责收集和生成各种point,constrant以及collider,并提供了各种用于生成的选项.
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

### Reset All Point
用于复位所有的点,使用后将会让运动中的点回到最初始的位置上,请在runtime中使用.

***

### Generate Collider
识别与生成collider,如果不勾选IsGenerate Collider Automatic,则只是识别子节点上的ADBColliderEditor并输出到一个list中,如果勾选且目标为humaniod,则自动生成可以包括全身的ADBEditorCollider.**该项在Runtime时无效**.  
Tip1:请**不要**再生成全身的ADBEditorCollider之后勾选IsGenerate Collider Automatic,会导致重复的添加.  
Tip2:先使用Generate Point再运行Generate Collider可以让自动生成的collider拥有更合适的半径(不会挤压到生成的point)  
Tip3:这个选项的作用是防止自动生成的碰撞体出现问题,由于自动生成的碰撞体并不能很好的交互,所以生成为可编辑的碰撞体,方便开发者进行调整  
***

### Remove All Collider
移除掉所有的ADBEditorCollider,**包括被识别的Collider**,**该选项不可撤销**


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
Null是不计算collider.

***

## 如何在runtime的时候添加该脚本
```C#
    createPhysicalControll = animatorObj.AddComponent<ADBRuntimeController>();
    createPhysicalControll.generateKeyWordWhiteList = new List<string>() { "hair", "bang", "etc" };
    //OYM：默认为hair,skirt,置空则会采用ADBGlobalSetting文件的default key
    createPhysicalControll.generateKeyWordBlackList = new List<string>() { "mesh"};//OYM：默认为ik,可不填
    createPhysicalControll.blackListOfGenerateTransform = new List<Transform>();//OYM：一般这个选项很少用到,可不填
    createPhysicalControll.iteration = 16;//OYM：默认为4,可不填
    createPhysicalControll.windScale = 0;//OYM：默认为0.5,可不填
    createPhysicalControll.isGenerateColliderAutomaitc = true;//OYM：默认为true,可不填
    //OYM：最好在Awake当中运行,在start当中可能会出现抢跑现象
```
## 已知存在的问题
暂无