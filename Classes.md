# Classes

Every player picks a class before the game starts. Classes give **passive stats** and **two abilities** — one for Runners, one for Taggers.

---

## Built-in Classes

| Class | Passive | Runner Ability | Tagger Ability |
|---|---|---|---|
| **Default** | None | — | — |
| **Sprinter** | Speed I | Sprint Burst — Speed III for 5s | Hunter's Snare — Slowness III AoE |
| **Jumper** | Jump Boost I | High Jump — Jump V for 4s | Freeze Wave — AoE freeze nearby runners |
| **Acrobat** | Speed + Slow Falling | Dash — Launch forward | Shadow Cloak — Invisibility for 4s |
| **Tactician** | Slightly slower | Group Rescue — Unfreeze all nearby frozen runners | Slow Field — Slowness II AoE |

---

## Custom Classes

Classes are defined in YAML and are fully configurable.  
You can create unlimited custom classes with your own abilities, passives, and items.

Class files are located in:
plugins/FreezeTag/classes/



### Example Class Config

```yaml
name: "Sprinter"
passive:
  speed: 1
runner-ability:
  type: SPRINT_BURST
  duration: 5
  cooldown: 15
tagger-ability:
  type: HUNTERS_SNARE
  radius: 5
  cooldown: 12
Selecting a Class
Players open the class selection GUI from the hotbar in any lobby.

The GUI shows each class with its abilities and a description before confirming.