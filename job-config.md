### File structure:
```
JOBNAME:
  effects:
    positives:
    - POSITIVE EFFECT
    - POSITIVE EFFECT
    negatives:
    - NEGATIVE EFFECT
```
### configuration values explained:
| config name | effect on the game | example | always same name |
| --- | --- | --- | :--: |
| JOBNAME | the name of the job you want the configuration below it to count | miner |   |
| effects | upper category of the effects players can gain, by leveling their job | effects | X |
| positives | upper category of the positive effects players can gain, by leveling their job | friendly | X |
| negatives | upper category of the negative effects players can gain, by leveling their job | ores | X |
| POSITIVE EFFECT | players with that job will get this effect, by leveling up | SPEED |   |
| NEGATIVE EFFECT | players with that job will get this effect, by leveling up | CONFUSION |   |  

you can find a list of possible entry for the POSITIVE EFFECT and NEGATIVE EFFECT parameter [here](https://github.com/chibbi/RolePlay/wiki/Effects-Potions)