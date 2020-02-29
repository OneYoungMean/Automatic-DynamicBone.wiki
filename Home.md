**本教程配备了大量的图片,但是大部分都被墙了QAQ,如果你可以翻墙的话请尽量在外网阅读本教程**  
欢迎来到AutomaticDynamicBone的说明.

# 简介   

## 概述   
AutomaticDynamicBone(ADB)是作者由于被dynamic bone坑走了**15美刀**一怒之下开发出来,用于代替dynamicBone的unity插件.  
![2](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/A31.gif)  
`隔壁出的magic cloth真的不是盗版我代码的吗(小声bb)`
## 原理
大部分原理来自于[这里](https://github.com/SPARK-inc/SPCRJointDynamics),我基于这个脚本给出了一些优化:  
· 不存在实际创建的point,constraint,collider等物体,减少了对于mono的调用.  
· 用计算速度和空气阻力的方式代替了原本的计算oldposition的方式,现在只需要迭代4次就能够获得仿真的效果.  
· 分离了点碰撞与杆件碰撞并作为选项,渐进的迭代collider.  

## 特性 
* 由于作者**真的很穷**,买不起很好的CPU,所以针对物理使用了**jobs系统和brust**进行大量优化,使得穷人家的孩子也能看到物理(笑)  
* 在原版SPCR基础上增加了使用关键词导入的功能,各种debug辅助功能以及  
* 在原版SPCR基础上增加了一键生成人物**一整套Collider**以及可编辑的Collider,以及**可定制的Collider对撞规则**
* 大量的优化工作,尽可能减少GC以及针对物理效果的优化,避免穿模的出现  
* 动态的(可实时调节的)性能  
* 以及,你甚至可以**在Runtime中给AssetBundle包当中的角色**[添加该脚本](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/ADBRuntimeController%E4%BB%8B%E7%BB%8D#%E5%A6%82%E4%BD%95%E5%9C%A8runtime%E7%9A%84%E6%97%B6%E5%80%99%E6%B7%BB%E5%8A%A0%E8%AF%A5%E8%84%9A%E6%9C%AC)**及时生成物理!**

# 目录   
· [入门](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/(%E7%BB%99%E7%8C%AB%E7%9C%8B%E7%9A%84)%E5%85%A5%E9%97%A8%E6%95%99%E7%A8%8B)  
· [ADBControll介绍](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/ADBRuntimeController%E4%BB%8B%E7%BB%8D)   
· [ADBCollider介绍](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/ADBEditorCollider%E4%BB%8B%E7%BB%8D)   
· [ADBSetting介绍](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/%5B%E8%BF%9B%E9%98%B6%5DADBSetting%E4%BB%8B%E7%BB%8D)   
· [细节补充](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/细节补充)   
· [Q&A](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/Q&A)   


## 一些作者想说的话
```C#
[省略掉的吐槽很辛苦的话]
[省略掉的吐槽自己真的很穷的话]
[省略掉的小声BB的话]
今年四月份要去上海考研复试,复试完了之后想找一下Unity公司实习,有没有愿意收留我的,弱小,无助,可怜,还没钱QAQ
```

### 集满100个star立即更手指部分collider,动态更新collider,多人交互与静态物体八叉树!
### 如果你喜欢本项目记得给本项目star!
由于作者要准备复试科目C语言所以等100个star一起更吧XD
(想要偷懒而偷偷改wiki的作者是人间之屑(确信))
