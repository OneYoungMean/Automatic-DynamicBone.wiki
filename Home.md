欢迎来到AutomaticDynamicBone的说明.  
本教程含有大量的gif图,请勿在流量下观看.  
如果你无法加载gif图,请换个时间段或者科学上网查看.   

# 基础教程

AutomaticDynamicBone(ADB)的工作流程与DynamicBone有些不同,但是掌握这些并不难.  
如果你是第一次接触ADB,请同时下载[ADB案例](https://wws.lanzous.com/iotvcf8d3mb)并解压到你的Asset文件夹下.
下面我将分别介绍这些场景的使用方式,并通过它们介绍ADB的使用方式.   
[1.EazyGoing-简单制作一个骨骼布料](https://github.com/OneYoungMean/Automatic-DynamicBone/wiki/1.EazyGoing-%E7%AE%80%E5%8D%95%E5%88%B6%E4%BD%9C%E4%B8%80%E4%B8%AA%E9%AA%A8%E9%AA%BC%E5%B8%83%E6%96%99)  
[2.Change-Different-Constraint-Effect-修改不同的杆件属性](https://github.com/OneYoungMean/Automatic-DynamicBone/wiki/2.Change-Different-Constraint-Effect-%E4%BF%AE%E6%94%B9%E4%B8%8D%E5%90%8C%E7%9A%84%E6%9D%86%E4%BB%B6%E5%B1%9E%E6%80%A7)  
[3.Change Different Effect 修改不同的效果](https://github.com/OneYoungMean/Automatic-DynamicBone/wiki/3.Change-Different-Effect-%E4%BF%AE%E6%94%B9%E4%B8%8D%E5%90%8C%E7%9A%84%E6%95%88%E6%9E%9C)  
[4 Character Physic Making 制作一个角色!](https://github.com/OneYoungMean/Automatic-DynamicBone/wiki/4-Character-Physic-Making-%E5%88%B6%E4%BD%9C%E4%B8%80%E4%B8%AA%E8%A7%92%E8%89%B2!)  
[5 Character Dance Test && 6 MultiCharacter 动作测与多人测试 以及一些感谢](https://github.com/OneYoungMean/Automatic-DynamicBone/wiki/5-Character-Dance-Test-&&-6-MultiCharacter-%E5%8A%A8%E4%BD%9C%E6%B5%8B%E4%B8%8E%E5%A4%9A%E4%BA%BA%E6%B5%8B%E8%AF%95-%E4%BB%A5%E5%8F%8A%E4%B8%80%E4%BA%9B%E6%84%9F%E8%B0%A2)  
# 进阶教程 (过气老教程)
  
· [6 ADBRuntimeController介绍](https://github.com/OneYoungMean/Automatic-DynamicBone/wiki/6.%E7%A2%B0%E6%92%9E%E4%BD%93(ADBEditorCollider)%E4%BB%8B%E7%BB%8D)   
· [7 ADBEditorCollider介绍](https://github.com/OneYoungMean/Automatic-DynamicBone/wiki/6.%E7%A2%B0%E6%92%9E%E4%BD%93(ADBEditorCollider)%E4%BB%8B%E7%BB%8D)   
· [8 ADBSetting&&ADBGlobalSetting介绍](https://github.com/OneYoungMean/Automatic-DynamicBone/wiki/8.%E6%95%88%E6%9E%9C%E8%AE%BE%E7%BD%AE%E6%96%87%E4%BB%B6(ADBSetting)&&%E6%95%88%E6%9E%9C%E5%85%B3%E8%81%94%E5%85%B3%E9%94%AE%E8%AF%8D%E6%96%87%E4%BB%B6(ADBGlobalSetting)-%E4%BB%8B%E7%BB%8D)   
· [Q&A](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/Q&A)   
· [细节补充](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/细节补充)   


## 一些作者想说的话

ADB虽然名字中包含DynamicBone,但是实际上从底层原理到上层建筑与其**有着本质的区别**;  

ADB的本质原理是将头发(布料)看成两个端点与中间的弹性杆件,通过计算两个端点的位置与杆件的受力情况,进而得出模拟的运行情况.  

虽然这使得该插件的计算量很大,效果也与dynamicbone有些出入.并且骨骼在位移中会有所延长,但是这并不意味着我们不能做的更好.  

为了提高性能,我们尽可能绕过了与monobehavior的交互,并提供了一个独立于unity之外的小型物理系统;  
为了在多线程编程当中显得科学,我们在原理上对其进行了一些改动,包括用微元代替实际位移的距离进行迭代,杆件计算依赖质量等,并严格的审查了其稳定性;  
而为了提供最大的优化,我们在其底层绕过了安全检查,所有的物理计算都采用C#指针的形式进行处理.  

总而言之,通过多线程与一系列黑科技的加成,与DynamicBone相比,该插件无论是性能上,效果上,交互上,还是可操作性上,该插件都遥遥领先,甚至有些领先到匪夷所思的地步.  
我们拥有**多线程的优化与迭代系统**,其带来的强劲性能足够你开发大型实时的多人互动.  
我们拥有**多个可定制的物理参数与强力的碰撞体抗穿模**,足够解决你任何在物理效果与穿模上遇到的困难.   
我们拥有**一键生成动态骨骼**与**一键生成全身碰撞体**,抛弃传统的繁琐操作,采用全新的导入流程,节约你大量的调整时间.  
我们拥有**随时保存随时读取的物理效果系统**;你可以在运行过程中实时动态的修改物理参数并保存,避免你反复启动编译器进行调试.  
除了原理不可避免带来的骨骼延长,我们几乎在每一个方面都超越了当初的dynamicBone.    

沉舟侧畔千帆过,病树前头万木春.  

最后,<s>求三连</s>啊不,欢迎诸位前来star,<s>毕竟我的实习作品就靠他了XD</s>

 # 脚本架构与细节说明  
如果你要修改脚本某项功能,这张图或许对你有些帮助    
![](https://s1.ax1x.com/2020/08/03/aUlbOU.png)