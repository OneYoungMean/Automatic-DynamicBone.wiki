## Q:物理系统对穿模的抗性怎么样
**A:我觉得穿模主要分为两个问题**,一个是collider没有包住skin,一个是collider运动过快导致没有检测到.  
**第一个问题,**我的解决方案是,可以在editor模式下Generate全身的Collider,然后慢慢调节,自动生成的collider是按照大致的比例计算的,并不意味着十分精确.所以手动调整下是个不错的选择.   


**第二个问题**实际上是个迭代的问题(笑),通常来讲,迭代次数越高,物理系统就不会让你失望,这是迭代48次的场景(相当等于24m/s):
![](https://github.com/OneYoungMean/AutomaticDynamicBone/blob/master/Manual%20GIF/QA1.gif)