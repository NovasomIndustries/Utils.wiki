#Welcome to the Utils wiki!
Hello,  
The Utils directory contains some scripts and the configuration files for the whole NOVAsom_SDK1.0.4
## Configurations
This is a directory.  
It contains the file system configurations for the NOVAembed tool.
Your configurations can be saved here, so NOVAembed will use them immediately, even if it's running
## Patches
This is a directory.  
It contains the patches to generate a new file system with all the settings already applied like the compiler, name of the file system, all the pointers, the vfpu settings and so on.  
## CheckUpdateRepo
This script checks the updates on <https://github.com/NovasomIndustries?tab=repositories>.
At this moment this should be run manually.
## ModificationsCheck
This script checks if there are modifications on the file in the <https://github.com/NovasomIndustries?tab=repositories> repository, e.g. changes you did against the official version.
At this moment this should be run manually.
## CreatePatch
This script create the patches from a reference file system and your own file system. The patches will be stored in the *Patches* directory
## SetupFs
This script create a new file system. It will be called from NOVAembed tool
## SourceMe
## SourceMe_4.9.3
## flashP
## flashP_ExtFs
## flashS
## flashU
## kmake
## kremake
## umakeP
## umakeS
## umakeU
