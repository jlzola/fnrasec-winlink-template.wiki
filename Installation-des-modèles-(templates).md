# Installation des templates Winlink FNRASEC

Cette page explique comment installer les modèles de messages (templates) de la FNRASEC pour Winlink Express, soit [manuellement](https://github.com/jlzola/fnrasec-winlink-template/wiki/Installation-des-mod%C3%A8les-(templates)#1-installation-manuelle-des-templates) en téléchargeant la dernière version depuis GitHub, soit [automatiquement](https://github.com/jlzola/fnrasec-winlink-template/wiki/Installation-des-mod%C3%A8les-(templates)#2-installation-automatique-des-templates-via-fnrasec-winlink-template-installexe) via le programme d'installation.

## 0. Prérequis
- Winlink Express déjà installé.
- Accès à internet 


## 1. Installation manuelle des templates


### Étapes

1. **Télécharger la dernière version des templates**
   - Rendez-vous sur [la page de la derniere version des templates releases du dépôt fnrasec-winlink-template](https://github.com/jlzola/fnrasec-winlink-template/releases/latest).
   - Dans la partie `Assets`, Téléchargez le fichier `templates-XX.Y.Z.zip`.
     _Où XX.Y.Z est le numéro de la version. Exemple `templates-25.9.6.zip`._

2. **Extraire les fichiers**
   - Décompressez le fichier `templates-XX.Y.Z.zip` téléchargé dans un dossier temporaire.

3. **Copier les templates**
   - Copiez tous les fichiers `.html` et `.txt` extraits.
   - Collez-les dans le dossier `C:\RMS Express\Global Folders\Templates\FNRASEC\`.
     _Il est conseillé de créer un sous dossier avec la version des templates. Exemple : `C:\RMS Express\Global Folders\Templates\FNRASEC\25.9.6\`_

4. **Redémarrer Winlink Express**
   - Fermez et relancez Winlink Express pour que les nouveaux modèles soient pris en compte.

5. **Vérification**
   - Dans Winlink Express, allez dans **Nouveau message > Sélectionner un modèle > Global Templates > FNRASEC > XX.Y.Z**.
     _Exemple : `C:\RMS Express\Global Folders\Templates\FNRASEC\25.9.6\`_
   - Vérifiez que les nouveaux modèles apparaissent dans la liste.


## 2. Installation automatique des templates via fnrasec-winlink-template-install.exe

### Prérequis
- Votre système est sous Windows (x64)
- Winlink Express déjà installé.
- Le programme [fnrasec-winlink-template-install.exe](https://github.com/jlzola/fnrasec-winlink-template-install/releases/latest) téléchargé et extrait.

### Étapes

1. **Exécuter le programme d'installation**
   - Double-cliquez sur `fnrasec-winlink-template-install.exe`.

2. **Choisir les options d'installation des templates**
   - Le programme propose des options pour installer.
   - Suivez les instructions.
     _Il est conseillé de laisser tout par défaut en appuyant sur la touche ENTRER à chaque question._

3. **Validation**
   - Le programme télécharge et installe automatiquement les derniers templates dans le bon dossier.
   - Redémarrez Winlink Express si nécessaire.

4. **Vérification**
   - Dans Winlink Express, allez dans **Nouveau message > Sélectionner un modèle > Global Templates > FNRASEC > XX.Y.Z**.
     _Exemple : `C:\RMS Express\Global Folders\Templates\FNRASEC\25.9.6\`_
   - Vérifiez que les nouveaux modèles apparaissent dans la liste.


## Dépannage

- **fnrasec-winlink-template-install.exe ne fonctionne pas sur votre ordinateur** : Procéder à une installation manuelle des templates.
- **Modèles non visibles** : Vérifiez que les fichiers `.html` et `.txt` sont bien dans `C:\RMS Express\Global Folders\Templates\FNRASEC\` (ou un sous dossier.
- **Erreur de téléchargement** : Assurez-vous d'avoir une connexion internet stable et les droits d'écriture sur le dossier d'installation.


## Ressources utiles

- [Dépôt fnrasec-winlink-template](https://github.com/jlzola/fnrasec-winlink-template)
- [Dépôt fnrasec-winlink-template-install](https://github.com/jlzola/fnrasec-winlink-template-install)
- [Documentation officielle Winlink sur les templates](https://winlink.org/WinlinkExpressForms)


