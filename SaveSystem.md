### 技术背景
* ScriptableObject 在runtime会保存，但关闭游戏后，会重置回初始状态，需要另外写入保存数据
* 使用GUID保存数据，GUID全局唯一，保证重名也不会重复
* 对于运行时动态物体，使用unity插件GuidComponent获取GUID
### 结构
