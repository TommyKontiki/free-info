# Commande Linux(Debian)
Aller vers le [menu principal](index.md)

## Document
### Filesystem Hierarchy Standard (FHS)
#### Programmes et bibliothèques:
- **/usr** : l'essentiel des programmes, bibliothèques et documentations installés.
- **/bin** : commandes de base (ls, cp, cat).
- **/sbin** : commandes d'administration (fdisk, reboot).
- **/lib** et **/lib64** : bibliothèques partagées nécessaires aux programmes.
- **/opt** : logiciels tiers installés à part.
  
#### Configurations et données :
- **/etc** : fichiers de configuration du système et des services.
- **/home** : dossiers personnels des utilisateurs (/home/hagamainty).
- **/root** : dossier personnel de l'administrateur.
- **/var** : données qui changent souvent (logs, caches, bases de données, souvent les sites web dans /var/www).
- **/srv** : données servies par le serveur (web, FTP).
- **/tmp** : fichiers temporaires. Le fond vert signale que tout le monde peut y écrire.

#### Dossiers virtuels, générés en mémoire
- **/proc** : informations sur les processus et le noyau.
- **/sys** : informations sur le matériel et les pilotes.
- **/dev** : périphériques représentés comme des fichiers.
- **/run** : données d'exécution depuis le démarrage (PID, sockets).

#### Montage et divers
- **/mnt** : montages temporaires ou manuels.
- **/media** : montage des supports amovibles (clé USB, CD).
- **/boot** : fichiers de démarrage.
/lost+found : fichiers récupérés après une réparation du système de fichiers ext4.
- **/init** : le programme de démarrage propre à WSL, à ne pas toucher.

# Courses (https://www.geeksforgeeks.org/linux-unix/30-days-of-linux/)
## Operating system
- Software
- Operate, control, coordinate the hardware and ressources

## Linux architecture:
1. Hardware
2. Kernel
3. Shell
4. Application

**System Libraries and Utilities(ex: GNU C Library (glibc))**: provides standard functions and APIs that applications use to interact with the kernel
**Parents**: Debian, Red Hat, Arch

**Find the current OS**:
```cmd
grep -E '^(VERSION|NAME)=' /etc/os-release
```