# Ludothèque pour Windows

**[⬇ Télécharger la dernière version](https://github.com/Magnarus/ludotheque-releases/releases/latest/download/Ludotheque-Setup.exe)** (Windows 10 et 11, environ 120 Mo)

Ce dépôt ne contient que les installeurs : chaque version est dans l'onglet [Releases](https://github.com/Magnarus/ludotheque-releases/releases).

![Démo de la Ludothèque : étagère, fiche d'un jeu, planning, statistiques et bilan de l'année](demo/apercu.webp)

*Démo de 36 s avec une collection fictive. [Version vidéo en meilleure qualité (MP4, 8 Mo)](https://github.com/Magnarus/ludotheque-releases/raw/main/demo/ludotheque-demo.mp4).*

---

Ludothèque range ta collection de jeux vidéo comme une étagère de boîtes. Elle se remplit toute seule depuis tes comptes Steam, PlayStation, Nintendo et Xbox, et tu peux aussi ajouter tes jeux à la main. Tout reste sur ton PC : il n'y a ni compte à créer ni abonnement.

## 1. Installer

1. Télécharge **Ludotheque-Setup.exe** avec le lien ci-dessus, puis double-clique dessus.
2. Windows peut afficher un écran bleu **« Windows a protégé votre ordinateur »**. Ce message s'affiche parce que l'appli n'est pas signée par un éditeur payant, ce qui est normal pour une appli faite maison. Clique sur **« Informations complémentaires »**, puis sur **« Exécuter quand même »**.
3. L'installation se fait toute seule, en quelques secondes, sans droits administrateur. L'appli s'ouvre ensuite, et un raccourci **Ludothèque** est ajouté au menu Démarrer et sur le Bureau.

## 2. Relier tes comptes (onglet « Connexions »)

Au premier lancement, ta ludothèque est vide. Clique sur **« Connecter mes comptes »**. Tu n'es pas obligé de tout relier : prends seulement les plateformes que tu utilises.

### Steam (5 minutes, une seule fois)

1. Clique sur le lien **steamcommunity.com/dev/apikey**. Il s'ouvre dans ton navigateur ; connecte-toi à Steam si besoin.
2. Dans « Nom de domaine », écris `localhost`, coche la case d'acceptation et clique sur « Enregistrer ». Copie la clé affichée : 32 lettres et chiffres.
3. Dans l'appli, colle la clé, puis l'adresse de ton profil Steam. Pour la trouver, clique sur ton pseudo dans Steam, puis « Profil », et copie l'adresse de la page (par exemple `https://steamcommunity.com/id/ton-pseudo`).
4. Clique sur **Enregistrer** : l'appli vérifie le profil et importe tes jeux.

> Si aucun jeu n'apparaît, ton profil est sans doute privé. Dans Steam : Modifier le profil → Paramètres de confidentialité → « Détails des jeux » : **Public**.

**En option**, le bouton **« Se connecter à Steam »** ouvre la page de connexion officielle de Steam. Une fois connecté, l'appli récupère tes **dates d'achat** et les **prix payés**. Cette connexion expire au bout de quelques semaines : reconnecte-toi quand la synchro te le dit.

### PlayStation

Clique sur **« Se connecter à PlayStation »**. Une fenêtre du site officiel de Sony s'ouvre. Connecte-toi normalement (adresse e-mail, mot de passe, code de vérification si tu en as un). La fenêtre se ferme toute seule une fois la connexion faite, puis tes jeux PS4 et PS5 arrivent avec ton temps de jeu et tes trophées.

La connexion dure environ **deux mois**. Ensuite, la synchro te demande de te reconnecter : clique simplement sur « Se reconnecter ».

**En option, dates et prix d'achat** : Sony ne les donne pas à l'appli. Demande-lui une copie de tes données personnelles (demande d'accès aux données, sur le site PlayStation). Quelques jours plus tard, tu reçois un fichier **DataReport-….zip**. Dans la carte PlayStation, clique sur **« Importer l'export Sony »** et choisis ce fichier. Chaque jeu acheté sur le Store reçoit alors sa vraie date et le prix payé (0 € pour un jeu PS Plus). Les jeux en boîte ne sont pas touchés.

### Nintendo

Clique sur **« Se connecter à Nintendo »**. Une fenêtre du site officiel de Nintendo s'ouvre : connecte-toi comme d'habitude : e-mail et mot de passe Nintendo, ou « Se connecter avec Google / Apple » si c'est ainsi que tu as créé ton compte. Une fois connecté, la fenêtre se ferme et tes jeux Switch et Switch 2 sont importés.

Il arrive qu'une fenêtre **« Sécurité Windows »** te propose une clé d'accès dès l'ouverture de la page Nintendo. Utilise-la si tu en as une, sinon clique sur **Annuler** et connecte-toi normalement.

La liste Nintendo est lue au moment de la connexion. Après de nouveaux achats, clique sur **« Mettre à jour »**.

### Xbox

Clique sur **« Se connecter à Xbox »**. L'appli affiche un code à 8 lettres. Ouvre **microsoft.com/link** dans ton navigateur, tape ce code, connecte-toi avec ton compte Microsoft (celui de ta Xbox) et accepte l'accès demandé par « Ludothèque ». L'appli le détecte toute seule et importe tes jeux.

Microsoft ne donne que les jeux **lancés au moins une fois** (Xbox Series, Xbox One, Xbox 360, PC via l'appli Xbox), avec ton gamerscore et ton temps de jeu. Il ne donne ni la date ni le prix d'achat, et ne fait pas la différence entre un jeu acheté et un jeu Game Pass : masque ou corrige ces jeux dans leur fiche. La connexion se renouvelle toute seule à chaque synchro.

> **Ton mot de passe ne passe jamais par l'appli.** Tu le tapes directement sur le site officiel (Sony, Nintendo ou Steam, ou Google / Apple pour Nintendo), dans une fenêtre qui ne peut afficher que ces sites. L'appli garde seulement le « jeton » de connexion que le site lui donne, comme le ferait ton navigateur.

## 3. Au quotidien

- **Synchroniser** (en haut à droite) : relit tes comptes pour ajouter tes nouveaux jeux. Un bandeau montre l'avancement ; la première synchro peut prendre quelques minutes.
- **+ Ajouter un jeu** : pour un jeu en boîte ou d'une autre plateforme. Tape le titre, choisis le jeu dans la liste : la jaquette est ajoutée automatiquement.
- Clique sur un jeu pour ouvrir sa fiche : statut (à faire, en cours, terminé…), note, prix, prêt à un ami…
- Sous la jaquette, la fiche liste les **extensions** (DLC) achetées sur le PlayStation Store ou Steam. Passe la souris sur l'une d'elles pour voir sa date et son prix. Pour un jeu en boîte, Nintendo ou Xbox, ajoute-les avec **« + Ajouter une extension »**.
- **Planning** : les jeux que tu veux acheter, avec leur date de sortie et leurs prix.
- **Stats** : ta collection en chiffres. L'onglet **« Bilan de l'année »** montre, année par année, les jeux que tu as commencés, terminés ou abandonnés, tes achats et tes heures de jeu.
- Dans la fiche, **« Commencé le »** et **« Terminé le »** se remplissent quand tu changes le statut. Les dates marquées « estimée » viennent de tes sessions de jeu ou de la date d'achat : corrige-les si besoin.
- Pour les jeux Nintendo et ceux ajoutés à la main, Nintendo ne donne ni le temps de jeu ni la dernière partie : renseigne-les dans la fiche. Les heures comptent alors dans le bilan de l'année.

## 4. Tes données

Tout est enregistré sur ton PC, dans le dossier :

```
%APPDATA%\Ludotheque
```

Pour l'ouvrir, colle cette ligne dans la barre d'adresse de l'Explorateur de fichiers. Le fichier important est **`ludotheque.db`** : copie-le de temps en temps sur une clé USB ou dans ton cloud pour avoir une sauvegarde.

## 5. Mettre à jour

Reviens sur cette page et retélécharge l'installeur avec le lien du haut : il donne toujours la dernière version. Ferme l'appli et lance le nouvel installeur. Il remplace l'ancienne version et **garde ta collection et tes connexions**.

## 6. Désinstaller

Paramètres Windows → Applications → **Ludothèque** → Désinstaller. Tes données restent dans `%APPDATA%\Ludotheque` : en réinstallant, tu retrouves tout. Pour les effacer définitivement, supprime ce dossier.
