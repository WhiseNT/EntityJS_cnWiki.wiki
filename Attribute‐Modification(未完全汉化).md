# **属性修改概述** 📊

> EntityJS中的 **实体属性修改事件** 允许你自定义实体的生命值、伤害等属性.通过修改现有属性或添加新属性，可以对实体行为和游戏机制进行更精细的控制.

---

## 主要特点 🌟

<table>
  <tr>
    <td><strong>🔧 属性修改</strong></td>
    <td>可以调整生命值、伤害和速度相关的属性,以满足需要.</td>
  </tr>
  <tr>
    <td><strong>🔄 兼容性</strong></td>
    <td>同时适用于原版生物和EntityJS创建的自定义实体</td>
  </tr>
  <tr>
    <td><strong>🛠️ Debugging & Inspection</strong></td>
    <td>检查实体属性,查看其默认值,并相应地进行调整.</td>
  </tr>
</table>

---

## 属性脚本例 📜

```javascript
//attributes Startup Script
EntityJSEvents.attributes(event => {
    /**
     * 虽然实体构建器预置了默认属性,但你可以
     * 在此处添加你自定义属性,用以更好地控制实体的属性
     * 这也同样适用于修改现有怪物(mob)的属性,例如本例我们正在修改的属性:
     * 悦灵的最大生命值
     */
    event.modify('minecraft:allay', attribute => {
        //覆写悦灵的最大生命值,设置为30
        attribute.add("minecraft:generic.max_health", 30)
    })
    //你可以通过下述代码输出实体可能已经具有的属性
    event.getAttributes('allay').forEach(attribute => {
        console.log(`Allay Attribute: ${attribute.descriptionId}: ${attribute.defaultValue}`)
    })
    // 下句可以以列表形式输出所有能够通过此事件修改属性的实体类型,
    console.log(event.getAllTypes())
})
```
