# BVA SpringBone Manual

### Abstract
BVA SpringBone is a spring bone physics system plug-in based on the unity job system, which provides a lightweight cloth physics system that can be used to simulate physical movements with bones such as skirts, hair, pendants, etc.
- Supports the basic physical bone movement and supports both the effects of the gravity-based spring particle physics system and the springbone-based springbone physics.
- Support two different modes of point physics/constraint physics.
- Support single thread/multi thread/parallel switching.
- Support sphere/capsule/cube(OBB) collider collision.
- Support PC/IOS/Android/WebGL and other unity platforms.
- Lightweight, fast, almost no GC is generated during the running process.
- Additional one-click generation of humanoid Avatar's collision body function .

## Quick Start

# Automatic Dynamic Bone introduction
## ADB Chain Generate Tool 
![image](https://s1.ax1x.com/2022/07/27/vpZBTK.png)   
- ADB Chain Generate Tool is a component that quickly generates physical bones that can be physically recognized by ADB.
- This component recursively searches all possible nodes by breadth traversal and follows the provided physics.

### Parameter introduction
* **Generate Mode** : Provides different generator modes, including dynamicBone mode, keyword mode, clear mode.  
 ***
![image](https://user-images.githubusercontent.com/44113189/181206548-a5c60335-307b-4cb2-a061-5765cfba3694.png)
**Select Mode** : Provides an importer that can be visualized in the scene.

* **OpenMonitor/CloseMonitor**: Open a visualize bone monitor in scene.Each ball represents the position of the bone, and the color indicates its properties,select it can switch its state:  
- ⚪  The white ball is uncomputed and can be selected.  
- 🟢  The green ball is the selected bone,it has both position and rotation motion.  
- 🔴  The red ball is the selected bone, but only rotation motion,it local position is fixed.  
- 🟡  The yellow ball cannot be selected because it is occupied by other Generators or script.
- ⚫  The grey ball means the bone cannot be selected,because  is HumanBone.  

* **Generate Physics Data**:Generate physical bone components.
* **Clear Generate Data**:Clear generated node data.
* **All Transform**:A list of all generated physical bones the generator has.

 ***

**DynamicBone mode**: Provides an importer similar to dynamicBone.
* **Physics Setting**:Generate the physical feature parameters of the physical bone, double-click to view the current physiccs setting file, **you should not leave it null**
* **Search Start Transform**:The generator will recursively search from the following nodes, each child node (including itself) will be recognized as a bone with physical effects, and itself will be recognized as a fixed bone that maintains a relative position to the parent node.
* **Generate Physics Data**:Generate physical bone components.
* **Clear Generate Data**:Clear generated node data
* **All Transform**:A list of all generated physical bones the generator has.

 ***

**Key Word mode**:  Provides a tool to import physical bones by keyword,it is Obstacle.  

 ***

**Clear mode**: Force clear all physics bones under this node  
* **Clear all physics data**:Will clear all physical bone data of the current gameobject and its child objects

## ADB Chain Runtime Controller
![image](https://s1.ax1x.com/2022/07/27/vpVtqP.png)  
- ADB Chain Runtime Controller is used to create an independent physical core under runtime, identify the components that generate physical data and process it, and provide a series of physical control parameters. 
- Each ADB Chain Runtime Controller creates a local area of the physical core, which can be stopped or started at any time.
- The ADB Chain Runtime Controller will search for all the physical bones of the current gameobjet and its children, and pass it into the physical kernel.
- ADB Chain Runtime Controller will detect all potential collision bodies every frame and pass them into the physics kernel.
- Due to issues such as jobs security checks.Please do not use DestoryImmediately for ADB Chain Runtime Controller.


### Parameter introduction
**Unity is in the Editor (green UI)**:
* **all Transform**:All searched physical bones.
* **all Collider Transform**:All the searched colliders under the current gameobject, due to some limitations of physics, you can only see all potential colliders in the unity runtime.
* **Iteration Moode**:The number of iterations that will be performed for each frame of physical execution. The higher the number of times, the better the physical effect, the higher the anti-die effect, and the greater the performance overhead.
* **Run Async**:Whether to use the multi-threaded system provided by unity job for asynchronous operation, this option will bring some unstable motion interference and greatly improve performance.
* **Run Parallel**:Whether to use the multi-threaded system provided by unity job to run in parallel, this option will bring more unstable motion interference and greatly improve performance.
* **Update mode**:Select the execution method of physical update, provide Update update, FixedUpdate update, LateUpdate update, where LateUpdate uses UnscaledTime to update.
* **ColliderMode**:Select the physics system to collide, the node collision will treat the bones as spherical nodes, the rod collision will treat the bones between nodes as rods for collision, and the overall collision will calculate both at the same time, note that this option will be in the Causes subtle motion differences under multithreading.
* **Smooth Time**:A buffer used to smooth out deltatime per frame.
* **Optimize T**:一个向内部物理传参的示例参数,注意该选项为实验性选项
* **时间比率**:调整物理模拟的单位时长,注意该选项为实验性选项
* **风力**:提供一个简单的风力变化
* **是否绘制所有辅助线**:绘制当前所有的物理组件的gizmo
*** 
**当Unity处于Runtime当中时(蓝色)**:
* **所有节点坐标**:所有被搜索到的物理骨骼.
* **所有碰撞体坐标**:当前所有搜索到的潜在碰撞体,组件会自动计算可能的边界(bounds),并通过访问untiy内置物理系统,提取出被标记的潜在的碰撞体进行计算.
* **重置所有节点位置**:重置当前物理系统所有节点位置与旋转,使其恢复为初始的样子.
* **重置所有节点数据并重新运行**:重置当前物理系统所有节点位置与旋转,释放当前物理内核并重新导入物理组件数据.当你需要切换物理效果或者强制更新时调用此方法.
* **碰撞体大小**:快速调整检测范围内标记的潜在的碰撞体的大小,**此更改不会被保存到Editor中**
* **是否在多线程运行**:是否采用unity job 提供的多线程系统进行异步运行,该选项会带来一些不稳定的运动干扰,并极大提高性能.
* **并行模式**:是否采用unity job 提供的多线程系统进行并行运行,该选项会带来更多不稳定的运动干扰,并极大极大提高性能.
* **更新模式**:选择物理更新的执行方法,提供Update更新,FixedUpdate更新,LateUpdate更新,其中LateUpdate采用UnscaledTime进行更新.
* **平滑时间**:用于平滑每一帧时间变化的缓冲.
* **时间比率**:调整物理模拟的单位时长,注意该选项为实验性选项
* **轨迹优化**:一个向内部物理传参的示例参数,注意该选项为实验性选项
* **风力**:提供一个简单的风力变化
* **是否绘制所有辅助线**:绘制当前所有的物理组件的gizmo和内部物理系统的Gizmo,包括: 所有骨骼, 所有节点,所有识别到的碰撞体的AABB,所有物理系统内的所有节点

## ADB Collider Generate Tool
![image](https://s1.ax1x.com/2022/07/27/vpVUVf.png)  
- ADB Chain Runtime Controller 用于自动识别人型Avatar,并创建覆盖角色全身的碰撞体.  
- 该组件会自动读取已经生成的物理骨骼数据,并根据其是否在碰撞体内,动态调整生成的碰撞体大小.  
- 该组件会生成15个碰撞体.  
- 该组件可能并不准确,你需要进行调整.  

### 参数介绍
* **碰撞体列表**:识别/生成的碰撞体列表,双击可以访问其碰撞体
* **刷新/识别碰撞体**: 检测当前gameobjet或其子物体上有ADBColliderReader脚本,或者根据avatar生成对应的collider.
* **自动生成全身碰撞体** :勾选之后,刷新碰撞体按钮变为生成碰撞体按钮.处于安全考虑,当当前gameobjet或其子物体上有ADBColliderReader脚本(ADB碰撞体标记)时不会出现该选项.  
* **生成的碰撞体为trigger** :勾选之后,所有生成的碰撞体会设置成isTrigger.
* **以所有节点作为参照** :勾选之后会采用所有识别到的节点估计碰撞体大小,不勾选则会采用所有的固定节点(fixedpoint)估计碰撞体大小.
* **生成手指** :勾选之后,所有生成的左右手手指的精细碰撞体(16x2)
* **删除所有生成的碰撞体** :删除碰撞体列表内的所有碰撞体.
* **包括不是自动生成的碰撞体** :删除内gameobjet或其子物体上有ADBColliderReader脚本及其引用的碰撞体.

## ADB Collider Reader
- ADB Collider Reader组件是一个用于标记可以被ADB物理识别的Unity碰撞体的组件.   
- ADB Collider Reader标记的碰撞体将会与ADB物理系统进行交互.  
- 所有ADB Collider Reader将会在FixedUpdate更新数据.
- 碰撞体只有在被ADB Chain Runtime Controller的检测范围内才会对其物理系统内的.
- 处于安全考虑,一个gameobject上你应当只能有一个碰撞体和一个该脚本.  

* **标记的碰撞体** : 被标记成ADB物理系统可识别的碰撞体.
* **标记只读** : 被标记的碰撞体将不会每帧更新其长度/半径/种类等属性,该选项可以提高性能.
* **标记静态** : 被标记的碰撞体将不会每帧更新其位置/旋转/性能,该选项可以提高性能.
* **碰撞体功能** :选择该碰撞体的不同物理效果 
1. 碰撞体-向外排斥:这是一个标准的碰撞体.
2. 碰撞体-约束在内:将会**强制**将所有的物理节点约束在其内部.
3. 立场-向外排斥:提供一个向外排斥的力,你可以用其做一些有趣的效果.
4. 立场-约束在内:提供一个向内约束的力,你可以用其做一些有趣的效果.

* **碰撞体属性** : 有点类似于unity的mask属性,只有与物理骨骼的物理设置存在相同mask才会发生碰撞,该选项可以提高性能/做一些复杂的物理效果.

## ADB Physics Setting
![image](https://s1.ax1x.com/2022/07/27/vpVaa8.png)  
- ADB Physics Setting 是一个以scriptObject保存在本地的物理设置文件,提供在生成物理骨骼时的物理设置参数,在Resource/Setting下面可以找到一部分示例参数.
- ADB Physics Setting 可以通过右键/Create/ADB/ADB Setting进行创建.   
- ADB Physics Setting 的参数列表很长,但是大多数用不上.  
- ADB Physics Setting 包含了节点设置,节点与节点之间的骨骼设置,以及一些其他的参数.  
- ADB Physics Setting 包含了值与曲线的切换,曲线将会按照节点广度搜索标记的深度比例从0-1进行赋值.  
- Runtime下对ADB Physics Setting 做的修改将会被保存.

### 参数介绍
#### 节点设置
* **创建副本**:创建一个当前物理设置的副本.
* **重力系数值**:调整重力对骨骼产生的速度与加速度.
* **位移刚性系数值**:调整骨骼回到初始位置的力量,即施加一个强迫其回到原始位置的力.
* **夹角刚性系数值**:调整骨骼朝向与初始朝向的夹角的允许范围,当设置为0时,两者之间夹角为从0-180,当设置为1时,两者之间夹角为0.
* **弹性值**:调整骨骼回到初始角度的力量.即施加一个强迫其回到原始角度的力.
* **弹性速度值**:调整弹性值所产生的速度.
* **长度限制力系数值**:保持来自父子关系节点之间的距离不变的力的大小.
* **怠速值**:调整所速度在每帧迭代之后衰减的值.
* **位移减少值**:对所有的骨骼增加一个来自角色移动产生的位移的距离补偿百分比,这会减少骨骼对位移的敏感性.
* **速度增加值**:对所有的骨骼增加一个来自角色移动产生的位移的速度增益百分比,这会增加骨骼对位移的敏感性.
* **摩擦力值**:当骨骼发生碰撞时,速度减少的百分比.
* **附加力系数值**:来自风力,或者调用Addforce施加的力对物理节点造成的影响.
* **节点碰撞体积半径**:骨骼的物理碰撞半径
#### 杆件设置
**开启任意杆件**:在两个骨骼之间生成一个杆件,杆件将会产生一个避免其过长或者过短的力.
* **垂直相邻杆件**:两个上下分布的并相邻的节点之间将会产生一个杆件
* **水平相邻杆件**:两个水平分布的并相邻的节点之间将会产生一个杆件
* **网状分布杆件**:两个对角分布的并相邻的节点之间将会产生一个杆件
* **垂直相间杆件**:两个垂直分布的并间隔一个节点之间将会产生一个杆件
* **水平相间杆件**:两个水平分布的并间隔一个节点之间将会产生一个杆件
* **放射分布杆件**:固定节点与其每个子节点之间将会产生一个杆件

**允许杆件碰撞**:允许杆件具有物理体积,体积为两端骨骼半径的平均值.  
**允许首尾衔接**:如果否,则水平的最后一个骨骼与第一个骨骼之间的杆件产生的力为0,即不会形成一个闭环,使用于穿模很严重的情况  
**杆件范围**:杆件长度允许的范围,在这个范围内不会产生力.  
**拉伸值/收缩值**:杆件由于拉伸/收缩产生的力的系数.  

#### 其他设置
* **生成虚拟节点**:在最末端创建一个不存在的骨骼,用于驱动上一级骨骼的旋转,适用于没有子节点或者末端但需要旋转的骨骼.
* **允许虚拟节点生成其他杆件**:允许不存在的骨骼与其他骨骼通过杆件链接,默认与父骨骼以垂直相邻的杆件链接.
* **虚拟杆件长度**:不存在的骨骼与父节点之间的长度.
* **强制末端朝下**:不存在的骨骼将朝下生成,默认以上一级骨骼的朝向.
* **自动计算节点质量**:自动计算每一个节点的质量,请不要勾选此选项.
* **质量曲线**:用于控制每一个节点的质量的曲线
* **重力**:重力方向
* **固定节点是否冻结旋转**:固定的骨骼将不会发生旋转.
* **接收以下种类的碰撞体**:类似于Mask,被标记的collider上同样也有一个该属性,与其有相同选项将会参与计算,用于提高性能与制作一些复杂物理效果.

# Automatic Dynamic Bone 一些小技巧
1. 你可以在runtime模式下调整物理效果,并保存下来,只需要再修改物理设置之后按下"重置所有节点数据并重新运行"按钮即可.
2. 如果你发现骨骼震颤,有可能是因为碰撞体卡住,也有可能是因为物理参数出现冲突.
3. 绝大部分inspector的参数都是可以双击访问的,你可以用它快速定位你的物理设置文件.
4. 你可以把已经制作好物理效果的物体制作成prefab,它仍然能够保留一部分物理效果,即使你移除物理设置文件,或者不是在你的电脑上.
5. 优化的小技巧:关闭jobs debugger,打开burst的enable complication并关闭Native debug mode,ADB Chain Runtime Controller中使用并行模式.

# 目前已知的问题
1. 不支持物理骨骼/碰撞体非等倍率的缩放