# Lancer Debian dans WSL
Aller vers le [menu principal](index.md)

Pour lancer la machine dans WSL, suits ces étapes:
1. Appuyez sur la touche **windows** et __R__ en même temps
2. Saisissez : `cmd` puis tapez sur la touche **Entrée** 
3. Lancez cette commande : `wsl -d Debian`

# Mot de passe de l'utilisateur non connu
Allez dans CMD de windows, puis lancez pour se connecter en tant que root:
```cmd
wsl -d kali-linux -u root
```

Puis lancer :
```cmd
ls /home
```

Et enfin tapez:
```cmd
passwd <user_dans__/home>
```