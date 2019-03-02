# Mise en place

Dans cette section nous allons détaillé comment mettre en place le projet en utilisant git et unity.

## Installer Unity Hub

Dans un soucis de modularité, il est conseillé d'utiliser [Unity Hub](https://unity3d.com/fr/get-unity/download) pour ensuite installer la bonne version d'Unity. Unity Hub va vous permettre de mieux gérer les versions d'Unity et d'importer vos projets Unity plus facilement sans vous soucier de la version installer sur votre ordinateur.

## Installer git

Git est le gestionnaire de version du projet (ne pas confondre avec les versions d'Unity), il va vous permettre de cloner le dépôt sur votre ordinateur, de modifier le projet et d'envoyer vos modifications sur le dépôt. Vous pouvez le télécharger [ici](https://git-scm.com/downloads)

## Installer git-lfs

Git-lfs est un utilitaire pour git permettant la gestion de fichier volumineux (comme les fichier 3d, les textures, etc...). L'utilitaire est utiliser dans le dépôt pour éviter un téléchargement trop long lors du clonage du dépôt. Télécharger git-lfs [ici](https://git-lfs.github.com/)

## Importer le projet

- Commencer par cloner le projet (si vous utilisez git shell sur windows)
```
git clone https://github.com/YannDub/SlayersOnline-Utils-Unity.git
```
- Installer Unity 2018.3.6f1 (ou plus) à l'aide d'Unity Hub en allant dans l'onglet "Installs"
- Importer le projet en cliquant sur "Open" et sélectionnez le dossier où le projet a été cloné