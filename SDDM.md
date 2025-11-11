if you want the same sddm than me you can do this 

`sudo git clone https://github.com/keyitdev/sddm-flower-theme.git /usr/share/sddm/themes/sddm-flower-theme`

`sudo cp /usr/share/sddm/themes/sddm-flower-theme/Fonts/* /usr/share/fonts/`

and add: 

`echo "[Theme]`

`Current=sddm-flower-theme" | sudo tee /etc/sddm.conf`

to

`sudo nano /etc/sddm.conf` 

you will create a file in your download directory named `kde_settings.conf`

with this in it 

 ` [Autologin]`

 ` Relogin=false`

 ` Session=`

 ` User=`

 ` [General]`

 ` HaltCommand=/usr/bin/systemctl poweroff`

 ` RebootCommand=/usr/bin/systemctl reboot`

 ` [Theme]`
 
 ` Current=sddm-flower-theme`

 ` [Users]`
 
 ` MaximumUid=60513`
 
 ` MinimumUid=1000`

you will create this directory 

`sudo mkdir /etc/sddm.conf.d`

then you will copy paste it in with 

`sudo cp ~/Downloads/kde_settings.conf /etc/sddm.conf.d/`

If you want to change background you can add any image in your download directory and do

`sudo cp ~/Downloads/Sddm.jpg /usr/share/sddm/themes/sddm-flower-theme/Backgrounds/background2.png`

`sudo cp ~/Downloads/Sddm.jpg /usr/share/sddm/themes/sddm-flower-theme/Backgrounds/background.png`

where Sddm.jpg is your image 