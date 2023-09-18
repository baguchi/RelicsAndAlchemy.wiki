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
* alchemy_element: Set the Alchemy Element. If what element you can set. see the Element List

Optional:
* power: The overall power of alchemy. also used Alchemy Ingot Attack Increase
* hardness: this make how harder to mob.
* toughness: This make how toughness affected "golem". (Only affected golem)
* power balance(for 0.6.2.2 or old): Temporarily adjust the scale only for that material (it is not affected by mobs) 
* power balance(for 0.7.0 or newer): This setting make How much random valve scaled


## BuiltIn Element List

* explosion: make explosion
* extend: extend scaleable power(projectile use power greater)
* fire: if power is 0 or above. make fire damage. or power is below. make strenth effect
* freeze: if power is 0 or above. make freeze damage. or power is below. make strenth effect
* flower: apply the suspicious stew's flower effect. only work with flower
* soul_echo: if power is 0 or above. make sonic boom like warden. or power is below. heal it
* sugar: builtIn element not recommend to use
* teleport: make entity teleport
* thick: glow entity and power scale up.(self use power greater)
* usable: apply the item effect. some item does not work
* warped: apply the poison. (projectile is add poison cloud too. also with potion, when power is below the 0, add poison or nothing.)

# Item Tags

* ingot_material: This tag is what can make Alchemy Ingot
* projectile_material: This tag is what can make Alchemy Projectile

# Customize with mod(for modder)

You can customize Alchemy Result on Event and can set Consume Water

> AlchemyEvent.Pre(for ver 0.6.0~)
You can Cancel and Customize Item

> AlchemyEvent.Post(for ver 0.6.0~)
You can modifier After the Alchemy