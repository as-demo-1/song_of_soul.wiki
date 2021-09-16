### 技术背景
* ScriptableObject 在runtime会保存，但关闭游戏后，会重置回初始状态，需要另外写入保存数据
* 使用GUID保存数据，GUID全局唯一，保证重名也不会重复
* 对于运行时动态物体，使用unity插件GuidComponent获取GUID
* 工作流程：
> * 先将Save中的数据转换为Json
> * 将Json写入指定目录下的文件中
> * 读取时将文件中的Json读取到内存中
> * 将Json中的数据赋值给Save
### 结构
![](https://github.com/IsaacJade/IMGLink/blob/master/SaveSystem.png)
### 拓展性
* 需要新增存储数据时，先在Save类中增加对应的field
* 在SaveSystem中新增调用接口
> 1. 存什么数据？
> 2. 什么时候存数据？
> 3. 什么时候读数据？