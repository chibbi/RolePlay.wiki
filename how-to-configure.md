# How to configure the rolePlay Plugin
When you install the plugin, according to the [spigot installation guide](https://www.spigotmc.org/wiki/spigot-installation/#plugins), and start the server afterwards, the plugin is initialized and creates a folder named rolePlay inside the plugins folder. Inside the rolePlay folder you will find all config files, that you can modify to configure the plugin.  
For every config file, there is documentation, and if documentation is not good enough, or hard to understand PLEASE give me feedback, by [creating an Issue](https://github.com/chibbi/RolePlay/issues/new?assignees=&labels=help+wanted%2C+question&template=understanding-help.md&title=help).
Please don't touch the db folder inside the rolePlay folder, because that one stores all information about the players, and also not usable by a human.
In the rolePlay folder you should find this structure:
```
rolePlay/
   > db/
       > Player.db
   > config.yml
   > interact.yml
   > jobs.yml
   > xp.yml
```
wiki pages for the config files:  
[config.yml](https://github.com/chibbi/RolePlay/wiki/default-config)  
[interact.yml](https://github.com/chibbi/RolePlay/wiki/interact-config)  
[jobs.yml](https://github.com/chibbi/RolePlay/wiki/job-config)  
[xp.yml](https://github.com/chibbi/RolePlay/wiki/xp-config)  