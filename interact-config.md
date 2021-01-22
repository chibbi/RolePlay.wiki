### File structure:
```
JOBNAME:
  allowedTools:
    TOOLGROUP1:
      TOOLNAME: 1
      TOOLNAME: 1
  deniedTools:
    TOOLGROUP1:
      TOOLNAME: 1
      TOOLNAME: 1
  allowCraft:
   TOOLGRPOUR1:
      TOOLNAME: 1
  denyCraft:
    TOOLGROUP1:
      TOOLNAME: 1
      TOOLNAME: 1
    BLOCKGROUP1:
      BLOCKNAME: 1
      BLOCKNAME: 1
JOBNAME:
  allowedTools:
    TOOLGROUP1:
      TOOLNAME: 1
      TOOLNAME: 1
```
### configuration values explained:
| config name | effect on the game | example |
| --- | --- | --- |
| JOBNAME | the name of the job you want the configuration below it to count | miner |
| TOOLGROUP1 | no effect on the game, just for readability, so you can group stuff | pickaxes |
| BLOCKGROUP1 | no effect on the game, just for readability, so you can group stuff | ores |
| TOOLGROUP1 | no effect on the game, just for readability, so you can group stuff | pickaxes |
| allowedTools | The Tools, players with that job can use (left click) | DIAMOND_AXE | 
| deniedTools | The Tools, players with that job cannot use (right click) | FISHING_ROD | 
| allowCraft | The Items(and Blocks), players with that job can craft | WOODEN_SHOVEL | 
| denyCraft | The Items(and Blocks), players with that job cannot use (more info in next rows) | PICKAXE | 
| denyCraft | based on "contain" => ban all pickaxes => PICKAXE (denies all items with the word PICKAXE in their name) | PICKAXE | 
| denyCraft | you can deny specific items with their specific names | DIAMOND_PICKAXE | 
| allowedTools | The Tools, players with that job can use (left click) | pickaxe | 
| allowedTools | The Tools, players with that job can use (left click) | pickaxe | 