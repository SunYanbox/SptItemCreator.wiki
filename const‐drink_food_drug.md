## [effects_damage的键(只能用后面的整数)](https://github.com/sp-tarkov/server-csharp/blob/main/Libraries/SPTarkov.Server.Core/Models/Enums/DamageEffectType.cs)

这个属性(`effects_damage`)常用于饮品和药品

```c#
public enum DamageEffectType
{
  HeavyBleeding, // 0
  LightBleeding, // 1
  Fracture, // 2
  Contusion, // 3
  Intoxication, // 4
  LethalIntoxication, // 5
  RadExposure, // 6
  Pain, // 7
  DestroyedPart, // 8
}
```

#### 例子

**饮品**

```jsonc
// 物品item_food_purewater的effects_damage，可以移除辐射
"effects_damage": {
    "6": {
        "delay": 0,
        "duration": 0
    }
}
```

**药品**

```jsonc
// 物品morphine的effects_health，提供5min的止痛并移除挫伤
"effects_damage": {
    "3": {
        "delay": 0,
        "duration": 0,
        "fadeOut": 0
    },
    "7": {
        "delay": 0,
        "duration": 300,
        "fadeOut": 5
    }
}
```

## [effects_health的键(只能用后面的整数)](https://github.com/sp-tarkov/server-csharp/blob/main/Libraries/SPTarkov.Server.Core/Models/Enums/HealthFactor.cs)

这个属性(`effects_health`)用于饮品或者食物

```C#
public enum HealthFactor
{
  None = 0,
  Health = 1,
  Hydration = 2,
  Energy = 3,
  Radiation = 4,
  Temperature = 5,
  Poisoning = 6,
  Effect = 100, // 0x00000064
}
```

#### 例子

**饮品**

```jsonc
// 物品juice_army的effects_health，恢复8能量与30水分
"effects_health": {
    "3": {
        "value": 8
    },
    "2": {
        "value": 30
    }
}
```

**食物**

```jsonc
// 物品Crackers的effects_health，扣除5水分，恢复10能量
"effects_health": {
    "3": {
        "value": 10
    },
    "2": {
        "value": -5
    }
}
```

