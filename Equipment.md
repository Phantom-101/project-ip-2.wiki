Multiple types of equipment exist.

Several variables are present regardless of the type of equipment. Such variables include:
* base price (price for which this equipment is sold/bought)
* size (how much inventory space it takes up)
* signature (affects detection distance)
* activatable? (can this module be activated or is it passive?)
* cycle time (time to complete one cycle of the equipment)
* cycle interruptable? (can the cycle be interrupted before any activations?)
* activations[] (time during cycle that the equipment activates, ie [0, 0.5] means the equipment activates at 0 seconds into the cycle and 0.5 seconds into the cycle
* repeating? (is it repeating? if it is, when the cycle completes, it will automatically continue to the next cycle)
* must be targeted? (does this equipment require a target to activate?)
* range (range for target to be within)
* range stats[] (stats that affect range)
* require charge? (does this require ammunition)
* accepted[] (list of accepted ammunition)
* show loaded charge icon? (does this equipment show the currently loaded ammunition on the UI?)

# Stats Modification Equipment
This category includes things like weapons, buffs, boosters, etc.
* effects[] (the name of the stats this equipment affects)
* modifier types[] (types of the modifiers)
* values[] (values of the modifiers)
* value stats[] (stats that affect the values)
* grant to target[?] (which modifiers to grant to the target?)
* requirements[] (requirements for stats) __not implemented yet__
* requirement stats[] (stats that alter the requirements) __not implemented yet__
* min values[] (min threshold for requirements) __not implemented yet__
* max values[] (max threshold for requirements) __not implemented yet__
* duration (duration of modifiers granted)
* duration stats[] (stats that alter the duration)

This layout is extremely flexible and can be used for a vast variety of things. The following are examples.

Turret:
* effects[]: ["Damage Pool", "Capacitor"]
* modifier types[]: [ImmediateAdditive, ImmediateAdditive]
* values[]: [*insert base damage here*, *insert energy use here*]
* value stats[]: ["Turrets Damage", "Turrets Energy Efficiency]
* grant to target[?]: [true, false]
* requirements[]: ["Capacitor"]
* requirement stats[]: ["Turrets Energy Efficiency"]
* min values[]: [*insert energy use here*]
* max values[]: [Integer.MAX_VALUE]
* duration: 0
* duration stats[]: []

Self-Heal:
* effects[]: ["Shield", "Capacitor"] or ["Armor", "Capacitor] or ["Hull", "Capacitor"]
* modifier types[]: [StatModifierType.ImmediateAdditive]
* values[]: [*insert how much to heal by here*, *insert energy usage here*]
* value stats[]: ["Repair Equipment Effectiveness", "Repair Equipment Energy Efficiency"]
* grant to target[?]: [false, false]
* requirements[]: ["Capacitor"]
* requirement stats[]: ["Repair Equipment Energy Efficiency"]
* min values[]: [*insert energy usage here*]
* max values[]: [Integer.MAX_VALUE]
* duration: 0
* duration stats[]: []

So on and so forth.