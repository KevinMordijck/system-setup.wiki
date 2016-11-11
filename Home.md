This is my Gnu/Linux system setup page in progress..
Installed software:

* OS: Parabola GNU/Linux
* [Shell](https://github.com/KevinMordijck/system-setup/wiki/Shell): [ZSH](http://zsh.sourceforge.net/)
* Window Manager: awesome
* Email client: Thunderbird(icedove) (To be evaluated)
* Web browser: Icecat - iceweasel - firefox (To be evaluated)
* Music player: Banshee (To be evaluated)
* Text editor: Vi(M), gedit (To be evaluated)

Others: (All To be evaluated)
* Torrents: Transmission
* Latex: Texmaker
* Java editor: Eclipse
* Key pass: KeepassX
* VM manager: Oracle VM VirtualBox
* Video player: VLC
* Image editor: Gimp

Installing the system
```sudo pacman -S awesome zsh banshee vim gedit icedove iceweasel```

```sudo pacman -S gimp vlc keepassx texmaker eclipse-java transmission-gtk```

```chsh -s /bin/zsh```
vi /etc/profile <-- `ZDOTDIR=$HOME/.zsh/`
[TODO](https://wiki.archlinux.org/index.php/Command-line_shell#Changing_your_default_shell)
[TODO](https://wiki.parabola.nu/List_of_Applications)