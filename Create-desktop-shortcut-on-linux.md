1. Download the package And extract it

2. create a new floder in usr/local/bin
such as sudo mkdir /usr/local/bin/xxxx

Move the extracted package to usr/local/bin
sudo mv  xxxx/* /usr/local/bin/xxxx

We can download the icon for the app and put it here as we will need to make desktop icon later
For example save it on /bin with name icon.png /usr/local/bin/xxx/bin/icon.png

mv icon.png /usr/local/bin/xxxx/bin

To make desktop icon for Robo3t, we can make a file in usr/share/applications
sudo nano /usr/share/applications/xxxx.desktop

Paste these there and save

[Desktop Entry]
Encoding=UTF-8
Type=Application
Name=XXXX
Icon=/usr/local/bin/xxxx/bin/icon.png
Exec="/usr/local/bin/xxxx/bin/xxxx"
Comment=XXXX 
Categories=Development;
Terminal=false
StartupNotify=true