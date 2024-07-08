# Fedora development notes

[[fedora-systems-development]]

# Fedora package management 
https://docs.fedoraproject.org/en-US/quick-docs/dnf/

```
# dnf search packagename
# dnf install packagename
# dnf remove packagename
```
  * autoremove - removes packages installed as dependencies that are no longer required by currently installed programs.
  * check-update - checks for updates, but does not download or install the packages.
  * downgrade - reverts to the previous version of a package.
  * info - provides basic information about the package including name, version, release, and description.
  * reinstall - reinstalls the currently installed package.
  * upgrade - checks the repositories for newer packages and updates them.
  * exclude - exclude a package from the transaction.

Complete command reference: https://dnf.readthedocs.io/en/latest/command_ref.html 

  * which package provides a particular command: `dnf provides command`
  * what particular binaries does a package provides: `dnf repoquery -l libgnome|grep bin/` (reference: https://discussion.fedoraproject.org/t/dnf-command-to-show-what-cli-binaries-tools-a-package-provides/76774) 
  * How many packages are installed : `sudo dnf list` (good read: https://www.networkworld.com/article/970056/looking-into-installed-packages-on-fedora.html) 

# UI editing with fedora and keyboard shortcuts setup 

## Prevent application grouping with the same applications 
https://superuser.com/questions/394376/how-to-prevent-gnome-shells-alttab-from-grouping-windows-from-similar-apps

  * Open dconf-editor
  * Go to org/gnome/desktop/wm/keybindings
  * Move the value '<Alt>Tab' from switch-applications to switch-windows
  * Optionally move '<Shift><Alt>Tab' from switch-applications-backward to switch-windows-backward
  * If you want switch-windows to work across desktops, not just in the current desktop, you can also uncheck org/gnome/shell/window-switcher/current-workspace-only (Courtesy of @CharlBotha)
  * Close dconf-editor
  * If using X11, press <Alt>F2, then type r to restart Gnome.

The last step does not always appear to be necessary, but it should not hurt (especially since it does not close any of your running applications). It will not work, and is not necessary for Wayland.



### Enabling terminal as an app for shortcut, ctrl + shift + e 

"gnome-terminal" is the name of the application to put. 

<img src="https://github.com/animeshtrivedi/notes/assets/1864899/0a2477b9-f5a7-4f77-a697-e090d861c16d" alt="drawing" width="400"/>

### Change the focus when a new application is launched 
install `dconf-editor` tool and edit the following property: "org/gnome/desktop/wm/preferences/focus-new-windows" 

https://superuser.com/questions/468440/open-application-in-background-without-losing-current-window-focus-fedora-17

<img src="https://github.com/animeshtrivedi/notes/assets/1864899/b68bb1c4-7725-4764-9c4b-c4166e897be1" alt="drawing" width="400"/>

### Expand the genome terminal path name 

You need to set PS paths, which are not set by default in Fedora (very short .bashrc script). 

  1. Copied the Ubuntu default .bashrc script in the home, https://gist.github.com/marioBonales/1637696 (update: the NUC bashrc : https://gist.github.com/animeshtrivedi/34959ec6ba9f60be79eb1d9b2168774d) 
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

### Install full texlive 
with plotting tools 

```
sudo dnf install texlive-scheme-full gnuplot python3-matplotlib
```

### Gnome shell preserve working directory 
https://www.reddit.com/r/linuxquestions/comments/112vyqh/gnometerminal_open_new_tab_in_current_directory/

```
# add this as the last line in the bashrc file 
source /etc/profile.d/vte.sh
```
Also make sure under preference working directory is preserved: 
![image](https://github.com/animeshtrivedi/notes/assets/1864899/5d672437-ff7d-4914-8c11-d6aeca3b94df)
