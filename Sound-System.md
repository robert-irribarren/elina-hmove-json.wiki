Step 1: Define the mood of victim
* reluctant
* enjoying
* fucked_silly
* dominating

If you do not define the mood (it will be based off the players orgasn bar %)

Step 2 : Define the Speed at which your character fucks in the animation
https://www.all8.com/tools/bpm.htm

bpm: 70

Step 3: if you need special control of the sounds (i.e. add a ass spank sound, or an inserting pain whimper, do it manually like so

sounds:[{
time:0.1 (10% into the blender action based on frame #),
sound_id: "moan_distressed"
}, {
	time:0.25 (25% into the blender action based on frame #),
	sound_id: "shackles"
}, {
	time:0.50 (50% into the blender action based on frame #),
	sound_id: "spank"
}
]

For the Voice Actress we want one shots of

reluctant
reluctant_gagged
enjoying
enjoying_gagged
fucked_silly
fucked_silly_gagged
dominating


Note, if the BPM is HIGH, i will only play short moans
Note if the BPM is low, I will play longer moans


## Example HMove with sounds

Expectation: girl is spanked, then the guy slides the D in slowly and she is reluctant then she starts enjoying

```json
{
    "moveName": "Spank To Slow Doggy Insertion",
    "victim": {
      "reqParts": [
        "penis"
      ]
    },
    "attackers":[
      {
        "usingPart":"pussy",
        "targetPart":"penis"
      }
    ],
    "scenes": [
      {
        "replay":false,
        "victimAnimationId": "all_fours_getting_spanked_victim",
        "attackerAnimationIds":[
          "all_fours_getting_spanked_attacker"
        ],
        sounds:[{
          soundId:"spank",
          time: 0.3, //spank on the 30% frame of the current blend action anim
          }, {
          soundId:"pain",
          time:0.32, //slightly later with a 50% chance of her yelping
          probability: 0.5, // chance to play the sound <------- <------- 
          }
        ]

      },
      {
        "victimAnimationId": "all_fours_getting_fucking_victim",
        "attackerAnimationIds":[
          "all_fours_getting_fucking_attacker"
        ],
        "victimMoodOverride":"silly", <------- <------- <------- 
        "bpm":110   <------- <------- <------- 
      }
    ]
  }
```
