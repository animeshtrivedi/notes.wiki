### Enabling terminal as an app for shortcut, ctrl + shift + e 

"gnome-terminal" is the name of the application to put. 

<img src="https://github.com/animeshtrivedi/notes/assets/1864899/0a2477b9-f5a7-4f77-a697-e090d861c16d" alt="drawing" width="400"/>

### Change the focus when a new application is launched 
install `dconf-editor` tool and edit the following property: "org/gnome/desktop/wm/preferences/focus-new-windows" 

https://superuser.com/questions/468440/open-application-in-background-without-losing-current-window-focus-fedora-17

<img src="https://github.com/animeshtrivedi/notes/assets/1864899/b68bb1c4-7725-4764-9c4b-c4166e897be1" alt="drawing" width="400"/>

### Expand the genome terminal path name 

You need to set PS paths, which are not set by default in Fedora (very short .bashrc script). 

  1. Copied the Ubuntu default .bashrc script in the home, https://gist.github.com/marioBonales/1637696 
  2. Changed the color profile to the following, Back-on-Light-Yellow with Tango scheme 
![image](https://github.com/animeshtrivedi/notes/assets/1864899/2ec2ab24-b537-4529-87bb-62f465aa834d)

Default .bashrc 
```
atr:~$ echo $PS0
\e]133;C\e\\\r
atr:~$ echo $PS1
\u:\W\$
atr:~$ echo $PS2
>
atr:~$ echo $PS3

atr:~$ 
```

Ubuntu, 
```
atr@cordova:~$ echo $PS0

atr@cordova:~$ echo $PS1
\[\e]0;\u@\h: \w\a\]${debian_chroot:+($debian_chroot)}\u@\h:\w\$
atr@cordova:~$ echo $PS2
>
atr@cordova:~$ echo $PS3

atr@cordova:~$ echo $PS4
+
```
### Default applications 
They are in settings -> Applications --> Default application 

### Compiling displaylink drivers 
These instructions work

https://github.com/displaylink-rpm/displaylink-rpm


### Set of shortcuts 
  * lunch terminal 
  * launch web browser 
  * reset terminal 
  * workspace shift 
  * move windows between workspaces  