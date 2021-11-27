# CharacterController

## 简介

包含了MovementScript，PlayerClimbController和PlayerController

实现了对角色的基础控制要求

## MovementScript

​	基础移动类，对数据做运算并返回结果。

## PlayerClimbController

​	角色攀爬控制类，对攀爬状态进行判断和实现攀爬功能

***

## PlayerController
PlayerController是控制player行为以及动画切换的类，与player动画切换，行为控制，角色功能的相关的在此类中控制或者调用。

### PlayerAnimatorStatesControl
animator上的SMBEvent事件在此类中进行一些逻辑控制，比如主角idle状态下可走跑攻击。State后续会映射至animator的parameters中，控制animator的切换。

###  PlayerStatusBehaviour
主角的animator行为控制写在此处，新增state行为可以在enum中增加，并在animator上配置字段控制行为的切换。最后在相应的函数中写出对该state下主角行为的控制。

### PlayerAnimatorParamsMapping
主角新增animator上的parameter时请写在此处，并写下控制代码。比如说按键或者status状态

### PlayerStatusDic
主角一些行为状态status（区别于主角的state），可以理解为主角的一些flag比如攻击状态中设置硬直的flag。最终将会映射至animator上并控制动画切换
* 如需要新增flag写在构造函数中；
* 可在animator的PlayerSMBEvents上配置此字段；
* 考虑将其与主角的state一起，共同控制主角动画的切换。


***
## CharacterMoveControl
控制主角在地面和空中移动时的加速与减速。利用该类的实例化对象，维护一个当前的移动速度值，并与最大值之间插值计算角色的移动速度。达到控制主角移动速度的效果
* 在构造函数中配置整体的移动加减速数值；
* 可以动态改变主角的加速减速，比如在雪地里打滑的效果就是减少主角当前的减速时对移动速度值的减少因子；
* 可以控制主角某些行为下开始移动的速度。比如转身从最大速度的50%开始加速。
具体调用请查看注释或者参考写好的移动控制方法。
