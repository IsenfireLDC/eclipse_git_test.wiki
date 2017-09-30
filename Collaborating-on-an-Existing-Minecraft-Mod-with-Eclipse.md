## Collaborating on an Existing Minecraft Mod with Eclipse
* Create a new mod folder and do [[pre-modding setup|Pre-Modding Setup]].
* Create a new Git repository in the mod folder  
`git init`
* Add the mod's Github repository as a new remote  
`git remote add origin https://github.com/user_name/repository_name`
* Fetch the mod code into your workspace  
`git fetch --all`
* Overwrite the example code with your own  
`git reset --hard origin/master`
* Then set the upstream branch  
`git branch --set-upstream-to=origin/master master`  
Setup should now be complete, and you should be able to collaborate on the mod.