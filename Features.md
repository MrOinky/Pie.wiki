This page is currently UNDER CONSTRUCTION.
Information may be missing or incorrect at this time. 

# Features
Pie adds a variety of new features to items in Kristal, spanning both the `Item` and `HealItem` classes. The built in features for Pie aim to expand the capabilities of items to make them more flexible. All features' behaviour are defined by new values added to these classes. See below for a list of features and how to control them.

## Controlling Features
All features can be controlled through two methods:
* Setting new variables inside of `item:init()`
* Overriding `get` functions in the `item` object.
Inside of the item file, these methods would look similar to the code blocks below:
```lua
-- Excepts of stained_apron.lua from the example library.
-- Here, passive healing is set up by setting variables inside of `item:init()`.

local item, super = Class(Item)

function item:init()
    super:init(self)
    -- Normal item definitions go here

    -- Here, the variables for this item's passive healing are set.
    self.passive_heal = true

    self.passive_heal_amount = 20
    self.passive_heal_frequency = 2
end

return item
```

```lua
-- Excerpts of jelly_boots.lua from the example library.
-- Here, passive healing is set up by overriding the default getter functions of this item.

local item, super = Class(Item)

function item:init()
    super:init(self)
    -- Normal item definitions go here
end

-- Below, the getter functions are overriden to return the values for passive healing.

-- Sidenote: getters for booleans are prefixed 'does', but serve the same purpose.
function item:doesPassiveHeal(chara)
    return true
end

-- Getter functions reveal the chara instance of the item holder, perfect for creating character-specific behaviour!
function item:getPassiveHealAmount(chara)
    -- Heals 1/10th of the holder's max hp.
    return chara:getStat("health") / 10
end

function item:getPassiveHealFrequency(chara)
    return 1
end

return item
```
When retrieving a defined value for an item, always use the `get` function and never the variable - if the associated `get` is not overriden, the default function will return the variable anyway, but the variable will not update to reflect the output of the `get` function if overriden. As such, these variables should only be referenced when defining them, and getters should always be used to retrieve their values.


***


## List of Features
Currently, Pie supports the following new features:

### Passive Healing (`Item` - Equipment)
Passive Healing in Pie does exactly what the name suggests - it heals a battler by a certain amount every given number of turns. This can also optionally deduct tension as a cost for healing the battler. If the party tension is lower than the Tension cost, the battler will not be healed, and tension will not be withdrawn. Additionally, if the battler has maximum health, they will not receive healing, and tension will not be withdrawn.

Passive Healing can be added to equipment and it behaviour controlled by the following variables and getters:
* `self.passive_heal` _(boolean)_: Whether the item can conduct passive healing. `false` by default.
* `item:doesPassiveHeal(chara)` _(boolean)_: Returns a boolean representing whether the item can conduct passive healing or not. Returns `self.passive_heal` by default.
* `self.passive_heal_amount` _(integer)_: The amount of health restored by this item.
* `item:getPassiveHealAmount(chara)` _(integer)_: Returns the amount of health restored by this item. By default, `self.passive_heal_amount` is returned.
* `self.passive_heal_cost` _(integer)_: The tension cost of passive healing for this item.
* `item:getPassiveHealCost(chara)` _(integer)_: Returns the tension cost of passive healing for this item. By default, `self.passive_heal_cost` is returned.
* `self.passive_heal_frequency` _(integer)_: The number of turns between heals, with `1` healing every turn. `1` by default.
* `item:getPassiveHealFrequency(chara)` _(integer)_: Returns the number of turns between heals, with `1` healing every turn. Returns `self.passive_heal_frequency` by default.

### Passive Tension Regeneration (`Item` - Equipment)

### Passive Damage (`Item` - Equipment)

### Passive Item Generation (`Item` - Equipment)

### Healing Boost (`Item` - Equipment)
Healing boosts are a bonus applicable to equipment that increases how effective `HealItem` healing is. Functioning alike the Burnt Pan from UNDERTALE, they currently support additive boosts only.

The following variables and getters can be used to give items Healing Boosts:
`self.heal_bonus` _(integer)_: The amount of bonus health restored when the holder of this item uses a `HealItem`.
`item:getHealBonus(chara)` _(integer)_: Returns the amount of bonus health restored when the holder of this item uses a `HealItem`. By default, this returns `self.heal_bonus`.

### Victory Healing (`Item` - Equipment)
Victory healing is a bonus applicable to equipment that restores health to the wearer when the battle ends.

The following variables and getters can be used to give items Victory Healing:
`self.victory_heal` _(integer)_: The amount of health restored at the end of battle.
`item:getVictoryHealAmount(chara)` _(integer)_: Returns the amount of health restored at the end of battle. By default, this will return `self.victory_heal`.

### Future Heals (HealItem)

## Bonuses
The implementation of some of the above features has also resulted in new functionality for some other parts of Kristal. Although not technically primary features of this library, they can be used by any part of a mod as they are necessary. These features are as follows:

### Future Heals Everywhere
`PartyMember:futureHeal(amount, turns)` - Used internally by Future Heal items, this function can be called from any `PartyMember` whilst in battle to create a new future heal.
> `amount` _(integer)_: The amount of health to restore.
>
> `turns` _(integer)_: The number of turns to restore health in.

`self.future_heals` (`PartyMember`) - A table of all pending future heals. Just like `PartyMember:futureHeal()`, it is used internally for Future Heal items.

### Encounter Turn Tracker
This does only take about 5 seconds to manually implement, but a feature is a feature either way!

`self.turn` (`Encounter`) - Reflects the current turn of the battle. Starts at 1, and is increased in `Encounter:onTurnEnd()`.
> _Note: If Pie behaves strangely or causes unexpected interactions inside a mod, it may be a result of several instances of `self.turn` being incremented in the Encounter file. If this is the case, remove all other instances of `self.turn` being set/modified to fix this.