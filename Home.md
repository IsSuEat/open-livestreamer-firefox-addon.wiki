**Welcome to the Open with Livestreamer Firefox Addon wiki!**

Some example configuration ([Livestreamer](http://livestreamer.tanuki.se/) + [mpv](http://mpv.io/)):  
* Windows:  
_Path to livestreamer_ `C:\livestreamer-v1.11.1\livestreamer.exe`  
_Stream quality_ `best`  
_Optional arguments for livestreamer_ `--player=C:\mpv-x86_64-latest\mpv.exe --no-cache` 
 
* Linux:  
_Path to livestreamer_ `/usr/bin/livestreamer`  
_Stream quality_ `best`  
_Optional arguments for livestreamer_ `--player=mpv --no-cache`  

* OS X (_livestreamer_ and _mpv_ installed using [Homebrew]):  
_Path to livestreamer_ `/usr/local/bin/livestreamer`  
_Stream quality_ `best`  
_Optional arguments for livestreamer_ `--player=/usr/local/bin/mpv --no-cache`  

Note:

The above example passes no-cache directly to mpv.
If you want to pass multiple arguments to livestreamer itself, seperate them with commas, like so:
`--player-no-close,--player=mpv,--retry-open=5`

[Homebrew]: http://brew.sh/

