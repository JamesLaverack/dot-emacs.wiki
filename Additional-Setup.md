## Default KDE visual configuration

KDE will apply some default configuration, which will lead to differences between running emacs in daemon mode and non-daemon mode. Usually manifesting as an odd cursor colour when using `emacsclient`. Find the file `/usr/share/kdisplay/app-defaults/Emacs.ad` and comment it out. Following the instructions from [Stack Overflow](https://emacs.stackexchange.com/a/32764).

## Run emacs daemon on login

`systemctl --user enable emacs.service`

## Global shortcut

Use the KDE Menu Editor (right click on the K-Menu and select "Edit Applications...") to set `Ctrl + F8` as a global shortcut for `emacsclient -t`.