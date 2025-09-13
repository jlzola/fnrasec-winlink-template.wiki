# Installation manuelle de Winlink et VARA

Ce guide détaille la procédure d'installation et de configuration manuelle de Winlink Express et VARA pour une utilisation avec une radio.

## Prérequis

- Un PC sous Windows (recommandé pour Winlink Express).
- Une radio compatible (ex : Yaesu, Icom, Kenwood).
- Un câble de connexion radio/PC (USB ou série).
- Les logiciels :
  - [Winlink Express](https://winlink.org/)
  - [VARA HF/FM](https://downloads.winlink.org/VARA%20Products/)

## Étapes d'installation

### 1. Installation des logiciels

1. Téléchargez et installez **Winlink Express**.
2. Téléchargez et installez **VARA HF** ou **VARA FM** selon votre bande de fréquence.
3. Redémarrez votre PC.

### 2. Configuration de la radio

1. Connectez votre radio au PC via le câble adapté.
2. Dans Winlink Express, allez dans **Options > Open Rig Control** et sélectionnez votre modèle de radio.
3. Configurez le port COM et les paramètres audio.

### 3. Configuration de VARA

1. Lancez VARA et sélectionnez le bon port COM.
2. Dans Winlink Express, allez dans **Options > VARA Modem** et sélectionnez le modem VARA installé.
3. Testez la connexion en envoyant un message de test à une station RMS.

### 4. Installation des modèles de messages

1. Téléchargez les modèles depuis le dépôt [fnrasec-winlink-template](https://github.com/jlzola/fnrasec-winlink-template/releases).
2. Copiez les fichiers `.html et .txt` dans le dossier `C:\RMS Express\Global Folders\Templates`.
3. Redémarrez Winlink Express pour charger les nouveaux modèles.

### 5. Test et validation

1. Envoyez un message de test à une station RMS proche.
2. Vérifiez la réception et l'envoi des emails via radio.

## Dépannage

- **Problème de connexion radio** : Vérifiez le câble et le port COM.
- **Problème de modèle** : Assurez-vous que les fichiers `.xml` sont dans le bon dossier.

## Ressources

- [Documentation officielle Winlink](https://winlink.org/WinlinkExpressForms)
- [Guide VARA HF](https://www.n1clc.com/2022/06/winlink-email-using-vara-hf.html)
