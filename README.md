# 3D Forge

Un jeu où l'on fabrique ses propres armes, pièce par pièce, avant de s'en servir. Version de développement : tout peut encore changer.

## Installer

Windows 10 ou 11, 64 bits. Dans la page [Releases](https://github.com/3DGang/3DForge/releases/latest), prendre l'un des deux :

- **`3DForge-win-Setup.exe`** : permet de choisir le dossier d'installation, installe le jeu pour le compte Windows utilisé, sans droits d'administrateur, puis le lance.
- **`3DForge-win-Portable.zip`** : à extraire dans un dossier, puis ouvrir `3D Forge.exe`. Rien n'est installé.

Les autres fichiers servent aux mises à jour. Le jeu n'est pas signé : Windows peut afficher un avertissement au premier lancement.

## Mettre à jour

Le jeu cherche les nouvelles versions sur cette page et propose de les installer depuis son menu. Il n'envoie aucune donnée personnelle ; comme pour toute page web, GitHub voit l'adresse IP.

## Ce que l'installateur crée

| Élément | Emplacement |
|---|---|
| Le jeu et ses mises à jour | Un dossier « 3D Forge » à l'emplacement choisi ; par défaut, `%LocalAppData%\Programs\3D Forge` |
| Deux raccourcis « 3D Forge » | Bureau et menu Démarrer |
| L'entrée de désinstallation, pour ton compte seulement | `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Uninstall\3DForge` |
| Un journal | `%LocalAppData%\velopack` |
| Sauvegardes et réglages, créés par le jeu | `%AppData%\Godot\app_userdata\3D Forge` |

## Désinstaller

Paramètres de Windows, Applications, « 3D Forge », Désinstaller. Cela retire le jeu, les raccourcis et l'entrée de désinstallation. Les sauvegardes et le journal restent : supprimer leurs dossiers à la main pour tout effacer. La version portable partage les mêmes sauvegardes.
