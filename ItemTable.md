### 如何创建道具表
选择菜单importer / items 选择excel文件，点击生成so文件
```
如果想要删除多余的so文件，则需要先删除相应道具的行数，再选择excel文件，最后点击清理so文件
```

### 如何使用

```
// ---初始化道具表---
// 实际该方法为空方法，第一次调用ItemTableSystem.Instance则会自动将文件加载到内存
ItemTableSystem.Instance.Init();
// ---获取全部道具---
ItemTableSystem.Instance.GetAllItems();
// ---获取id为30100001的道具---
ItemTableSystem.Instance.GetOneItemByID("30100001");
// ---获取分类为01的道具---
ItemTableSystem.Instance.GetItemsByType("01");
```