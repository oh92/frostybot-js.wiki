### Install Frostybot via the Install Script
```
wget --no-check-certificate https://github.com/oh92/frostybot-js/raw/stable/scripts/install
sudo chmod +x /tmp/install.sh  
sudo /tmp/install.sh
```

### Install Frostybot Manually
If you would prefer to not use the install script, you can use the following commands to manually install Frostybot:
```
sudo apt update -y
sudo apt install nodejs npm jq wget git sqlite3
sudo mkdir -p /usr/local && cd /usr/local/
sudo git clone https://github.com/CryptoMF/frostybot-js.git frostybot-js
cd /usr/local/frostybot-js
sudo chgrp $USER -R /usr/local/frostybot-js
sudo npm install --unsafe-perm
sudo ln -s /usr/local/frostybot-js/frostybot /usr/bin/frostybot
frostybot start
frostybot autostart
```