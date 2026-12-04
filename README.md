<img width="1584" height="396" alt="Bannière Github Readme" src="https://github.com/user-attachments/assets/cf6bfc21-8608-43b5-98d1-5147d5b7335a" />

# ShellSurNetcat
Implémentation progressive d'un système d'exécution de commandes à distance (Remote Shell) en architecture client-serveur, entièrement développé en **Bash** et reposant sur l'utilitaire réseau **Netcat** (`nc`).



Ce projet a été réalisé dans le cadre du module de système d'exploitation UNIX à **Polytech Dijon** (Université Bourgogne Europe).



---



## 📋 Table des matières



- [Fonctionnalités & Architecture](#-fonctionnalités--architecture)

- [Structure du dépôt](#-structure-du-dépôt)

- [Prérequis et Configuration](#-prérequis-et-configuration)

- [Utilisation par exercice](#-utilisation-par-exercice)

  - [Exercice 1 : Premiers pas avec Netcat](#exercice-1--premiers-pas-avec-netcat)

  - [Exercice 2 : Exécution de commandes à distance](#exercice-2--exécution-de-commandes-à-distance)

  - [Exercice 3 : Sécurité basique via mot de passe](#exercice-3--sécurité-basique-via-mot-de-passe)

  - [Exercice 4 : Sécurité avancée avec chiffrement](#exercice-4--sécurité-avancée-avec-chiffrement)

- [Limites connues](#-limites-connues)

- [Licence](#-licence)



---



## 🚀 Fonctionnalités & Architecture



Le projet met en pratique les concepts fondamentaux des systèmes Unix :

- **Communication réseau TCP** via `nc` en mode écoute (`-l`) et client.

- **Tubes nommés (FIFO)** (`mkfifo`) pour rediriger de manière bidirectionnelle les flux d'entrée/sortie entre Netcat et l'interpréteur Bash.

- **Exécution dynamique** via `eval` et redirection des erreurs (`2>&1`) vers le client.

- **Authentification** par gestion d'état (`$AUTH`) et externalisation des secrets dans un fichier `.env`.

- **Chiffrement symétrique** des flux réseau par substitution monoalphabétique (`tr`).



---



## 📁 Structure du dépôt



    .

    ├── .env.example        # Modèle de configuration (mot de passe et clé de chiffrement)

    ├── ex1.sh              # Serveur basique renvoyant la date et un message d'accueil

    ├── ex2.sh              # Serveur interactif exécutant les commandes reçues

    ├── ex3.sh              # Serveur avec authentification par mot de passe

    ├── ex4-server.sh       # Serveur authentifié avec chiffrement des flux

    ├── ex4-client.sh       # Client associé chiffrant les requêtes et déchiffrant les réponses

    ├── encode.sh           # Script de chiffrement par substitution

    └── decode.sh           # Script de déchiffrement par substitution



---



## ⚙️ Prérequis et Configuration



### Prérequis

- Environnement **Linux / Unix** avec **Bash**

- Utilitaire **Netcat** (`nc`)

- Commandes standard GNU (`mkfifo`, `grep`, `cut`, `tr`, `date`)



### Installation & Permissions

Clonez le dépôt et rendez les scripts exécutables :



    git clone <url-du-repo>

    cd <nom-du-repo>

    chmod +x *.sh



### Configuration (`.env`)

Pour les exercices 3 et 4, créez un fichier `.env` à la racine du projet :



    PASSWORD=azerty

    KEY=QWERTYUIOPASDFGHJKLZXCVBNM



> **Note :** `KEY` doit être une permutation complète des 26 lettres de l'alphabet en majuscules.



---



## 💻 Utilisation par exercice



### Exercice 1 : Premiers pas avec Netcat

Serveur persistant (boucle `while true`) écoutant sur le port `12345` en `localhost`, qui renvoie la date système et un message de bienvenue à chaque connexion.



- **Serveur :** `./ex1.sh`

- **Client :** `nc localhost 12345`



### Exercice 2 : Exécution de commandes à distance

Ajout d'une boucle `while read line` et de `eval` pour exécuter les commandes envoyées par le client et lui retourner `stdout` et `stderr` (`2>&1`).



- **Serveur :** `./ex2.sh`

- **Client :** `nc localhost 12345` (puis saisir des commandes comme `ls`, `pwd`, `echo 2+3 | bc`)



### Exercice 3 : Sécurité basique via mot de passe

Blocage de l'exécution tant que le client n'a pas saisi le mot de passe défini dans `.env`.



- **Serveur :** `./ex3.sh`

- **Client :** `nc localhost 12345` (saisir le mot de passe configuré dans `.env` avant d'envoyer des commandes)



### Exercice 4 : Sécurité avancée avec chiffrement

Chiffrement de bout en bout des commandes et des réponses à l'aide des scripts `encode.sh` et `decode.sh`.



- **Serveur :** `./ex4-server.sh`

- **Client :** `./ex4-client.sh`



---



## ⚠️ Limites connues



- **Chiffrement (Ex. 4) :** La substitution monoalphabétique utilisée par `encode.sh` et `decode.sh` ne traite que les 26 lettres de l'alphabet et **supprime la casse** (conversion majuscules/minuscules). Les chiffres, espaces et caractères spéciaux transitent en clair.

- **Usage pédagogique :** L'utilisation de `eval` sur des entrées réseau expose la machine hôte à des exécutions arbitraires ; ce projet est strictement destiné à un cadre éducatif en réseau local (`localhost`).



---



## 📄 Licence



Ce projet est distribué sous la licence **[Creative Commons Attribution - Pas d'Utilisation Commerciale - Partage dans les Mêmes Conditions 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr)**.



[![License: CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr)
