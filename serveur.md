# Serveur Debian(WSL)
Aller vers le [menu princupal](index.md)

## Document
### Installer Apache
Dans Debian(WSL), lancer ces commandes :
```cmd
sudo apt update
sudo apt install apache2
sudo systemctl start apache2
sudo systemctl status apache2
```

### Installer PHP
Encore dans Debian(WSL), lancer cette commande :
```cmd
sudo apt install php libapache2-mod-php php-cli php-common php-mysql php-pgsql php-curl php-mbstring php-xml php-zip php-gd php-intl unzip -y
```

### Installer MariaDB
Encore dans Debian(WSL), à lancer ces commandes :
```cmd
sudo apt install mariadb-server mariadb-client -y
sudo systemctl enable mariadb
```

### Vérification
```cmd
apache2 -v
php -v
mysql --version
```

___

## Création d'un projet
### Site static
```cmd
sudo nano /var/www/html/info.php
```