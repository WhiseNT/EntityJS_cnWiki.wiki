# **实体构建器概述** 🏗️

> 这些用于各种Minecraft Mob的构建器在启用或禁用内置目标和行为方面提供了灵活性,允许您自定义世界中实体的行为

---

## 实体注册案例 📜

> 下面的脚本展示了如何基于现有的Minecraft Mob来注册自定义实体.虽然模型和材质未包含在内,但你可以使用Blockbench的CEM Entity插件来处理.

```js
// 实体注册例
StartupEvents.registry('entity_type', event => {
    event.create('custom_zombie', 'minecraft:zombie') // 基本的 Zombie 实体
    event.create('custom_allay', 'minecraft:allay') // 基本的 Allay 实体
    event.create('custom_axolotl', 'minecraft:axolotl') // 基本的 Axolotl 实体
    event.create('custom_bat', 'minecraft:bat') // 基本的 Bat 实体
    event.create('custom_bee', 'minecraft:bee') // 基本的 Bee 实体
    event.create('custom_blaze', 'minecraft:blaze') // 基本的 Blaze 实体
    event.create('custom_boat', 'minecraft:boat') // 基本的 Boat 实体
    event.create('custom_cat', 'minecraft:cat') // 基本的 Cat 实体
    event.create('custom_camel', 'minecraft:camel') // 基本的 Camel 实体 (1.20.1+)
    event.create('custom_chicken', 'minecraft:chicken') // 基本的 Chicken 实体
    event.create('custom_cow', 'minecraft:cow') // 基本的 Cow 实体
    event.create('custom_creeper', 'minecraft:creeper') // 基本的 Creeper 实体
    event.create('custom_dolphin', 'minecraft:dolphin') // 基本的 Dolphin 实体
    event.create('custom_donkey', 'minecraft:donkey') // 基本的 Donkey 实体
    event.create('custom_enderman', 'minecraft:enderman') // 基本的 Enderman 实体
    event.create('custom_evoker', 'minecraft:evoker') // 基本的 Evoker 实体
    event.create('custom_ghast', 'minecraft:ghast') // 基本的 Ghast 实体
    event.create('custom_goat', 'minecraft:goat') // 基本的 Goat 实体
    event.create('custom_guardian', 'minecraft:guardian') // 基本的 Guardian 实体
    event.create('custom_horse', 'minecraft:horse') // 基本的 Horse 实体
    event.create('custom_illusioner', 'minecraft:illusioner') // 基本的 Illusioner 实体
    event.create('custom_iron_golem', 'minecraft:iron_golem') // 基本的 Iron Golem 实体
    event.create('custom_panda', 'minecraft:panda') // 基本的 Panda 实体
    event.create('custom_parrot', 'minecraft:parrot') // 基本的 Parrot 实体
    event.create('custom_eye_of_ender', 'minecraft:eye_of_ender') // 基本的 Eye of Ender 实体
    event.create('custom_wither', 'minecraft:wither') // 基本的 Wither 实体
    event.create('custom_piglin', 'minecraft:piglin') // 基本的 Piglin 实体
    event.create("custom_slime", "minecraft:slime") // 基本的 Slime 实体
    event.create("custom_skeleton", "minecraft:skeleton") // 基本的 Skeleton 实体
    event.create("custom_wolf", "minecraft:wolf") // 基本的 Wolf 实体
    event.create("custom_trident", "minecraft:trident") // 基本的 ThrownTrident 实体
})
```

---

## 启用/禁用默认的实体Goal ⚙️

> 在注册实体时,你可以选择启用或禁用它们的默认目标和行为.默认情况下,目标是启用的,但如果需要更自定义的行为,你可以使用`.defaultGoals(false)`或`.defaultBehaviourGoals(false)`来禁用它们.

```js
// 禁用默认的实体Goal和行为
StartupEvents.registry('entity_type', event => {
    event.create('custom_zombie', 'minecraft:zombie')
        .defaultBehaviourGoals(false)
        .defaultGoals(false)
})
```

