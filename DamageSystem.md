# 伤害系统介绍
该文档会随着进度更新，上次更新时间：2021.9.24

伤害系统由两个基类组成：Damager和Damageable(为避免名字过长缩写为Damable)

Damager能够造成伤害，绑定在特定layer，有trigger的游戏物体上（关于特定layer请查看layer Wiki），使用onTriggerEnter2D（）进行伤害判定。

Damable能够响应伤害，绑定在能够与damager layer互动，有collider（trigger）的游戏物体上，collider大小即为受击判定范围。

接下来对二者的框架进行大概介绍，细节请参考具体代码及其注释。

## Damager类图
![](https://github.com/Iambananayeah/first/blob/master/DamageWiki_pics/Damage%20r.png?raw=true)

## Damable类图
![](https://github.com/Iambananayeah/first/blob/master/DamageWiki_pics/Damable%20.png?raw=true)

## Damager介绍

### DamagerBase
Damager的抽象基类，这是DamagerBase中的OnTriggerEnter2D（）方法，若无必要，这个方法不会在子类中重写。
``` 
protected virtual void OnTriggerEnter2D(Collider2D collision)//根据gameobjrect的layer和project setting 确定哪些layer参与碰撞
    {
        if(!canDamage)
        {
            return;
        }
        DamageableBase damageable = collision.GetComponent<DamageableBase>();//只有拥有Damageable组件的collider受攻击
        if (damageable )
        {
            if (!ignoreInvincibility && damageable.invulnerable)
            {
                return;
            }
            damageable.takeDamage(this);
            makeDamage(damageable);

        }
    }
```
注意，上面的 damageable.takeDamage(Damager d)和 damager.makeDamage(Damageable d)两个方法分别决定了damable受到伤害时的效果、damager造成伤害时的效果。子类主要通过重写这两个方法来实现多态。

### Damager
重写makeDamage方法为空，只造成伤害，无其他效果。

### TwoTargetDamager
makeDamage方法同Damager，重写了getDamage方法，用于对两个不同的目标返回两个伤害。例如尖刺，对玩家造成一点伤害但秒杀怪物。

### RebornDamager
重写makeDamage方法，对特定layer造成伤害后将其送到重生点。例子：尖刺。

## Damable介绍

### DamageableBase
Damable的抽象基类

### Damable
重写takeDamage方法，受到攻击后触发受击效果。

### LfitMoveButton
电梯内部控制上下移动的开关，由玩家攻击触发。重写takeDamage方法，在父类基础上新增对电梯的指令。

### LiftFloorGear
电梯在各个楼层的开关，与上同理。

### HpDamable
拥有生命值及其相关方法，重写takeDamage方法，在父类基础上减少生命值、被击退等等。

### InvulnerableDamable
重写takeDamage方法，在父类基础上新增受击后一段时间无敌。

### OneDirectDamable
重写takeDamage方法，只收到一个方向的伤害，对不同方向的伤害可以有不同反应。例子：单向门，特殊怪物。