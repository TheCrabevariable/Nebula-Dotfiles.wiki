if you need AUR you can have it like this
open a terminal and have the git command 
Then

`git clone https://aur.archlinux.org/yay-bin.git`

`cd yay-bin`

`sudo pacman -S base-devel`

`makepkg -si`

then you can use `yay -S` to download apps from the AUR 