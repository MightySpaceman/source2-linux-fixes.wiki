Welcome to the wiki! For the sake of getting to the point, I'll keep the welcome brief, so here's an FAQ:

### Why doesn't my game launch?
The binary (executable) of the game, as with pretty much all (compiled) games/apps out there, doesn't have everything that it needs to run packaged inside it, and instead uses pre-compiled libraries in the form of an object (`.so`) file. Usually, these are stored in folders on your system like `/lib`, but in the case of Source 2 games (most) are found within the game files itself, in `/game-path-here/bin`. 

The most likely reason that your game is failing to launch is that one of these libraries are either missing or corrupted/the wrong version. This can be down to them being corrupted/the wrong version/wrong architecture or outright not installed. It can also be failure on the part of valve, as it often happens after an update. 


### How can I check if this is my problem?
cd into `~/.local/share/Steam/steamapps/common/GAME-NAME`. There should be an executable there, and a shell script with the same name. For Portal 2, these will be called `portal2_linux` and `portal2.sh`, but for team fortress 2 and others can be `hl2_linux` and `hl2.sh`. The shell script is what steam executes, which in turn executes the executable, but we only need to worry about the executable for now as if we run the script it will appear to fail as it is missing environment variables that steam provides when launching.

So, run the binary with `./binary-name` - if it says something like 'missing binary: blahblahblah.so' or a bunch of lines saying "This system supports, this system does not support", then this repo will probably help you.


