# Hearthstats

**Assistant et statistiques pour Hearthstone Champs de bataille, en Duos et en solo. Tes données restent sur ton PC.**

Hearthstats lit le journal que Hearthstone écrit pendant tes parties. Il en tire ton historique, tes
statistiques par carte et par héros, et affiche les informations utiles directement sur le jeu.

![Hearthstats pendant une partie : résultats sous les cartes de Bob, elo des adversaires à gauche, tribus et liste des serviteurs à droite](images/en-jeu.webp)

*Image de démonstration : les pseudos et les elo sont inventés.*

> ⚠️ **Version alpha.** Des bugs sont possibles, et le format des données peut évoluer entre deux
> versions. Tes retours sont les bienvenus.

---

## 📥 Téléchargement

➡️ **[Télécharger la dernière version](../../releases/latest)**, dans la section *Assets* :

- **Windows** : `Hearthstats-Setup-<version>.exe`, puis lance-le.
- **Linux** : `Hearthstats.AppImage`, **à partir de la version 0.9.0** (voir plus bas).

### Windows : avertissement au premier lancement
L'application n'est pas signée par un certificat payant. Windows peut donc afficher
**« Windows a protégé votre ordinateur »** :

1. Clique sur **Informations complémentaires**.
2. Puis sur **Exécuter quand même**.

### Linux : version en test
La version Linux arrive avec la 0.9.0. Elle est toute récente : l'historique et les statistiques d'abord, les blocs
affichés sur le jeu **ne sont pas encore au point**.

1. Range `Hearthstats.AppImage` dans un dossier à toi : l'app s'y mettra à jour toute seule.
2. Rends le fichier exécutable : clic droit, *Propriétés*, *Autoriser l'exécution*, ou `chmod +x Hearthstats.AppImage`.
3. Lance-le.

L'app cherche Hearthstone dans Lutris, Steam, Bottles, Heroic et Faugus. Si elle ne le trouve pas, elle te demande
son dossier. Un souci ? Dis-moi ta distribution, ton bureau (GNOME, KDE…) et ton lanceur.

---

## ✨ Pendant la partie

- **Choix du héros** : ta place moyenne au-dessus de chaque héros proposé, à partir de 5 parties. Survole un héros
  pour voir la carte de son compagnon.
- **Conseil sous chaque carte** : ton taux de victoire avec chaque serviteur proposé par Bob, **à ce tour**,
  avec le nombre de combats. Survole une carte pour voir le détail. En dessous de 5 combats, aucun taux n'est
  affiché. L'app décrit tes résultats, elle ne te dit pas quoi acheter.
- **Tribus de la partie** : elles apparaissent dès que Bob ou un combat les prouve, en 3 tours environ.
- **Liste des serviteurs** : ceux des tribus trouvées, à filtrer par tribu et par palier.
- **Elo des joueurs** : d'après le classement public de Blizzard, qui commence à 8 000. L'elo d'un adversaire se
  précise après ton premier combat contre lui. Si plusieurs joueurs classés portent le même nom, l'app affiche
  une fourchette.
- **Compteurs de bonus** : gemmes de sang, sorts et serviteurs de la taverne.
- **Compagnon de Lei** : la carte que Lei te donnerait, au moment du choix.

Chaque bloc s'allume ou s'éteint, dans les Réglages ou depuis la barre affichée en jeu.

## 📊 Entre les parties

- **Statistiques par carte** : serviteurs et compagnons tour par tour, sorts que tu achètes, cartes chronodistordues
  proposées et prises. À filtrer par saison et par patch.
- **Bilan par héros** : place moyenne et part de tops.
- **Historique** : héros, coéquipier, classement, plateaux, résultat de chaque combat.
- **Rejeu des combats**, coup par coup, tant que Hearthstone garde le journal de la partie (quelques jours).
  Sauvegarde un combat pour pouvoir le revoir ensuite.
- **Six thèmes** : Atelier gobelin, Horde, Alliance, Rêve d'émeraude, Clair et Sombre.
- **Cartes à jour** : l'app récupère les nouvelles cartes à son démarrage.

| Une carte, tour par tour | Le rejeu d'un combat |
| --- | --- |
| ![Taux de victoire d'une carte à chaque tour](images/par-tour.webp) | ![Rejeu d'un combat, avec les deux plateaux et des boutons de lecture](images/rejeu.webp) |

![Les six thèmes](images/themes.webp)

---

## 🖥️ Prérequis

- **Windows 10 ou 11**, ou **Linux** à partir de la version 0.9.0 (Ubuntu 22.04 ou plus récent, ou équivalent).
- **Hearthstone** installé. À partir de la 0.9.0, l'app active elle-même le journal du jeu : si elle te le demande,
  relance Hearthstone une fois.
- **Hearthstone en plein écran** pour le choix du héros, le conseil, l'elo et les compteurs de bonus. En mode
  fenêtré, l'app ne sait pas où sont les cartes et n'affiche pas ces blocs. L'elo demande aussi un écran 16:9 ou plus large.

---

## 🔒 Confidentialité

- Ton historique et tes statistiques sont sur ton PC, dans `%AppData%/Hearthstats` (Windows) ou
  `~/.config/Hearthstats` (Linux). Ils y restent après une mise à jour.
- À partir de la 0.9.0, l'app complète deux fichiers de réglages de Hearthstone, `log.config` et `client.config`,
  pour activer le journal. Elle garde une copie des originaux à côté.
- **Aucun compte, aucune télémétrie.** L'app n'envoie ni tes parties, ni ton pseudo, ni celui des autres joueurs.
- Elle se connecte à Internet seulement pour télécharger :
  - les **cartes et leurs images** (HearthstoneJSON) ;
  - le **classement public** de Blizzard, si le bloc Elo est allumé. La liste est téléchargée en entier, puis les
    pseudos sont cherchés sur ton PC ;
  - les **polices d'écriture** (Google Fonts) ;
  - les **mises à jour** de l'app (GitHub).

### Pronostics en test
À chaque combat, l'app calcule tes chances de gagner et les compare au résultat. Rien ne s'affiche en jeu tant que
ce n'est pas fiable. Pour aider, tu peux enregistrer le bilan dans les Réglages et me le transmettre : il ne contient
aucun pseudo, et rien ne part sans toi.

### ⚠️ Option « Tribus dès le début »
Cette option existe sous **Windows seulement** et elle est **éteinte par défaut**. Elle affiche les 5 tribus
dès le tour 1, en lisant leur liste dans la mémoire de Hearthstone. Elle ne modifie rien dans le jeu et n'envoie rien.

**Le contrat de Blizzard interdit ce type de lecture : ton compte pourrait être sanctionné.** À toi de choisir. Un
antivirus peut aussi réagir. Sans cette option, l'app se contente du journal écrit par le jeu.

---

## 🔄 Mises à jour

L'app vérifie à son démarrage s'il existe une nouvelle version. Si oui, un bandeau te propose de la
**télécharger**, puis de **redémarrer** pour l'installer.

---

## ℹ️ À propos

Le **code source est privé** : ce dépôt ne contient que les fichiers à télécharger et les notes de version.

Hearthstats est un projet indépendant, sans lien avec Blizzard Entertainment. Hearthstone® est une marque de
Blizzard Entertainment, Inc.
