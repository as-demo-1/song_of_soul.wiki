# 伤害系统介绍
伤害系统由两个基类组成：Damager和Damageable(为避免名字过长缩写为Damable)
Damager能够造成伤害，绑定在特定layer，有trigger的游戏物体上。（关于特定layer请查看layer Wiki），trigger大小即为伤害范围。
Damable能够响应伤害，绑定在能够与damager layer互动，有collider（trigger）的游戏物体上，collider大小即为受击判定范围。
# Damager类图
