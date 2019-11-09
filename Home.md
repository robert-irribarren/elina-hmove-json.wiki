Welcome to the elina-hmove-json wiki!

Minimum Required Json for a move
Elina masterbating herself, with just one animation (blender action), it is interruptable because at any time an enemy can grab her and start a different HMove


List of parts:
["ass","flat","boobs","hand","mouth","penis","pussy","stomach"]

How to restrict to sexes:
"flat" -- only male
"pussy" -- futa/female

## Simple Example (attackerless)

```json
{
    "moveName": "Masterbate Pussy",
    "interruptable":"true",
    "victim": {
      "reqParts": [
        "pussy"
      ]
    },
    "scenes": [
      {
        "victimAnimationId": "masterbate_touch_pussy_standing"
      }
    ]
  }
```
## Multiple Scenes

Here is the same scene but now there is two animations played in a loop one after the other forever
```json
{
    "moveName": "Masterbate Pussy",
    "interruptable":"true",
    "victim": {
      "reqParts": [
        "pussy"
      ]
    },
    "scenes": [
      {
        "victimAnimationId": "masterbate_touch_pussy_standing"
      },
      {
        "victimAnimationId": "masterbate_touch_boobs_standing"
      }
    ]
  }
```

The scenes[] is a loop of all animations that are played.

What if we want an attacker?
One attacker with penis in the pussy doggystyle with one animation scene

## Adding Attacker

```json
{
    "moveName": "Standing Doggy Style",
    "victim": {
      "reqParts": [
        "pussy"
      ]
    },
    "attackers":[
      {
        "usingPart":"penis",
        "targetPart":"pussy"
      }
    ],
    "scenes": [
      {
        "victimAnimationId": "bent_over_doggy_victim",
        "attackerAnimationIds":["bent_over_doggy_attacker1"]
      }
    ]
  }
```

What if we want to play one scene before, like forexample the attacker throws the victim on the floor and then starts doggy style? this is a one time thing and shouldn't be looped we use **replay:false** default its true. Which means each scene in the scene[] gets looped forever in the order you list them. So only the second scene will loop.

## Replay

```json
{
    "moveName": "Throw to Floor Then Doggy Style",
    "victim": {
      "reqParts": [
        "pussy"
      ]
    },
    "attackers":[
      {
        "usingPart":"penis",
        "targetPart":"pussy"
      }
    ],
    "scenes": [
      {
        "replay":false,
        "victimAnimationId": "throw_into_doggy_victim",
        "attackerAnimationIds":["throw_into_doggy_attacker"]
      },
      {
        "victimAnimationId": "bent_over_doggy_victim",
        "attackerAnimationIds":["bent_over_doggy_attacker"]
      }
    ]
  }
```

## Loopcounts

I want to play a certain animation X times. In this scene the doggy sex animation repeats 3 times then the attacker spanks the victim twice and then the doggy sex animation continues for 3 more times then it loops back to the top with doggy for another 3 counts. In graphical terms: 

HEAD ==> Doggy (3 counts) ==> Spank Her ass (2 times) ==> Doggy (3 counts) ==> LOOP BACK TO HEAD

```json
{
    "moveName": "Standing Doggy Style",
    "victim": {
      "reqParts": [
        "pussy"
      ]
    },
    "attackers":[
      {
        "usingPart":"penis",
        "targetPart":"pussy"
      }
    ],
    "scenes": [
      {
        "loopCount": 3,
        "victimAnimationId": "bent_over_doggy_victim",
        "attackerAnimationIds":["bent_over_doggy_attacker1"]
      },
      {
        "loopCount": 2,
        "victimAnimationId": "bent_over_doggy_spank_victim",
        "attackerAnimationIds":["bent_over_doggy_spank_attacker1"]
      },
      {
        "loopCount": 3,
        "victimAnimationId": "bent_over_doggy_style_two_victim",
        "attackerAnimationIds":["bent_over_doggy_style_two_attacker1"]
      }
    ]
  }
```

## animationSpeed

How about slowing down animation speed like slowly sticking the D in for anal.
NOTE: if you play with the speed I can not guarentee sound will line up properly.

```json
{
    "moveName": "Doggy Style Anal",
    "victim": {
      "reqParts": [
        "ass"
      ]
    },
    "attackers":[
      {
        "usingPart":"penis",
        "targetPart":"ass"
      }
    ],
    "scenes": [
      {
        "replay":false,
        "animationSpeed": 0.5,
        "victimAnimationId": "bent_over_doggy_anal_entry_victim",
        "attackerAnimationIds":["bent_over_doggy_anal_entry_attacker"]
      },
      {
        "victimAnimationId": "bent_over_doggy_anal_victim",
        "attackerAnimationIds":["bent_over_doggy_anal_attacker"]
      }
    ]
  }
```

## sounds

When you want sound effects peppered in lets give an example of spanking
I added a resting animation to give the victim a break of spanking

```json
{
    "moveName": "All fours straddled Spanking",
    "victim": {
      "reqParts": [
        "ass"
      ]
    },
    "attackers":[
      {
        "usingPart":"hand",
        "targetPart":"ass"
      }
    ],
    "scenes": [
      {
        "victimAnimationId": "all_fours_straddled_spanking_victim",
        "attackerAnimationIds":["all_fours_straddled_spanking_attacker"]
      },
      {
        "victimAnimationId": "all_fours_straddled_spanking_resting_victim",
        "attackerAnimationIds":["all_fours_straddled_spanking_resting_attacker"]
      }
    ]
  }
```

## Orgasm scene

There can only be one orgasm scene where you make the characters go faster, the girl (or guy) then do a final impact and slowly pull out. It is played IMMEDIATELY during the SexyTime

```json
{
    "moveName": "Reverse Spitroast Lying Down",
    "victim": {
      "reqParts": [
        "penis"
      ]
    },
    "attackers":[
      {
        "usingPart":"pussy",
        "targetPart":"penis"
      },
      {
        "usingPart":"pussy",
        "targetPart":"mouth"
      }
    ],
    "scenes": [
      {
        "victimAnimationId": "reverse_spitroast_lying_victim",
        "attackerAnimationIds":[
          "reverse_spitroast_lying_attacker1",
          "reverse_spitroast_lying_attacker2"
        ]
      }
    ],
    "orgasmScene": {
        "victimAnimationId": "reverse_spitroast_lying_victim_orgasm",
        "attackerAnimationIds":[
          "reverse_spitroast_lying_attacker1_orgasm",
          "reverse_spitroast_lying_attacker2_orgasm"
        ]
      }
  }
```

