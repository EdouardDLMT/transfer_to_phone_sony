---
title: Récupérer les RAW du A7R II sur iPhone (100 % local)
---

# Récupérer les RAW du A7R II sur iPhone — 100 % local

Objectif : transférer les photos RAW (`.ARW`) du boîtier Sony vers l'iPhone via le
Wi-Fi du boîtier, **sans ordinateur et sans application payante**.

Principe : l'app **Recipe Lab** déjà installée sur le boîtier expose un petit serveur
HTTP quand on active **« Transfer to phone »** (adresse affichée à l'écran, par
exemple `192.168.122.1:8080`). L'iPhone, connecté au Wi-Fi du boîtier, interrogue
cette API directement. Deux méthodes ci-dessous : la plus simple (Safari) et une
version automatisée avec l'app **Shortcuts** d'iOS (native et gratuite).

## 1. Prérequis (boîtier + iPhone)

1. Sur le A7R II : Recipe Lab → **Transfer to phone** (maintenir `MENU`).
   Noter à l'écran :
   - le nom du Wi-Fi (ex. `DIRECT-3rE0 : ILCE-7RM2`) et son **mot de passe** ;
   - l'**adresse du serveur** (ex. `192.168.122.1:8080`).
2. Sur l'iPhone : **Réglages → Wi-Fi** → rejoindre le réseau du boîtier avec ce mot de passe.
3. Si iOS demande la permission **accès au réseau local** (pour Shortcuts ou Safari), autoriser.

> Si l'adresse affichée diffère de `192.168.122.1:8080`, remplacer cette adresse
> dans toutes les URL ci-dessous.

## 2. Méthode simple, sans Shortcut

1. Dans **Safari**, ouvrir `http://192.168.122.1:8080/api/files` :
   la page affiche la liste des fichiers de la carte, avec des chemins comme
   `DCIM/100MSDCF/DSC00001.ARW`.
2. Pour télécharger un RAW, ouvrir dans Safari :
   `http://192.168.122.1:8080/files/DCIM/100MSDCF/DSC00001.ARW`
   (remplacer par le chemin réel affiché à l'étape 1).
3. Safari télécharge le fichier : il arrive dans l'app **Fichiers** (dossier
   Téléchargements). Pour le développer : **Lightroom Mobile**, **Darkroom** ou
   **Halide** lisent le format ARW.

Pour visualisation rapide sans télécharger l'original, un aperçu JPEG :
`http://192.168.122.1:8080/api/preview?path=DCIM/100MSDCF/DSC00001.ARW&size=small`

Limites : manipulation manuelle, photo par photo.

## 3. Méthode Shortcut « RAW Camera » (automatique)

Dans l'app **Shortcuts**, créer un raccourci avec ces actions **dans cet ordre** :

1. **Obtenir le contenu de l’URL**
   - URL : `http://192.168.122.1:8080/api/files`
   - Méthode : `GET`. Ne pas cocher « Demander où exécuter ».
2. **Obtenir le dictionnaire depuis l’entrée**
   (l’entrée est automatiquement le résultat de l’étape 1 ; convertit le JSON).
3. **Obtenir la valeur du dictionnaire** : clé `files`
   → obtient la liste des fichiers de la carte.
4. **Répéter avec chaque** : répétition sur cette liste `files`.
   Dans la boucle, ajouter :
5. **Obtenir la valeur du dictionnaire** (élément de la répétition) : clé `type`.
6. **Si** : `type` est égal à `arw`.
   Dans le Si :
7. **Obtenir la valeur du dictionnaire** (élément de la répétition) : clé `path`.
8. **Ajouter à la variable** : ajouter ce `path` à une variable nommée `ListeRAW`
   (mode ajout ; créer la variable si le sélecteur de variable le propose).
9. Fermer le **Si** puis la boucle **Répéter**.
10. **Choisir dans la liste** : options = variable `ListeRAW`.
    À l’exécution, l’iPhone affiche les RAW disponibles ; celui choisi transmet
    son chemin à l’étape suivante.
11. **Texte** : écrire `http://192.168.122.1:8080/files/` puis coller la variable
    « chemin sélectionné » à la suite, dans le même champ.
12. **Obtenir le contenu de l’URL** : URL = résultat de l’étape 11.
    **Cocher « Demander où exécuter »**. Nommer le raccourci `RAW Camera`.

## 4. Utilisation du raccourci

1. Activer **Transfer to phone** sur le boîtier et être connecté à son Wi-Fi.
2. Lancer le raccourci **RAW Camera**.
3. Choisir le RAW dans la liste proposée.
4. Dans la fenêtre **« Où exécuter ? »**, choisir **Enregistrer le fichier** :
   le RAW est téléchargé puis enregistré dans l’app **Fichiers** (choisir le
   dossier, par exemple Téléchargements).
5. Développer ensuite dans Lightroom Mobile, Darkroom ou Halide.

## 5. Dépannage

- **Serveur injoignable** : vérifier que l’iPhone est sur le Wi-Fi du boîtier,
  que « Transfer to phone » est actif, et que l’adresse IP est bien celle
  affichée à l’écran du boîtier (elle peut changer).
- **Fichier enregistré sans extension** : le renommer avec l’extension `.ARW`.
- **Chemin contenant des espaces** : les remplacer par `%20` dans l’URL.
- **Transfert lent** : le lien Wi-Fi du boîtier débite environ 1 Mo/s ; un RAW
  de 42 Mpx (50–80 Mo) demande donc 1 à 2 minutes.
- **Réinitialiser Recipe Lab** : Recipe Lab → Settings → Setting Reset.
