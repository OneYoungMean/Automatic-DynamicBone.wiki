# 概述
## 概观
ADBEditorCollider是一个用于把不存在的Collider与实际的transform挂钩的脚本,用于编辑collider的类型,大小与各种属性.  
![](https://github.com/OneYoungMean/AutomaticDynamicBone/raw/master/Manual%20GIF/A5.png) 

## 选项介绍
### isOpen 
是否开启碰撞(默认开启)

***

### ColliderType
Collider的种类,一共支持三种collider:sphere(球),capsule(胶囊体),0BB(立方体)

***

### ColliderFunc
分为三种:  
Inside:point/constraint将会在collider内部  
Outside:point/constraint将会在collider外部  
Freeze:point/constraint将会在collider表面(谁开发的智障功能啊)  

### ColliderChoice
ColiiderChoice规则,详情参见[这里](https://github.com/OneYoungMean/AutomaticDynamicBone/wiki/%5B%E8%BF%9B%E9%98%B6%5DADBSetting%E4%BB%8B%E7%BB%8D#colliderchoice)

***

### PositionOffset
划重点,**偏移坐标**.这个值用来给你调整Collider的坐标,表示方式类似于localposition.

***

### Static normal
立方体所需要的四元数参数,不需要手动设置

***

### Static Direction
划重点,**默认朝向**,起到collider的方向作用,比如胶囊体的指向,OBBbox的朝向,球体不需要设置该项,默认为Vector3.up.

***

### Box Size
立方体的大小,当这个值为(1,1,1)时,其两个对角上的点分别为(0.5,0.5,0.5)和(-0.5,-0.5,-0.5).

***

### Radius
球和胶囊体的半径  

***

### Length
胶囊体的长度  

***

### AppendTransform
默认为添加的目标的transform,不需要额外添加

***

### IsDraw
在Editor时候画出这个collider.

***

### IsGlobal
注意,当ADBEditorCollider标记上这个的时候,它将会被所有的(包括其他ADBRuntimeController)脚本所识别,添加过多会导致性能损耗,一般不建议设置成global

***

## 使用事项
1. 如果你想为某个ADBRuntimeController添加ADBEditorCollider,你可以在其**任意子物体上**挂载这个脚本并设置好colldier数据,coliider运动方式会与tranform保持一致.如果你想为所有的ADBRuntimeController添加这个collider,请标记为IsGlobal
2. 不允许一个transfrom上添加多个该脚本(潜在的jobs报错)如果你有两个ADBEditorCollider,请添加一个子物体再把另一个添加上去.
3. 任何在Runtime过程中对ADBEditorCollider的编辑无效(包括添加新的,移除旧的collider),这会造成大量的GC,如果你的确有这个需求可以给作者打钱(划掉)给作者发issue催一下.



