I don't recommend doing this unless you're a developer and you know what you're doing.

If you just want to use Super Cooking Panic as it is, please consider using the [Steam Workshop](Installation-on-a-Dedicated-Server-(official)#steam-workshop) instead.

***

When you're ready you can clone Super Cooking Panic recursively and with [symbolic links enabled (if you are on Windows)](https://github.com/git-for-windows/git/wiki/Symbolic-Links) in some appropriate folder on your computer:

```sh
git clone --recursive -c core.symlinks=true -b dev https://github.com/Xperidia/Super-Cooking-Panic.git
```

When it's done you can start setting up symlinks to your game/server(s) from the `Super-Cooking-Panic` folder.

If you are on Windows: You can open `install.cmd` in the root of the repository and follow the steps.

Unix/Linux example (change paths with where your stuff is):
```sh
TARGET_PATH=/home/user/.steam/steamcmd/steamapps/common/GarrysModDS/garrysmod
SOURCE_PATH=/home/user/Sources/Super-Cooking-Panic

cd $TARGET_PATH

mkdir gamemodes
ln -s $SOURCE_PATH/gamemodes/supercookingpanic gamemodes/supercookingpanic
```
_You can also use relative paths of course, this is just a simple example._

Now you're ready to properly use and develop Super Cooking Panic from Git!

Don't forget to do `git pull` to get the latest commits on your local repository.