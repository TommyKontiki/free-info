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