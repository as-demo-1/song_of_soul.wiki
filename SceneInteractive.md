## 场景交互wiki

### 如何新增可交互物体？
1. 
* 创建NewInact/root 这个为场景节点
* 创建NewInact/container 这个为容器
* 创建NewInact/item 这个为物体

root 为场景的根，里面挂载物体的容器
container 为物体的容器，一个容器可以是一个存档点，一个npc，一对传送门
item 为物体，该物体挂载到container下面，item包括normal，target, this

将itenprefab拖到场景中，将刚才添加的item添加到inactContoller的itemSO处

2.
* 创建NewInact/Inactchild 里面的功能
* 目前实现了save存档，portal传送门，dialog对话，judge判断，fulltext全屏文本, drop掉落, move移动

#### 例子
比如创建一个可对话的npc，首先创建container和2个item，item分别为normal, target
将target的itemprefabpoint放在npc旁边，然后将normal放在npc的itenprefab
创建Newinact/dialog, Newinact/move, 将move放在normal，将dialog放在move的next
配置move的步数，配置dialog的对话
这样，点击w就可以移动到target的位置，然后触发对话了


# ------old-------
### 如何新增可交互物体？
1. 在路径Scripts/SceneInteractive/ScriptableObject/children创建so文件
```
    目前有四种物体
```
| 类型 | 说明 |
| --- | --- |
| NONE | 没有额外动作的功能性物体 |
| DIALOG | 会触发对话的NPC |
| JUDGE | 会弹出判断框进行选择的可交互物体 |
| FULLTEXT | 会弹出全屏文本框的可交互物体 |

    在这些类型的基础上可选择两种物体进行继承

| 类型 | 说明 |
| --- | --- |
| Single | 只有一种物体 |
| Multi | 存在多种物体 |

    例如传送门这种成对存在的物体就需要使用Multi类型

2. 创建并继承相应的文件之后，需要重写相应的类来对相应的方法进行调用

```
    // 初始化物体，可以挂载物体的MonoBehaviour
    protected override GameObject InitChild (InteractLoad)
```

```
    // 为物体的属性赋值
    protected override void SetField(GameObject go, InteractiveUnitBaseSO interactiveUnit, int index)
    protected override void SetField(GameObject go, InteractiveUnitBaseSO interactiveUnit)
```

```
    // 交互的生命周期，可通过回调base来实现异步
    protected override void BeforeInteract()
    protected override void DoInteract()
    protected override void AfterInteract()
    protected override void Finish()
```

3. 创建完成相应的so文件之后，需要创建具体的so物体，再挂载到interactContainer里面即可加载
