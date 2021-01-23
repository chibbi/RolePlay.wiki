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
| JOBNAME | the name of the job you want to create, and the job, on which the configuration below it counts for | miner |   |
| JOBNAME | this is the place, where the game learns about which jobs exist | miner |   |
| effects | upper category of the effects players can gain, by leveling their job | effects | X |
| positives | upper category of the positive effects players can gain, by leveling their job | positives | X |
| negatives | upper category of the negative effects players can gain, by leveling their job | negatives | X |
| POSITIVE EFFECT | players with that job will get this effect, by leveling up | SPEED |   |
| NEGATIVE EFFECT | players with that job will get this effect, by leveling up | CONFUSION |   |  

you can find a list of possible entry for the POSITIVE EFFECT and NEGATIVE EFFECT parameter [here](https://github.com/chibbi/RolePlay/wiki/Effects-Potions)