You can build your own authorization server for testing.

1. Deploy an [Ubuntu](https://ubuntu.com) [16.04 Xenial Xerus LTS](http://releases.ubuntu.com/16.04/) server droplet such as one from [DigitalOcean](https://www.digitalocean.com/)

2. Pick an installation from below

#### HIE of One Authorization Server only
```
sudo curl -o install.sh https://raw.githubusercontent.com/shihjay2/hieofone-as/master/droplet-as-only-install.sh
sudo chmod +x install.sh
sudo bash install.sh
```
#### pNOSH (Patient NOSH ChartingSystem Health Record) only
```
sudo curl -o install.sh https://raw.githubusercontent.com/shihjay2/nosh2/master/droplet-pnosh-install.sh
sudo chmod +x install.sh
sudo bash install.sh
```
#### HIE of One Authorization Server and pNOSH together
```
sudo curl -o https://raw.githubusercontent.com/shihjay2/hieofone-as/master/droplet-as-pnosh-install.sh
sudo chmod +x install.sh
sudo bash install.sh
```

#### HIE of One Directory only
```
sudo curl -o install.sh https://raw.githubusercontent.com/shihjay2/hieofone-directory/master/droplet-directory-install.sh
sudo chmod +x install.sh
sudo bash install.sh
```

#### Get a [Let's Encrypt](https://letsencrypt.org/) SSL certificate
```
cd /usr/local/bin
wget https://dl.eff.org/certbot-auto
chmod a+x /usr/local/bin/certbot-auto
./certbot-auto --apache -d <your_domain>
```