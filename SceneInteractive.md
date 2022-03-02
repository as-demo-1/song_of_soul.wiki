## 场景交互wiki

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
