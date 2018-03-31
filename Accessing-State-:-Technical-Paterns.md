_Here are some technical considerations on how to organize functions that need to access the state._

# Powers

Cards and Skills have a power. It's the effective ability of the card/skill.  

Power are functions returning modified State based on power effect.

They're implemented in _powerLib.ts_ file.  

Power example : Attack, Draw, HealSelfOnCrystalized

# Game mechanisms

To make implementations more readable, power implementation should be based on Game mechanims and never directly access the state. Instead calling middle ware functions, implemented in _state/gameLogic.ts_ file.

These simple functions are implementations of game concepts or primary actions with very simple workflow.
They should not access the state directly but through getter/setter.

# Getters/Setters

Only getters or setters functions should access directly the state.
Only them are dependants on the exact state structure, making it easier to modify.
They should not implement gameLogic, but only "read value", "set value" operations.
