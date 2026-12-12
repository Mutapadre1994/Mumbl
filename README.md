<p align="center">
  <img src="docs/icon.png" width="128" alt="Logo Mumbl" />
</p>

<h1 align="center">Mumbl</h1>

<p align="center">
  <b>Le carnet de création musicale pour Android.</b><br/>
  Écris tes paroles, enregistre tes mélodies au bon endroit, et ne perds plus jamais une idée.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇️ Télécharger la dernière version</b></a>
</p>

---

## Pourquoi Mumbl ?

Une idée de mélodie arrive toujours au mauvais moment. On l'enregistre dans le dictaphone, on note les paroles ailleurs… et trois semaines plus tard, impossible de savoir quel vocal correspond à quel couplet. Pire : une mise à jour, un téléphone changé, et des centaines d'idées disparaissent.

**Mumbl** réunit le texte et les vocaux **dans la même note**, et enregistre tout **automatiquement** dans un vrai dossier de ton téléphone.

## Fonctionnalités

### 🎙 Des vocaux au milieu de ton texte
Place le curseur où tu veux, même au milieu d'une ligne, et appuie sur **● REC**. Le vocal s'insère **exactement à cet endroit**, sous forme d'une petite pastille dans le texte. Tu peux écrire juste avant et juste après, sur la même ligne.

```
Couplet 1  [▶ Mélodie couplet 0:42]  la suite des paroles…
Refrain    [▶ Refrain 1 1:10]
```

- **Mini-lecteur fixe** en bas de la note : lecture / pause, barre de progression à faire glisser, ↺ 10 s / 10 s ↻. Il pilote le dernier vocal touché, ou le premier de la note.
- **Toucher** une pastille : lecture / pause. **Appui long** : réécouter depuis le début, renommer, déplacer vers une autre note, supprimer.
- Les vocaux sont **protégés** : la touche Retour arrière ne peut pas les effacer par erreur.

- **REC sans ouvrir l'app** : un **bouton rond « Mumbl »** sur ton écran d'accueil, ou la **tuile « REC Mumbl »** dans les réglages rapides (le menu qu'on tire du haut de l'écran). Une nouvelle note s'ouvre et l'enregistrement démarre aussitôt. Pour les ajouter en un clic : Réglages ⚙ → **Enregistrement instantané**.
- **Pause / Reprise** pendant un enregistrement, dans le même vocal.
- L'enregistrement **continue écran verrouillé** (une notification permet de revenir à la note).
- **Nomme tes vocaux** (« Prise 2 », « Mélodie refrain »…) ou **déplace-les** vers une autre note.
- Fichiers clairement nommés : `Refrain 1 - Mister fox - 2026-11-15 15h28.m4a` (nom du vocal, titre de la note, date et heure d'enregistrement), mis à jour automatiquement si tu renommes la note.
- Qualité **AAC 48 kHz, stéréo** si ton micro le permet, en fichiers `.m4a` lisibles partout (PC, Mac, logiciels de musique).

### ✍️ Outils d'écriture
- **Mise en forme** : **gras**, *italique*, souligné, ~~barré~~ (barre B · I · U · S).
- **↶ Annuler / ↷ Rétablir** : un passage effacé par erreur revient en un toucher.
- **§ Repères de structure** : insère INTRO, COUPLET 1, PRÉ-REFRAIN, REFRAIN, PONT, OUTRO (ou un nom libre) comme petits titres en couleur. Le **Plan du morceau** liste les sections : toucher pour y aller, appui long pour renommer ou supprimer.
- **123 Compteur de syllabes** (optionnel) : le nombre de syllabes au bout de chaque ligne, pour caler tes vers. Le calcul suit les règles du français (e muet, élision) ; il reste approximatif sur quelques cas.

### 🎸 Accords au-dessus des paroles (mode TAB)
Touche **TAB** dans la barre d'outils : une ligne d'accords apparaît au-dessus de chaque ligne de paroles, et **le clavier écrit dedans**, au-dessus de la lettre où se trouve le curseur.
- **Tape l'accord** (Am, G7, Lam, C/E…) : il se place au-dessus de la lettre.
- **Espace** avance d'une lettre vers la droite, **Retour arrière** efface ou recule, **Entrée** passe à la ligne suivante.
- Touche une lettre des paroles pour y déplacer le curseur d'accords.
- **Toucher un accord** : le modifier, le décaler lettre par lettre avec **◀ ▶**, ou le supprimer.
- L'accord reste **accroché à sa lettre** si tu modifies les paroles. Retouche **TAB** pour revenir à l'écriture des paroles : les accords restent affichés.
- Dans `note.txt`, les accords s'écrivent au format **ChordPro** : `War [Am]isn't murder`.
- À l'export des paroles, choisis **avec ou sans accords** (texte aligné ou PDF).

### 🎹 Instru, tempo et métronome
- **Ajoute une instru** à une note (menu ⋮) : elle est copiée dans le dossier de la note et se joue **en boucle**. Elle continue pendant que tu enregistres, pour poser ta mélodie **par-dessus la prod** (avec des écouteurs).
- **Outils musicaux** (à activer dans Réglages ⚙) : **tempo (BPM)** avec bouton **TAP**, **tonalité** de la note, et **métronome** ♩ au tempo du morceau.

### 🏷 Marqueurs personnels
Ajoute **autant de marqueurs que tu veux** à chaque note, chacun avec une **couleur** et une **étiquette** (« Refrain », « À finir », « Projet X »…), même plusieurs de la même couleur. Les marqueurs déjà utilisés se réutilisent en un toucher.
Ils apparaissent sur la liste et servent de **filtres** en haut de l'écran. **Appui long sur un filtre** pour supprimer ce marqueur de toutes les notes (avec confirmation ; les notes ne sont pas touchées).

### ☑️ Sélection multiple
**Appui long** sur une note pour passer en mode sélection, puis touche les autres notes pour les ajouter. En haut :
- **☑ Tout sélectionner**
- **🏷 Ajouter un marqueur** à toutes les notes sélectionnées
- **⇪ Partager** : un seul `.zip` avec toutes les notes et leurs vocaux (mail, WhatsApp, Drive…)
- **🗑 Supprimer** : vers la corbeille, avec confirmation
- **⋮** (une seule note) : Renommer, Dupliquer, Marqueurs, Exporter les paroles (texte ou **PDF**)

### 🕓 Historique des versions
Mumbl garde automatiquement les anciennes versions du texte de chaque note (jusqu'à 50). Couplet effacé par erreur ? Menu ⋮ de la note → **Historique des versions** → **Restaurer**.

### 🔎 Et aussi
- **Accueil personnalisé** : un bandeau de couleur avec une salutation et une petite phrase qui change selon l'heure et le jour.
- **📌 Épingler** les morceaux en cours en haut de la liste.
- **Recherche** dans toutes tes notes (titres, paroles, étiquettes, noms de vocaux, tempo, tonalité), **sans se soucier des accents**. La note s'ouvre directement au bon passage.
- **Personnalisation** : mode Jour / Nuit / Automatique, **6 couleurs** pour l'app (l'icône change avec), et **image de fond** au choix pour l'accueil et pour les notes. L'opacité du bandeau d'accueil est réglable.
- **Export complet** de toutes tes notes en un seul `.zip` (Réglages ⚙).
- Sans pub, sans compte, sans connexion internet.

## 🛡 Tes idées ne se perdent pas

C'est le cœur de l'app.

| Situation | Ce qui se passe |
|---|---|
| Tu écris | Sauvegarde automatique pendant la frappe. Aucun bouton à toucher. |
| Le téléphone s'éteint en plein enregistrement | Le vocal est récupéré au prochain lancement. |
| Tu effaces ou réécris du texte | Les anciennes versions restent dans l'historique de la note. |
| Tu supprimes une note ou un vocal | Il est déplacé dans la corbeille. Seul toi peux la vider (avec confirmation). |
| Tu désinstalles l'app ou tu fais une mise à jour | Tes notes restent dans `Documents/Mumbl`. |
| Tu changes de téléphone | Copie le dossier `Documents/Mumbl` ou utilise la synchronisation cloud. |

### Où sont mes fichiers ?
Tout est stocké en **fichiers normaux**, lisibles sans l'app :

```
Documents/Mumbl/
├── Mon morceau - 2026-11-15 13h27/
│   ├── note.txt                         ← le texte de la note
│   ├── Refrain 1 - Mon morceau - 2026-11-15 13h28.m4a    ← les vocaux
│   └── Mon morceau - 2026-11-15 13h31.m4a
├── Idée de refrain - 2026-11-16 09h02/
│   └── …
└── _Corbeille/                          ← notes et vocaux supprimés
```

Dans `note.txt`, chaque vocal apparaît à sa place sous la forme `[audio: fichier.m4a | Nom du vocal]`, et la mise en forme s'écrit `**gras**`, `*italique*`, `++souligné++`, `~~barré~~`.

### ☁️ Synchronisation avec Google Drive ou OneDrive
Mumbl n'a pas besoin d'internet : la synchronisation passe par une app dédiée, simple et fiable.

1. Ouvre **Réglages ⚙ → Synchronisation cloud**.
2. Touche **Google Drive** ou **OneDrive** pour installer *Autosync for Google Drive* ou *Autosync for OneDrive*.
3. Dans Autosync, connecte ton compte et choisis le dossier **`Documents/Mumbl`** du téléphone.

Chaque nouvelle note et chaque vocal partent alors automatiquement dans ton cloud.

## 📲 Installation

1. Sur ton téléphone Android, ouvre la page **[Releases](../../releases/latest)**.
2. Télécharge le fichier **`Mumbl-vX.apk`** (dans « Assets »).
3. Ouvre le fichier téléchargé. Android te demande d'**autoriser l'installation depuis cette source** : accepte.
4. Si **Play Protect** affiche un avertissement, c'est normal pour une app qui ne vient pas du Play Store : choisis **« Installer quand même »**.

### Premier lancement
- **Accès aux fichiers** : l'app te demande d'activer « Accès à tous les fichiers ». C'est indispensable pour écrire tes notes dans `Documents/Mumbl`, un dossier qui survit à la désinstallation de l'app.
- **Micro** et **notifications** : demandés au premier appui sur REC.

### Mettre à jour
Télécharge simplement le nouvel `.apk` et installe-le **par-dessus** l'ancien. Tes notes ne bougent pas.

## ❓ Questions fréquentes

**Quelle version d'Android faut-il ?**
Android 8.0 ou plus récent.

**L'app envoie-t-elle mes données quelque part ?**
Non. Mumbl ne demande même pas l'accès à internet. Tes notes restent sur ton téléphone (et dans ton cloud si tu actives la synchronisation).

**Pourquoi l'autorisation « accès à tous les fichiers » ?**
Pour enregistrer tes notes dans un dossier normal du téléphone plutôt que dans l'espace privé de l'app, qui est effacé à la désinstallation. C'est ce qui garantit que tu ne perds rien.

**Puis-je ouvrir mes vocaux dans mon logiciel de musique ?**
Oui, ce sont des `.m4a` standards : FL Studio, Ableton, Logic, GarageBand, Audacity, etc.

**Comment récupérer une note supprimée ?**
Réglages ⚙ → **Corbeille**, puis touche la note pour la restaurer. Le bouton **Vider** supprime définitivement son contenu, après un message d'avertissement.

