Welcome to the Nebula-Dotfiles wiki!

if you are there it is to get the full Nebula experience.

First get Arch 
yeah i know you heard Arch is hard, just use Archinstall if you need.
For the pre-install you just need networkmanager hyprland wofi ghostty and any browser of your liking.

You will go on hyprland(by typing hyprland in a tty and use Super(the windows key)+R and open your browser, once you are on this repository you can get all the packages and file you need you only have to copy-paste.

First use your terminal and install all packages 

`Sudo pacman -S hyprcursor hyprgraphics hypridle hyprland hyprland-protocols hyprland-qt-support hyprland-qtutils hyprlang hyprlock hyprpaper hyprpicker hyprpolkitagent hyprshot hyprutils hyprwayland-scanner xdg-desktop-portal-hyprland discover discord steam wofi ghostty thunderbird gnome-disk-utility ntfs-3g thunar mpv libreoffice sddm waybar flatpak mako otf-font-awesome kate nano imagemagick power-profiles-daemon gvfs tumbler nwg-look gnome-themes-standard gamemode pacman-contrib rmpc mpd mpd-mpris bluetui dolphin gvfs-gphoto2 gvfs-mtp mtpfs firefox gimp kdenlive `

It will be all you need (tbh you dont need stuff like ntfs-3g unless you use an ntfs external drive like me).
Once the dl is done you just need to put the file in you ~/.config and start some services 

mpd services can be enabled by using
`systemctl user enable mpd`

sddm 
`systemctl enable sddm`

Now you just need to reboot and normaly if i am not mistaken by writing this wiki everything just work 
(if it doesnt just open a ticket and i will look into it xd)

Extra;
if you want another sddm theme here is how to change it 

in /etc/sddm.conf 
the file must look like something like that 

echo "[Theme]
Current=sddm-flower-theme" | sudo tee /etc/sddm.conf

(sddm-flower-theme is my sddm theme you can get it here <https://github.com/Keyitdev/sddm-flower-theme>)

if you want to change the background you can take any image and cp it like this on both background

`sudo cp ~/Downloads/Sddm.jpg /usr/share/sddm/themes/sddm-flower-theme/Backgrounds/background2.png`
`sudo cp ~/Downloads/Sddm.jpg /usr/share/sddm/themes/sddm-flower-theme/Backgrounds/background.png`

where Sddm.jpg is the name of your image

and now you have the full Nebula experience 
thx you for reading this far with my broken english