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

#### _Remarque_:
On peut accéder aux fichiers du Distro(WSL) depuis windows via Powershell comme ceci:
```powershell
explorer.exe \\wsl$\Debian
```
Ou bien directement dans la barre d'adresse de l'Explorateur Windows, entrer ceci : `\\wsl$\Debian` puis appuyer "Entrer"

Si vous tentez de créer un dossier ou un fichier dedans, vous aurez une erreur(Problème de droit). Pour vérifier le propriétaire, allez directement dans debian et lancer :
```cmd
ls -ld /var/www/html
id
```

Ensuite, modifier le propriétaire et le groupe du dossier "/var/www/html/" pour que l'utilisateur actuelle(Explorateur-Windows et l'user sur debian) puisse la manipuler:
```cmd
sudo chown -R $USER:$USER /var/www/html
sudo chmod -R 775 /var/www/html
```
Maintenant tu peux créer des sites static dans le dossier "/var/www/html"

## Utilisation de la base de données (MariaDB)
Pour accéder à l'invite de commande de MariaDB, lancer cette commande dans Debian(WSL) :
```cmd
sudo mariadb
```
Ensuite, il est possible de lancer des requêtes SQL.

## Monitoring
Lancer ceci pour trouver les services actives :
```cmd
systemctl --type=service --state=running
```

Et ceci pout trouver les ports ouverts: 
```cmd
sudo ss -tulpn
```

Et pour les logs apache2:
```cmd
sudo tail -f /var/log/apache2/error.log
```