# CharacterController

## 简介

  角色控制以PlayerController类为核心。主要框架为每次update时，从PlayerInput获取输入，在PlayerAnimatorParamsMapping类中将玩家的输入映射到Animator中的对应参数。同时玩家的其他状态参数，如跳跃剩余次数、能否使用某能力等，也将被映射到Animator中，由以上参数决定玩家的Animator状态。本项目习惯将玩家状态称为state，将类似“能否跳跃”这类标志称为statu。控制玩家需要动画和逻辑状态的统一，例如播放冲刺动画时玩家应同时处于有向前速度的state且不能跳跃的statu。可以认为Animator状态机就是玩家的状态机，当玩家的Animator切换到某状态后，其在逻辑上也要处于对应的状态（具体的state行为在类PlayerStatesBehaviour中，statu在类PlayerStatusDic中详细说明）。逻辑状态的对应切换由State Machine Behavior（SMB，另有文档说明）来完成。逻辑状态的代码在LaterUpdate中执行。

***

## PlayerController
PlayerController是控制player的主要门户，由此类直接访问玩家的刚体组件，其他类访问玩家刚体必须通过封装后的方法。其他类也主要通过PlayerController传递信息。

### PlayerAnimatorStatesControl
对animator的控制进行管理。SMB调用其ChangePlayerState方法来同步玩家的动画和逻辑状态。State会映射至animator的parameters中，控制animator的切换。

###  PlayerStatesBehaviour
对玩家逻辑状态的控制，目前已重构为Dictionary<EPlayerState,PlayerAction>模式，在各个玩家状态（PlayerState）start、update、end时执行对应逻辑。如需添加新的玩家的逻辑行为，请在enum EPlayerState中增加新的枚举，对应行为逻辑类应该继承PlayerAction，然后在初始化时添加到字典中。PlayerAction的子类写在PlayerStateActions__文件中。

### PlayerAnimatorParamsMapping
主角新增animator上的parameter时请同时写在此处，并且建立正确的同步映射。一般来说，玩家按键的输入在每次update中都进行参数的映射，而例如“跳跃剩余次数”这类参数则在其每次被写入后同步到Animator。

### PlayerStatusDic
主角一些行为状态status（区别于主角的state），表示玩家能否使用某能力。statu更新后将同步到Animator的对应参数中。
* 如需要新增flag请在枚举中添加，并在构造函数中初始化；
* SMB通过SetPlayerStatusFlag方法改变statu，例如在冲刺时禁用跳跃。一些组件如黏胶也调用该方法；
* PlayerStatusFlag类中的status值为statuFlag && buffFlag && LearnFlag。statuFlag为主观标志，例如在攻击时短暂不能进行下一次攻击，则更改前者为false。黏胶等客观因素更改buffFlag。LearnFlag表示玩家是否已经习得了该技能。PlayerStatusFlagWithMana为增加了法力消耗判定的子类；


***
## CharacterMoveControl
控制主角在地面和空中移动时的加速与减速。利用该类的实例化对象，维护一个当前的移动速度值，并与最大值之间插值计算角色的移动速度。达到控制主角移动速度的效果
* 在构造函数中配置整体的移动加减速数值；
* 可以动态改变主角的加速减速，比如在雪地里打滑的效果就是减少主角当前的减速时对移动速度值的减少因子；
* 可以控制主角某些行为下开始移动的速度。比如转身从最大速度的50%开始加速。
具体调用请查看注释或者参考写好的移动控制方法。
