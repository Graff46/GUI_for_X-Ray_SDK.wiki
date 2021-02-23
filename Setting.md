## Set setting in guiconf.ini

**Section** "_paths_":

sdk=[path to folder with executable files Actor Editor and Level Editor]

comp=[path to folder with executable files of compilers (xrLC, xrAI, xrDO)]

lvls =[path to file "game_levels.ltx"]
***
**Section** "_loc_":

list of parameters for xrLC, used on the "_Location_" button.

**Section** "_aimap_":

list of parameters for xrAI, used for build AI Map.

**Section** "_spawn_":

list of parameters for xrAI, used for build spawn file.

**Section** "_detail_":

list of parameters for xrDO, used for build details.

***

Usage example:

```ini
[spawn]
out=all
```

> *selected location name "escape" for build

String for shell `xrAI.exe -out all -s escape`