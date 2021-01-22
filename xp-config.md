### File structure:
```
JOBNAME:
  break:
    BLOCKGROUP1:
      BLOCK: XP
      BLOCK: XP
    BLOCKGROUP2:
      BLOCK: XP
  place:
    BLOCKGROUP1:
      BLOCK: XP
      BLOCK: XP
  craft:
    BLOCKGROUP1:
      BLOCK: XP
      ITEM: XP
  playerkill:
    JOBGROUP1:
      JOBNAME: XP
      JOBNAME: XP
  mobkill:
    MOBGROUP1:
      MOBNAME: XP
      MOBNAME: XP
```
### configuration values explained:
| config name | effect on the game | example |
| --- | --- | --- |
| JOBNAME | the name of the job you want the configuration below it to count | miner |
| JOBGROUP1 | no effect on the game, just for readability, so you can group stuff | gatherer |
| MOBGROUP1 | no effect on the game, just for readability, so you can group stuff | friendly |
| BLOCKGROUP1 | no effect on the game, just for readability, so you can group stuff | ores |
| XP | the amount of xp you get | 50 |
| break | The Blocks, players with that job can gain xp by breaking it | IRON_ORE | 
| place | The Blocks, players with that job can gain xp by placing it | SANDSTONE | 
| craft | The Items(and Blocks), players with that job can gain xp by crafting it | IRON_SHOVEL | 
| playerkill | players with that job can kill other players with the in this category specified job, to gain xp | miner | 
| mobkill | players with that job can kill mobs that are in this category specified, to gain xp | SHEEP | 