# Academy

Un guide Windows pour les joueurs : des fiches courtes, un guide pas à pas et un glossaire illustré. Tout se lit hors ligne.

Projet communautaire non officiel, fait en **vibecoding** : une IA écrit le code et les textes, et dessine les schémas, à partir d'idées et de choix humains.

**[Voir le site d'Academy](https://foxi6.github.io/academy/)** : l'application en images, et comment l'installer.

## Le Compagnon

Une fenêtre à poser sur un second écran. Pendant que vous jouez, elle n'affiche que ce qui compte maintenant : par où passer, quoi faire, et comment prendre ceux que le jeu vient de citer. Après la partie, elle montre vos trajets sur la carte, ce qui a bien marché et ce qui vous a coûté cher.

![Le Compagnon pendant une partie : le chemin sur la carte, la consigne, et les chars d'en face](https://foxi6.github.io/academy/images/compagnon.webp)

## Installer

**[Télécharger la dernière version](https://github.com/Foxi6/academy-versions/releases/latest)**, fichier `Installer-Academy-X.Y.Z.exe`, puis ouvrez-le. Il installe Academy pour vous seul, sans droits d'administrateur, avec un raccourci dans le menu Démarrer.

Il faut Windows 10 ou 11, en 64 bits.

**Windows affiche « Windows a protégé votre ordinateur » ?** Academy est récente et n'a pas de certificat payant : Windows ne la connaît pas encore. Cliquez sur « Informations complémentaires », puis « Exécuter quand même ». Téléchargez Academy uniquement depuis son site ou depuis cette page. L'empreinte SHA-256 de l'installateur est indiquée sous chaque version ; pour la comparer, ouvrez PowerShell dans le dossier du fichier :

```powershell
Get-FileHash .\Installer-Academy-X.Y.Z.exe
```

## Mises à jour

Academy les propose elle-même dans **Paramètres › Mises à jour**, et rien ne s'installe sans votre accord. Chaque version est signée : l'application refuse un fichier modifié ou qui ne vient pas d'ici. Vos favoris, votre historique et vos réglages sont sauvegardés avant.

## Signaler une erreur

Un chiffre dépassé, un conseil faux ? Le bouton « Signaler une erreur », au bas de chaque fiche, prépare le message pour vous. Sans l'app, [ouvrez un message à compléter](https://github.com/Foxi6/academy-versions/issues/new?title=Erreur%20dans%20Academy&body=%3C%21--%20Compl%C3%A9tez%20ci-dessous%2C%20puis%20envoyez%20avec%20le%20bouton%20vert.%20Tout%20le%20monde%20peut%20lire%20ce%20message%20%3A%20n%27y%20mettez%20rien%20de%20personnel.%20--%3E%0A%0A%2A%2AO%C3%B9%20est%20l%27erreur%20%3F%2A%2A%20%28la%20fiche%2C%20le%20v%C3%A9hicule%2C%20ou%20la%20page%20du%20site%29%0A%0A%0A%2A%2AQu%27est-ce%20qui%20ne%20va%20pas%20%3F%2A%2A%0A%0A). Relisez, puis envoyez : il faut un compte GitHub, gratuit. Le message est public, n'y mettez rien de personnel.

## Désinstaller

Paramètres de Windows › Applications › Applications installées › Academy. Vos favoris, votre historique et vos réglages sont gardés, sauf si vous demandez de les effacer.

## Vie privée

Academy n'a pas de compte et n'envoie ni identifiant, ni statistique, ni contenu. Elle contacte GitHub pour savoir si une version est sortie, une fois par jour au plus, et pour la télécharger si vous l'acceptez. Comme pour toute page web, GitHub voit alors votre adresse IP. Vous pouvez couper cette recherche dans les paramètres. Un signalement d'erreur part de votre navigateur, et seulement si vous l'envoyez vous-même.

## Le Compagnon et le jeu

Le Compagnon a sa propre fenêtre, à poser sur un deuxième écran. Pendant que le jeu tourne, il ouvre lui-même une petite page sur votre ordinateur : le Compagnon la lit, sans rien y changer, pour choisir ses conseils. Il y prend l'état de votre véhicule, votre place sur la carte, vos départs, les points à prendre, le fil de la partie et son résultat. Il ne dit jamais où sont les ennemis, et rien de ce qu'il lit ne quitte votre PC. L'éditeur du jeu ne valide aucun outil extérieur : celui-ci non plus. Academy n'ajoute rien par-dessus le jeu et ne touche ni à ses fichiers, ni à sa mémoire, ni à vos commandes.

« S'ouvrir avec le jeu » est éteint au départ. Si vous l'allumez, Academy attend le jeu en veille, sans fenêtre, dès l'ouverture de Windows. Vous pouvez aussi la couper dans Paramètres de Windows › Applications › Démarrage.

Le code source est privé ; ce dépôt ne contient que les versions à installer.
