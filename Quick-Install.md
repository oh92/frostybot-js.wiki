![FrostyBot](https://camo.githubusercontent.com/a6c0dcabde12bfba318ad9338d9449bd0c986f38824a314ba6e0ba6eae811ceb/68747470733a2f2f692e696d6775722e636f6d2f6572777356465a2e706e67)

*For full wiki, please see the CryptoMF [repo](https://github.com/CryptoMF/frostybot-js/wiki).*
### Install Frostybot via the Install Script
```
wget --no-check-certificate https://github.com/oh92/frostybot-js/raw/stable/scripts/install
sudo chmod +x /tmp/install.sh
sudo chmod +x /tmp/install.sh  
sudo /tmp/install.sh
```

### Install Frostybot Manually
If you would prefer to not use the install script, you can use the following commands to manually install Frostybot:
```
sudo apt update -y
sudo apt install nodejs npm jq wget git sqlite3
sudo mkdir -p /usr/local && cd /usr/local/
sudo git clone https://github.com/oh92/frostybot-js.git frostybot-js
cd /usr/local/frostybot-js
sudo chgrp $USER -R /usr/local/frostybot-js
sudo npm install --unsafe-perm
sudo ln -s /usr/local/frostybot-js/frostybot /usr/bin/frostybot
frostybot start
frostybot autostart
```