# sflock Installation Guide 

This Guide will show you how to install sflock.

You Can Either to the **_build from Source way_** or do **_the AUR Way (Only Applies to ArchLinux Users)_**

### Manual Way (a.k.a build from Source)

First we need to clone the git repository with:
  
`git clone https://github.com/benruijl/sflock.git`

Then go into the sflock folder:
  
`cd sflock`


Then type either:
  
  `sudo make install clean` or `make install clean` depending if you need root or not


NOTE: You Can Edit config.mk to match your local setup , **BUT to this before running make**

### AUR Way 

Arch Linux users can install sflock from the Arch Linux User Repository

[AUR Link](http://aur.archlinux.org/packages.php?ID=44802)

This Can Be Done with an [AUR Helper](https://wiki.archlinux.org/index.php/AUR_helpers) such as yay

_[Insert AUR Helper Here, Example: yay]_  `yay sflock`