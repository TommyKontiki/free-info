Putty Xming
Aller vers le [menu principal](index.md)

## Document
1. Télécharger putty et xming(https://sourceforge.net/projects/xming/)
2. Lancez Xming(A vérifier l'icone X en bas à droite)
3. Lancez Putty puis configurer
   - Session : **ip** et **port**
   - SSH -> x11 -> Fait ceci :\
     ![configuration de x11](/assets/putty-xming.png)
4. Revenez dans session et ouvrez la connexion
   
### Commande de test:
`xeyes`\
`xclock`

### Configuration supplémentaire:
Du coté serveur (debian en mode console):
```cmd
sudo apt update
sudo apt install x11-apps
```
Puis:
```cmd
sudo nano /etc/ssh/sshd_config
```
Et mettez "
X11Forwarding yes
X11UseLocalhost yes
"
```cmd
sudo systemctl restart ssh
```

### Debug
`echo $DISPLAY`