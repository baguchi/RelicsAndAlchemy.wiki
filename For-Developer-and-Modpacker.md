# Custom Material(Datapack)


This page contains instructions on how to write a custom materials

## Directory

to make that, add json file to under the ```data/<modid>/relics_and_alchemy/alchemy_material``` folder

## Template

```
{
  "item": "namespace:your_item",
  "power": 1.25,
  "hardness": 3.5,
  "toughness": 1.2,
  "power_balance": 1.2,
  "alchemy_element": [
  ]
}
```

## Elements

Required:
* item: Set the what Item affect
* alchemy_element: Set the Alchemy Element. If you want see the Alchemy Element. go to the alchemy Element page

Optional:
* power: The overall power of alchemy. also used Alchemy Ingot Attack Increase
* hardness: this make how harder to mob.
* toughness: This make how toughness affected "golem". (Only affected golem)