A player's turn in CrystalHunt game is composed of several triggered actions.  
Player could trigger actions by selecting an action Category (Strength, Intelligence, Wisdom, Dexterity).   
These "player's actions" are limited, by default its 2 per turn, triggering its second player's action will end the turn for the player.  

Action are defined by the power name (aka the power triggered), the caracs associated with the action (see below) and an optional action target.
Note : Need a rule clarification, as actions could have an empowered effect based on the fact the the player's (or the target's) cell is crystallized (aka: Heal 1, Heal 3 if crystallized).
## Power
Power are a transformation of the state based on the expected power effect (aka : damaging, moving an avatar, changing a cell status on the map, ...). They takes some 'caracs' as inputs to customize their effect (aka: attackValue, moveRange,...).

## Caracs
Caracs are specific value associated with :
 * a player - players have basic caracs (aka: attackValue = 1) -, 
 * with action - actions have caracs value associated with their power effect to customize the action (aka: Jumping adds a moveRange of 2), 
 * with cards (aka: an equipment sword card adds a general +2 attackValue). => Probably redondant with action...

In crystalHunt, actions are categorized in 4 :
 * Dexterity : Actions generally based on movement
 * Intelligence : Actions generally based on cards manipulation
 * Wisdom : Actions generally based on cristallization and empowering other actions
 * Strength : Actions generally based on inflicting, directly or indirectly (monster summon) to player

And they could have different types :
* Skill
* Spell
* Enchantment
* Equipment

# Skill
Skill are standard actions, as BasicMove, BasicAttack, Crystallize, DrawOneEach. A player starts with the previous 4 skills avalaible (aka: actions avalaible). Theses skills have basic characs (often value = 0) that adds to players caracs to customize power effect (aka: a player with a moveRange=2, triggers a BasicMove and could move to 2 cells).

# Spell
Spells are magic actions that overcome skills of the same category. If a player has a spell of a specific category, then the avalaible action to the player is the spell's one. The skill's one will remain available after the spell was exhausted.
Spells have a charge value carac, which represent a use counter. When 0, the spell is exhausted and discarded.

## Crystallize
Most of spells are empowered if cast from a crystallize room.

## Upgrade
Some spells have an upgraded version, when exhausted it's their upgraded version that go back into the deck.


# Enchantment
Enchantment are automatic magic actions that trigger at the beginning or the end of the turn. If they take target, it is automatically acquired (aka: current player, closest monster,...). They don't overcom skills or spells, they're juste additionnal actions triggered during player's turn.
One player could only have one enchantment of a specific category active at a time. Will he pick a new one, the older is discarded.

## Crystalize
Most enchantment effects only trigger if the player is on a crystalize room.

## Upgrade
No upgrade mechanism for enchantment yet.

# Equipment
Equipments are not offering new or alternative actions (Redesign the model ? Equip an equipment is the action card), but they add new caracs value that adds to skill's (rule point : should adds to spell and enchantment too ??) caracs when the relative action is triggered (Sword is an equipment, til equipped, basicAttack Skill will have a +2 attackValue bonus).

## Crystalize and upgrade
Some equipments have an upgraded version, if so and their equipped on a crystalize room, it's their upgraded version that will benefits the player.

# Card lifecycle
Card are related to actions, but they mutate during their lifecycle depending on their initial type.
Skill and spell cards lifecycle is simple, pick one and it will change the avalaible action for the relative category based on the action of the card.   
Equipment lifecycle is a two-step process, pick it first, then you need to equip it. When first picked, the card is now associated with the category as a new skill with Equip power (could be a specific Wisdom skill as for Enchantment??). When Equip is triggered, the card becomes a real equipment attached to the category actions.   
NOT IMPLEMENTED YET : Equipment are directly attached to the category whithout the need of an equip action first.    
Enchantment lifecycle is similar to equipment, but instead of becoming a new-one-shot-skill, they become Intelligence Spell whith Enchant power. And still needed to trigger the enchant spell to be associated whith their target category.   
NOT IMPLEMENTED YET : Same as Equipment.    