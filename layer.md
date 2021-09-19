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
  - PlayerDamager
  - PlayerBulletDamager
  - MidDamager
  - EnemyDamager
  - 
  - 
  - 
  - 
  - 
  - 
  - 