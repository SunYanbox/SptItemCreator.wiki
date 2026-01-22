## [货币 Tpl Id](https://github.com/sp-tarkov/server-csharp/blob/main/Libraries/SPTarkov.Server.Core/Models/Enums/Money.cs)

```C#
public record Money()
{
  public static readonly MongoId ROUBLES = new MongoId("5449016a4bdc2d6f028b456f");
  public static readonly MongoId EUROS = new MongoId("569668774bdc2da2298b4568");
  public static readonly MongoId DOLLARS = new MongoId("5696686a4bdc2da3298b456a");
  public static readonly MongoId GP = new MongoId("5d235b4d86f7742e017bc88a");
}
```

## [商人Id](https://github.com/sp-tarkov/server-csharp/blob/main/Libraries/SPTarkov.Server.Core/Models/Enums/Traders.cs)

```C#
namespace SPTarkov.Server.Core.Models.Enums;

public static class Traders
{
  public static MongoId PRAPOR = new MongoId("54cb50c76803fa8b248b4571");
  public static MongoId THERAPIST = new MongoId("54cb57776803fa99248b456e");
  public static MongoId FENCE = new MongoId("579dc571d53a0658a154fbec");
  public static MongoId SKIER = new MongoId("58330581ace78e27b8b10cee");
  public static MongoId PEACEKEEPER = new MongoId("5935c25fb3acc3127c3d8cd9");
  public static MongoId MECHANIC = new MongoId("5a7c2eca46aef81a7ca2145d");
  public static MongoId RAGMAN = new MongoId("5ac3b934156ae10c4430e83c");
  public static MongoId JAEGER = new MongoId("5c0647fdd443bc2504c2d371");
  public static MongoId LIGHTHOUSEKEEPER = new MongoId("638f541a29ffd1183d187f57");
  public static MongoId BTR = new MongoId("656f0f98d80a697f855d34b1");
  public static MongoId REF = new MongoId("6617beeaa9cfa777ca915b7c");
}
```

## [handbookParentId 可选Id与对应类型](https://github.com/sp-tarkov/server-csharp/tree/main/Libraries/SPTarkov.Server.Assets/SPT_Data/database/locales/global)

```json
{
  "5b47574386f77428ca22b2ed": "能源物品",
  "5b47574386f77428ca22b2ee": "建筑材料",
  "5b47574386f77428ca22b2ef": "电子产品",
  "5b47574386f77428ca22b2f0": "日常用品",
  "5b47574386f77428ca22b2f1": "贵重物品",
  "5b47574386f77428ca22b2f2": "易燃物品",
  "5b47574386f77428ca22b2f3": "医疗用品",
  "5b47574386f77428ca22b2f4": "其他",
  "5b47574386f77428ca22b2f6": "工具",
  "5b47574386f77428ca22b32f": "面部装备",
  "5b47574386f77428ca22b330": "头部装备",
  "5b47574386f77428ca22b331": "眼部装备",
  "5b47574386f77428ca22b335": "饮品",
  "5b47574386f77428ca22b336": "食物",
  "5b47574386f77428ca22b337": "药品",
  "5b47574386f77428ca22b338": "急救包",
  "5b47574386f77428ca22b339": "创伤处理",
  "5b47574386f77428ca22b33a": "注射器",
  "5b47574386f77428ca22b33b": "子弹",
  "5b47574386f77428ca22b33c": "弹药包",
  "5b47574386f77428ca22b33e": "交换用物品",
  "5b47574386f77428ca22b33f": "装备",
  "5b47574386f77428ca22b340": "给养",
  "5b47574386f77428ca22b341": "情报物品",
  "5b47574386f77428ca22b342": "钥匙",
  "5b47574386f77428ca22b343": "地图",
  "5b47574386f77428ca22b344": "医疗物品",
  "5b47574386f77428ca22b345": "特殊装备",
  "5b47574386f77428ca22b346": "弹药"
}
```



英文版：

```json
{
  "5b47574386f77428ca22b2ed": "Energy elements",
  "5b47574386f77428ca22b2ee": "Building materials",
  "5b47574386f77428ca22b2ef": "Electronics",
  "5b47574386f77428ca22b2f0": "Household materials",
  "5b47574386f77428ca22b2f1": "Valuables",
  "5b47574386f77428ca22b2f2": "Flammable materials",
  "5b47574386f77428ca22b2f3": "Medical supplies",
  "5b47574386f77428ca22b2f4": "Others",
  "5b47574386f77428ca22b2f6": "Tools",
  "5b47574386f77428ca22b32f": "Facecovers",
  "5b47574386f77428ca22b330": "Headgear",
  "5b47574386f77428ca22b331": "Eyewear",
  "5b47574386f77428ca22b335": "Drinks",
  "5b47574386f77428ca22b336": "Food",
  "5b47574386f77428ca22b337": "Pills",
  "5b47574386f77428ca22b338": "Medkits",
  "5b47574386f77428ca22b339": "Injury treatment",
  "5b47574386f77428ca22b33a": "Injectors",
  "5b47574386f77428ca22b33b": "Rounds",
  "5b47574386f77428ca22b33c": "Ammo packs",
  "5b47574386f77428ca22b33e": "Barter items",
  "5b47574386f77428ca22b33f": "Gear",
  "5b47574386f77428ca22b340": "Provisions",
  "5b47574386f77428ca22b341": "Info items",
  "5b47574386f77428ca22b342": "Keys",
  "5b47574386f77428ca22b343": "Maps",
  "5b47574386f77428ca22b344": "Medication",
  "5b47574386f77428ca22b345": "Special equipment",
  "5b47574386f77428ca22b346": "Ammo"
}
```

