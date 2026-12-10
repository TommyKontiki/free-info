# MariaDB
Aller vers le [menu principal](index.md)

## Document
### Accéder à MariaDB
En local (directement dans Debian(WSL)), lance cette commande
`sudo mariadb`

#### _Remarque_:
Sur Debian, l'utilisateur __root__ de MariaDB __n'utilise pas__ un __mot de passe__, il __utilise__ le plugin __unix_socket__ (aussi appelé __auth_socket__).

_Comment ? :_
MariaDB regarde __quel utilisateur__ Linux __lance la commande__.
Il n'__autorise__ la connexion en root que si l'__utilisateur__ Linux est aussi __root__.

__Résultat__: 
- `mariadb -u root` ou `mysql -u root` : tu es user simple(par défaut) sous Linux, MariaDB refuse : Access denied 
- `sudo mariadb` : tu deviens root sous Linux grâce à sudo, MariaDB accepte
- `sudo mariadb -u root` ou `sudo mysql -u root` marche (On passe à l'utilisateur root)

### Teste:
Lancer cette commande (dans le terminale de WSL) pour afficher les informations sur l'utilisateur ROOT:
```cmd
sudo mariadb -e "SELECT User, Host, plugin FROM mysql.user WHERE User='root';"
```

### Remarque:
Toutes les commandes qui marchent en local marcheront bien via SSH(comme via Putty par exemple)

### Accès à distance(Directement dans la base de données et non la machine)
#### Créer un utilisateur
___NB:___ Avec Mariadb et Mysql, un utilisateur est un couple : \<username\>@<hôte>  
___DONC:___ **'tommy'@'localhost'** et **'tommy'@'%'** et **'tommy'@'192.168.1.10'** sont trois utilisateurs différents:

- Peut avoir des **mots de passe différents**
- Peut avoir des **droits différents**

Pour créer un utilisateur, entrez dans mariadb via cette commande : `sudo mariadb` puis lancer ces commandes : 
```cmd
CREATE USER 'tommy'@'localhost' IDENTIFIED BY 'TsymaintsyTAFITA';

GRANT ALL PRIVILEGES ON *.* TO 'tommy'@'localhost' WITH GRANT OPTION;

FLUSH PRIVILEGES;
```

#### Se connecter (en local)
Ensuite tu peux tester via en sortant de mariadb via : `exit` puis lancer la commande : `mariadb -u tommy -p`

#### Se connecter à distance
Si on veut accéder à MariaDB(dans Debian qui est dans WSL) directement depuis le terminal de windows, créez d'abord l'utilisateur qui pourais se connecter depuis un autre PC via :
```cmd
CREATE USER 'tommy'@'172.25.64.1' IDENTIFIED BY 'TsyMaintsyTAFITA';

GRANT ALL PRIVILEGES ON *.* TO 'tommy'@'172.25.64.1' WITH GRANT OPTION;

FLUSH PRIVILEGES;
```
Et enfin il suffit d'utiliser cet identifiant directement depuis le terminal du PC à distant(172.25.64.1) via la commande :
```cmd
mysql -u tommy -p -h 172.25.74.16
```
___NB:___ 172.25.74.16 est l'IP du debian(WSL) qui contient MariaDB. On peut aussi mettre '%' pour cibler tous les IPs.

##### Configuration:
Pour qu'on puisse se connecter depuis ce PC distant, il faut aussi que MariaDB ecoute sur son IP. Il faut donc éditer le fichier de configuration :
```cmd
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```
et remplacez `bind-address            = 127.0.0.1` par `bind-address            = 127.0.0.1,172.25.64.1` (ou tout simplement 0.0.0.0 pour cibler tous les IPs).\
Puis lancez la commande `sudo service mariadb restart` pour prendre compte la nouvelle configuration.\
On peut vérifier via la commande `sudo ss -tlnp | grep mariadb` que mariadb écoute bien ces IPs avec le port dédié.


___
## A retenir:
* bind-address = l'adresse de la **maison**
* user@'%' ou user@'192.168.133.11' = **qui(à distant)** a le droit d'entrer dans la maison