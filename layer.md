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
  - Gear  机关，一般只与玩家的攻击交互，例如电梯机关。
  - DamableBullet  可摧毁的子弹，例如掉落尖刺，可以与玩家攻击和地面层交互。
  - 
  - 
  - 
  - 
  - Player
  - Enemy
  - 
  - 
  - 
  - 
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