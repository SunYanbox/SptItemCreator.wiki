## ammoType可用的值

- `bullet`
- `buckshot`
- `grenade`

本属性用于弹药，具体含义如下：

- `bullet`：**子弹**
- `buckshot`：**铅弹**（霰弹枪用的弹丸）
- `grenade`：**手榴弹**

**示例**

```jsonc
{
	"_id": "54527ac44bdc2d36668b4567",
    "_name": "patron_556x45_M855A1",
    "_parent": "5485a8684bdc2da71d8b4567",
    "_type": "Item",
    "_props": {
        "ammoType": "bullet"
        // 其他属性在此次省略
    }
}
```

## caliber(口径)可用的值

- `9mm_PM`
- `Caliber9x18PM`
- `Caliber9x19PARA`
- `Caliber9x21`
- `Caliber9x33R`
- `Caliber9x39`
- `Caliber30x29`
- `Caliber545x39`
- `Caliber556x45NATO`
- `Caliber57x28`
- `Caliber12g`
- `Caliber762x25TT`
- `Caliber762x51`
- `Caliber762x39`
- `Caliber762x54R`
- `Caliber40mmRU`
- `Caliber40x46`
- `Caliber46x30`
- `Caliber725`
- `Caliber762x25TT`
- `Caliber20g`
- `Caliber127x55`
- `Caliber127x108`
- `Caliber366TKM`

**示例**

```json
{
    "_id": "67446fdd752be02c220f27b3",
    "_name": "patron_725",
    "_parent": "677ae5df4be46b83620bf055",
    "_type": "Item",
    "_props": {
        "Caliber": "Caliber725",
        // 省略其他属性
    }
}
```

```json
{
    "_id": "660137ef76c1b56143052be8",
    "_name": "patron_20x70_slug_dg",
    "_parent": "5485a8684bdc2da71d8b4567",
    "_type": "Item",
    "_props": {
      "Caliber": "Caliber20g",
      // 省略其他属性
    }
}
```

## tracerColor(曳光弹颜色)可用的值

- `red`
- `tracerRed`
- `yellow`
- `tracerYellow`
- `green`
- `tracerGreen`

**示例**

非曳光弹：

```json
{
    "_id": "54527a984bdc2d4e668b4567",
    "_name": "patron_556x45_M855",
    "_parent": "5485a8684bdc2da71d8b4567",
    "_type": "Item",
    "_props": {
      "Tracer": false,
      "TracerColor": "red",
      "TracerDistance": 0,
      // 省略其他属性
    }
}
```

曳光弹：

```json
{
    "_id": "573603c924597764442bd9cb",
    "_name": "patron_762x25tt_T_Gzh",
    "_parent": "5485a8684bdc2da71d8b4567",
    "_type": "Item",
    "_props": {
      "Tracer": true,
      "TracerColor": "tracerRed",
      "TracerDistance": 0.5,
      // 省略其他属性
    }
}
```

```json
{
    "_id": "5a608bf24f39f98ffc77720e",
    "_name": "patron_762x51_M62",
    "_parent": "5485a8684bdc2da71d8b4567",
    "_type": "Item",
    "_props": {
      "Tracer": true,
      "TracerColor": "green",
      "TracerDistance": 0,
      // 省略其他属性
    }
}
```

数据与示例整理自[ammo.json](https://github.com/SunYanbox/SptItemCreator/blob/master/Classification/ammo.json)文件