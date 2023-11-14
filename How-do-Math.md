# How attacking works

Player has attack score. Roll 2d100 and determine if each under attack score. Difficulty is 1 for memories and deja vu, and 2 for standard attacks.

# Stats

Attack: 25-60
Crit score: 1-25
Defense: 25-60
Crit Defense: 1-25
Stamina: 25-60

HP: (Stamina ^ 2)/5 + 9 (Stamina) - 250

# Equipment values

Average weapon damage = ~100
Average armor armor defense = ~50

# Damage calculation

Damage = (Weapon Damage * (1 + RAND/10) - Target Armor Def) * (Atk/Def) * DEBUFF * BONUS

Rand: a number between 0 and 1
DEBUFF: Any debuffs inflicted by enemies

# Critical effect

Rolled 1d100 once for every extra success on the attack.
Crit if result < effect chance + Crit Chance - Target Crit Defense

(Default chance of crit in brackets)
- **Damage:** [100] multiplies damage by 1.5. (Default, though replaced)
- **Break:** [70] Broken enemies have the stun chance increased by 40% when attacked.
- **Stun:** [30] leaves opponent stunned.
- **Pierce:** [50] Halves enemy armor score before damage calculation.

# Growth

For this demo, the only levels will be between 1 and 20. Leveling up allows for adding more to stats, leveling down removes scores from stats.

A level 1 character starts with 32 Attack, Defense, and Stamina and with 7 critical attack and defense.