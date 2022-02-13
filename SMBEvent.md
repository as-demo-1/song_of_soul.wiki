# PlayerSMBEvents 
PlayerSMBEvents为Animator中使用的SMB，其继承于unity的StateMachineBehaviour，所以可以被添加至animator的state上作为animator运行至此state上时触发一些行为。
在PlayerSMBEvents上配置SMBEvent（相当于是state上的动画事件），利用此机制同步玩家的动画和逻辑状态。

## 使用方法
1. 在主角的animator的state上的inspector窗口下添加行为，选择PlayerSMBEvents；
2. 在界面上配置字段，用于控制主角的行为切换；


### 注意：
* 大部分情况下，主角animator上每一个state都应该在SMBStateData中配置一个state，时间为零。作为主角animator进入此动画时的主角行为状态；
* PlayerSMBEvent的时间点是动画的normalizedtime。
* 修该类名会使该类上所有序列化数据丢失。

 ![](https://github.com/Iambananayeah/first/blob/master/SMBWiki_Pcitures/PlaySMBEvents.png)

# SMBEvent和SMBEventTimeStamp
* SMBEvent是PlayerSMBEvents上的动画事件的抽象基类，SMBEventTimeStamp继承于SMBEvent，意思是时间点事件，在state运行至相应的时间点时触发事件；
* 如需要拓展更多事件。继承SMBEventTimeStamp并实现事件触发时的行为接口后，在PlayerSMBEvents类里添加该类事件的list并加入初始化函数中；

# Animator和主角的行为控制
利用animator的动画切换和SMBEvent，来共同控制主角的行为。思路为：
1. animator上的SMBEvent，切换控制类中的主角的state字段来表示主角不同的状态，最后在行为类中处理不同状态下的行为；注意主角同时只能有一个state；
2. animator上实时映射玩家的输入按键为parameters，作为控制动画切换的一部分条件；
3. animator上的SMBEvent，修改控制类中的主角的status字段，提供一种额外的控制动画切换的条件；
4. 另外的一些主角的状态属性，比如速度，是否落地，二段跳剩余次数等，映射为parameters作为控制动画切换的一部分条件。

所有的需要控制主角动画切换的建议全部映射为parameters，但是也要考虑数量和animator的连线，避免成为蜘蛛网。


