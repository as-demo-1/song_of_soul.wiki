# layer分层
![](https://github.com/Iambananayeah/first/blob/master/layerWiki_Pictures/layer.png?raw=true)
# 碰撞矩阵
![](https://github.com/Iambananayeah/first/blob/master/layerWiki_Pictures/collider%20matrix.png?raw=true)
# 分层说明
  - Default
  - TransparentFX
  - Ignore Raycast
  - 
  - Water
  - UI

以上为系统默认layer，不需要分层的物体使用Default层。
***
  - Ground  地面层，大部分有碰撞的场景物体都在此层。
  - Rope  绳子，用于攀爬。
  - Attackable  可被玩家攻击的物体，也可与地面层交互。例如掉落尖刺，电梯机关。
  - 
  - 
  - 
  - 
  - 
  - Player 玩家层，决定玩家的碰撞对象。
  - Enemy 敌人层，决定敌人的碰撞对象。
  - 
  - 
  - 
  - 
***
下方为伤害判定层，仅用于伤害判定。所有用于判定伤害的trigger，应该处于下面的layer之一。例子：Enermy需要处于EnermyDamager的trigger，才能对玩家造成伤害。
  - PlayerDamager 玩家攻击层，对象有Enermy,Attackable,ground。
  - PlayerBulletDamager  玩家远程攻击层，目前对象仅有Enermy。
  - MidDamager  场景伤害层，对象有玩家和敌人。例子：尖刺。
  - EnemyDamager  敌人伤害层，对象仅有玩家。

damager的伤害判定以onTriggerEnter作为基础。将游戏的damager分为多个layer的目的和优点：1.不在onTriggerEnter中重复判断目标是否为攻击对象。（即通过layer检测的目标一定是攻击对象）。2.每个damager只需要确定layer，不需要手动设置layerMask确定伤害对象。3.damager和其他layer可以自由组合游戏物体，如Attackable,带上midDamager即为掉落尖刺，带上EnermyDamager即为可攻击的敌方子弹。
缺点：作为damager的trigger存在layer的限制，如果需要与伤害对象外的layer有交互，需要其他layer的碰撞体来实现。一般来说作为作为damager的trigger除了伤害判定之外，不做其他用途。
***
  - 
  - 
  - 
  - 
  - 
  - 
  - 