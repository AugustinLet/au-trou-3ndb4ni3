# Au trou !

## Tenir ce fichier à jour (consigne pour chaque conversation)

- **Le lire avant de toucher au jeu**, et le corriger dès qu'une information devient fausse : règle, nom de fonction, commande, piège. Modifier la section concernée, ne pas empiler un journal.
- **À la fin de chaque session**, remplacer entièrement « Où on en est » (6 lignes au plus) et cocher `TODO.md`.
- **Ce fichier est public** : `./publier.sh` l'envoie sur github.com avec le jeu. Ne jamais y mettre de nom de personne ou d'employeur, d'adresse mail, de mot de passe ni de clé secrète.
- **Ce qui est sur github.com** : le jeu publié et ce fichier, rien d'autre. `jouer.py`, `TODO.md` et tous les dossiers `outils-*`, `appli/`, `trailer/` et `serie/` cités plus bas sont seulement sur le PC.
- **Où modifier** : sur le PC, dans `en-ligne/`, jamais dans `publie/`, que `publier.sh` réécrit. Sans accès au PC, modifier `index.html` dans le dépôt et l'écrire dans « Où on en est » : il faudra reporter le changement dans `en-ligne/index.html` (les seules différences normales sont la ligne `noindex`, la ligne `version` et les 6 lignes de `appli/tete.html`). `publier.sh` refuse d'envoyer tant que ce n'est pas récupéré.

## Où on en est

- **Dernière session (2026-12-27)** : l'admin d'un salon peut retirer quelqu'un de la prochaine partie, et le site se met à jour tout seul, même installé comme une appli. L'Aventure, passée un moment en carte illustrée, est revenue en liste, avec le tutoriel en première case de chaque chapitre. État partagé en version 10.
- **État** : tout est dans `en-ligne/index.html`, traduit dans les 7 langues, testé en simulation (Chrome, et moteur de Safari pour la liste) et publié. Jouable sans le PC : https://augustinlet.github.io/au-trou-3ndb4ni3/ Seuls le jeu publié et ce fichier (`publie/`) sont sous git ; les outils, le trailer et la série n'ont aucune sauvegarde.
- **Prochaine étape** : à la prochaine publication, vérifier sur un vrai téléphone que l'appli installée se met à jour seule. Faire relire le tamoul par quelqu'un qui le parle.
- **Vidéos** : épisode 1 « Le boulon » rendu (`serie/ep01/au-trou-ep01.mp4`). Court film « Au cas où » (`serie/film/`, voir son `LISEZMOI.md`) : rendu **en pause à la demande du joueur**, à relancer avec `./rendre.sh "B H"` quand il le dit (1 h 45 environ). Voix de synthèse pas validées à l'oreille.
- **À tester** : sur un vrai iPhone (icône, encoche, son, glissé), retrait d'un joueur avec de vrais amis, et avec quelqu'un qui découvre le jeu. Voir `TODO.md`.

## Le projet

Jeu de plateau au tour par tour : pousser les engins de chantier des autres dans le trou. Seul contre des robots, à 2-4 sur le même PC, ou en ligne (chacun sur son appareil, QR code). **Priorité à la version PC** : mobile natif et Play Store sont reportés, ne pas relancer le sujet sans demande.

- Lancer : `python3 jouer.py` (Ctrl+C pour tout fermer). Le jeu s'ouvre sur http://127.0.0.1:47621.
- **Site** : https://augustinlet.github.io/au-trou-3ndb4ni3/ (GitHub Pages, dépôt public et gratuit, branche `main`). Après une modification : `./publier.sh "ce qui change"` l'envoie sur github.com. Le lien se donne aux amis, pas aux inconnus : garder le nom au hasard et `noindex`. Hors du PC, le jeu n'a pas besoin de `jouer.py` : `address()` prend l'adresse de la page, et celui qui crée le salon joue.
- `en-ligne/index.html` : **tout le jeu**, dans un seul fichier, sans étape de construction. C'est la source, on l'édite directement.
- `en-ligne/langues/xx.js` : traductions, **générées** (ne pas éditer), voir plus bas.
- `en-ligne/arrivee.html` : petite page que reçoivent les téléphones. Elle télécharge `index.html` en 6 morceaux découpés par `jouer.py`, puis l'affiche à sa place.
- `appli/` : ce qui fait du site une appli installable (icône, ouverture en plein écran sur Android, sans barre d'adresse sur iPhone) : `manifest.webmanifest`, `tete.html` ajouté au `<head>` par `publier.sh`, icônes dessinées par `icones.py`. Site seulement, pas `jouer.py`. Pas de fonctionnement hors ligne : il faut Internet pour ouvrir le jeu.
- `jouer.py` : serveur local + tunnel. Il lit les fichiers une fois au démarrage, donc **le relancer après chaque modification**.
- `index.html` (racine), `ancienne-version.html`, `en-ligne-v4.html` : anciennes versions, gardées telles quelles.

## Dans index.html

1. **Langues** : `tr('texte français',{var})` et `trn(un, plusieurs, n)`. La clé est le texte français.
2. **Moteur** (entre `/*MOTEUR` et `/*FIN MOTEUR*/`), sans affichage : `MAPS`, `PUZZLES` (38 énigmes, 9 chantiers), `TUTOS`, `INTRO` (tutoriel), `BANK` (224 énigmes du jour), `move`, `blast`, `plan`, `levelTick`, `levelState`. Puis les robots : `simple` (facile, moyen), `smart` (difficile).
   **Effondrement** (`nextCrack`) : au hasard, du bord vers le centre, pareil pour tous, avec deux règles à garder. Jamais d'îlot (`cut`), et chacun a le temps de sortir ses engins en un tour de 2 actions (`stuck`). Si aucune dalle ne convient, rien ne se fissure pendant un tour, puis on prend le moindre mal, sinon une partie pourrait ne jamais finir.
   **Engins au choix** (`fleet`, `crew`) : les 3 de base par défaut. Même composition pour tous, à la même place vue de chaque camp ; tirage au sort s'il y en a plus que de places. Réglés au salon (`NET.doc.fleet`) ou avant une partie locale, gardés dans `M.fleet`.
   **Nombre par équipe** (`units`, `NET.doc.nb`, `M.nb`) : 0 = selon le terrain (5 ou 6 à 2 joueurs, 4 sinon), ou 1 à 4 ; les places gardées sont tirées au sort, les mêmes pour tous. À 2 joueurs, avec moins de 3 engins, il faut tous les faire tomber (`winner`). Le tirage garde toujours un engin capable de pousser.
   **Engins spéciaux** (mêmes règles partout) : la grue roule de 1 ou 2 cases, au choix du joueur (`two` dit s'il y a un choix, `one` = une seule case), ne pousse personne et s'arrête avant un obstacle ou un trou. Pelleteuse et bétonnière choisissent une case voisine (`job`, 1 action) ; bouger ou se faire pousser avant la fin annule le travail. Il se termine au début du prochain tour de leur joueur (`finish`), ou, en Aventure où il n'y a pas de tours, **après le coup suivant** (`levelTick`). La dalle du milieu ne se creuse pas. 3 coulées par manche ou par énigme (`POURS`), sinon deux bétonnières reboucheraient tout et la partie ne finirait jamais.
   **Numéros de coup** (`play1`, champ `fin` des énigmes) : 0 à 3 avancer, 4 dynamite, 5 à 8 creuser ou couler, 9 à 12 grue d'une seule case. Dans `BANK` : `nesox`, puis `NESO`, puis `hdbg`.
3. **Réseau** : client MQTT maison vers deux relais publics (EMQX, HiveMQ). Chaque appareil publie **l'état complet** du salon ; le plus grand `seq` gagne, à égalité le plus petit `id`. Une pause, une arrivée ou un retrait cède devant un coup joué au même instant.
   **Rôles** : le PC qui héberge (`hosting`) crée le salon en spectateur (`NET.watch`, adresse `?ecran`) et garde le droit de lancer et de régler (`boss`). « Jouer aussi » prend une place libre ou celle d'un robot ; sinon on s'assoit au-delà des camps en cours (`seats[i]` avec `i >= P`) et on entre à la partie suivante. Pour connaître son camp, passer par `place`, jamais par `seats.indexOf`. La partie finie, chaque joueur peut relancer (`next`, `deal`) : le nombre de camps suit ceux qui sont là.
   **Retirer quelqu'un de la prochaine partie** (`ban`, `tryBan`, `banList`, fenêtre `#bans`) : réservé à `boss`, au salon, dans le Menu et à la fin. Deux listes d'appareils dans l'état : `off` = ne jouera pas la prochaine, `sat` = ne joue pas celle en cours (`off` devient `sat` au départ d'une partie, événement `n`). Le retiré garde sa place jusqu'au départ, regarde, puis se réinscrit seul après 6 s, derrière ceux qui attendaient. Compter les joueurs avec `staying()`, pas avec `seats`. Une demande se répète 4 s et s'annule dès qu'une partie démarre, sinon la personne en manquerait deux.
   **QR code** : chaque appareil l'affiche (salon, Menu pendant la partie, écran de fin). Il mène au tunnel du PC : le PC doit rester allumé avec la page du salon ouverte.
4. **Comptes** (facultatifs, pseudo + mot de passe, sans mail) : `CLOUD`, `connect`, `sync`, `blend`, `leaveAcc`. Rien au démarrage : le compte est proposé une seule fois (`offer`, `.offre`, `autrou-sans`), sur l'écran de la première victoire (match contre un robot ou énigme), jamais en ligne. Le bouton Compte reste au menu. Firebase garde les mots de passe, Firestore un seul texte par joueur (`joueurs/<uid>`, champ `t`), règles dans `outils-comptes/regles-firestore.txt`. On garde toujours le meilleur des deux appareils (`blend`) ; deux écritures en même temps se relisent (`updateTime`). Se déconnecter remet l'appareil à zéro, seulement une fois la progression bien envoyée. **Si la liste des énigmes change** (`PUZZLES.length`), `readCloud` refusera les anciens comptes : y écrire la reprise, comme `oldProg`. Pas de protection contre la triche, c'est voulu.
   **Mises à jour** (`checkVersion`, `update`, `VERSION`) : `appli/site.sh`, appelé par `publier.sh`, écrit l'empreinte de la page dans `<meta name="version">` et dans `version.json`. À l'ouverture, au retour dans l'appli et toutes les 10 min, le jeu compare les deux. En retard, il se recharge au menu, jamais pendant une partie ni dans un salon ; une partie en pause est gardée et le bouton `#bMaj` propose d'installer. Un lien de salon attend la vérification (2,5 s au plus), car deux versions de l'état partagé ne se voient pas. Deux essais automatiques au plus, pour ne jamais tourner en rond. Version affichée en bas des Réglages. Rien de tout ça avec `jouer.py` (pas de version). Ne pas ajouter de service worker : c'est lui qui garderait une vieille page.
5. **Vidéo** (`showVideo`, `VIDEO`) : bouton des Réglages, version légère du trailer (`trailer/au-trou-web.mp4`, 720p, 6 Mo) servie par le site publié, même depuis le PC, jamais par le tunnel. Rien ne se charge avant le clic, fermer coupe le téléchargement.
6. **Interface** : le menu garde 9 boutons ; langue, son, chrono, plein écran et vidéo sont dans la fenêtre Réglages (`#opts`, bouton `#bSet`, point rouge sur iPhone tant que le mode d'emploi du plein écran n'a pas été ouvert). `act` (jouer un coup) → `present` (animer) → `pass`. `ADV` = énigme en cours, `NET` = salon en ligne, `S` = plateau, `M` = match.
   **Aventure en liste** (`showAdv`, `nextSite`, `school`) : un bloc par chapitre, vignettes des vrais plateaux, un clic lance l'énigme. **Tutoriel** = première case de chaque chapitre (`.tu`), jaune avec « D'abord, le tutoriel » tant qu'il n'est pas fait. Jaune = à faire maintenant (`.cur`), vert = réussi. Un chapitre fermé tient sur une ligne avec un cadenas (`.shut`). Une carte illustrée façon village a été essayée puis retirée à la demande du joueur (trop chargée, plus c'est simple mieux c'est) : gardée dans `propositions/carte-aventure/`, ne pas la remettre sans demande.
   **Aide sur le plateau** : `marks` dessine tout ce que l'engin choisi peut faire. `reach` calcule où il finit (case grise pointillée, glissade comprise), flèche rouge = quelqu'un tombe, signe interdit « 3 > 2 » = file trop lourde (`wall`). **Case « Afficher les indications »** (`indic`, `autrou-indic`, cochée par défaut) : poids sur les engins et panneau rouge « 3 > 2 ». Décochée (`body.muet`), ni l'un ni l'autre ; le poids se lit sous le plateau et dans la fiche, et un coup refusé reste expliqué par une phrase. Deux cases (`.ci`), une seule visible : en haut sur PC, sous les boutons sur téléphone. **Bulle de rappel** (`rappelle`, `.rap`, `autrou-rappel`) : fléchée vers cette case au début de chaque partie, une fois par visite en Aventure, jamais en tutoriel ni pour un spectateur, jusqu'à « Ne plus me le rappeler ». Le chrono l'attend, sauf en ligne. Ce qui reste à jouer (actions, ou coups en Aventure) est écrit en petit dans le coin en haut à droite du plateau (`#left`).
   **Repères des cases** (`axes`) : lettres en bas, chiffres à gauche, A1 en bas à gauche. Une case garde le même nom pour tous, donc ils tournent avec le plateau (`view`) : un joueur assis sur le côté lit les lettres à gauche.
   **Dessin des engins** : trois autres styles ont été proposés (`propositions/engins.html`), le joueur a préféré garder la vue de dessus actuelle. Un coup refusé est toujours expliqué (`refus`), une case spéciale aussi quand on la touche (`ground`). Engin à soi sur une dalle rouge : cerclé de rouge (`.sos`).
   **Fiche d'un engin** (`spyOn`, `spyDraw`, couche `#spy`) : un toucher sur un engin adverse, même hors de son tour ou en spectateur, montre force, poids, règle et cases accessibles. Si l'engin choisi peut le pousser, un toucher le pousse ; appui long (0,5 s) pour la fiche.
   **Dynamite en deux fois** (`dynamite`, `zone`) : le premier appui montre la zone et ses propres pertes, le second fait sauter, toucher ailleurs annule.
   **Plein écran** (`goFull`, `plein`, `wantFull`) : par défaut, demandé au premier clic, car un navigateur le refuse sans geste. Quitté à la main, on n'insiste pas pendant la visite ; le bouton (Réglages et Pause) retient le choix dans `autrou-plein`. Échap reste la pause là où le navigateur le permet (`keyboard.lock`). `sansBarre` (appli installée ou F11) se relit à chaque fois : une page rechargée en plein écran démarre avant d'en être sortie. iPhone et iPad : Apple le réserve aux vidéos, donc le bouton explique comment poser l'icône ; il n'apparaît que sur le site, qui a l'icône.
   **Téléphone couché** (`orientation:landscape` et 500 px de haut au plus) : plateau au milieu, infos à gauche, commandes à droite (`#ctl`). Le plateau bloque le défilement du doigt : il doit toujours tenir entier à l'écran.
   **Animations** : grossir avec `scale`, pas `transform: scale()`, sur un élément déjà tourné (les flèches), sinon il perd son sens. La chute (`.pc.fall`) est en `!important` : une autre animation posée sur l'engin l'empêcherait de disparaître (c'est arrivé avec `hop`).
   **Tutoriel** (`INTRO`, 8 scènes) : une idée par scène, valeurs de l'engin toujours affichées. « Sauter l'étape » passe une scène, « Passer le tutoriel » mène au but du jeu. Dans les textes, dire « action », pas « coup », pour ce qu'on dépense dans un tour.

Règles à respecter :
- **Changer la forme de l'état partagé** : mettre à jour `validDoc` et augmenter la version (`v:10` et le sujet `autrou10/`), sinon une vieille page ouverte mélange les deux.
- **Sécurité des messages** : ils viennent de relais publics. N'accepter que des entiers et des identifiants courts ; les noms passent par `tidy`, qui interdit `< > & "`.
- **Progression des joueurs** (localStorage `autrou-*`) : ne jamais la perdre. Si la liste des énigmes ou des missions change, écrire la reprise de l'ancien format (exemples : `oldProg`, `newDay`). Remplacer une énigme à la même place garde l'étoile déjà gagnée.
- **Plateau tourné** (`view`) : en ligne, chacun voit son camp en bas. Tester les affichages dans les 4 sens.
- **Tenues** : le châssis peut changer, jamais l'outil (lame, rouleaux, godet), et la couleur de l'équipe reste dominante.
- **Boulons** : `pal.b` = total gagné, **ne baisse jamais** (il donne le grade). Les achats sont dans `pal.o` (`{article: prix payé}`, article = lettre + numéro : `k` modèle, `h` chapeau, `m` motif, `r` réaction). Ce qui reste à dépenser = `purse()`, affiché par `.cash` / `showCash`. Donc ne jamais changer l'ordre de `MODELS`, `HATS`, `PAINTS`, `REACTS` : ajouter à la fin.
- **Boutique** (`skins`, `pickSkin`, `buy`) : 2e valeur d'un article = prix, ou nom du succès qui le donne (pas à vendre). `deals()` : une tenue et une réaction à moitié prix par jour, les mêmes pour tous. `BEFORE` = anciens seuils : ce qui était déjà débloqué avant la boutique est offert (`owned`), ne pas y toucher. Comptes en `v:2` (une page d'avant demande de recharger au lieu d'effacer les achats).
- **Réactions** (`REACTS`, `react`, `hearRe`, `bubble`) : 4 gratuites, 7 à acheter, 4 à gagner par un succès. Message MQTT à part, sujet `r`, non gardé par le relais, qui ne touche pas à `NET.doc`. 1,3 s entre deux envois ; à la réception, doublons, rafales et inconnus sont ignorés. Rangée `.emo` sous les boutons et sur l'écran de fin, seulement pour ceux qui jouent.
- Toucher un de ses engins le sélectionne toujours ; pousser un allié se fait en glissant ou au clavier.

## Sécurité de jouer.py

Contrainte absolue : ne pas compromettre le PC. Deux serveurs, sur 127.0.0.1 seulement. Le tunnel (ssh vers localhost.run) ne mène qu'à celui des visiteurs, qui ne sait rendre que la page et les 6 fichiers de langue (dictionnaire `FILES`, aucun accès disque). Le tunnel s'ouvre quand un salon est créé et se ferme 4 min après. Ne pas élargir ça. La page a le droit d'appeler les deux relais et trois adresses de Google (comptes), et de lire la vidéo du site publié : ce sont des appels sortants du navigateur, rien n'entre dans le PC.

Limite connue : le tunnel gratuit est lent (10 à 40 s pour rejoindre) et change d'adresse. Les coups n'y passent pas. Le site publié n'a pas ce défaut, donc plus besoin de cloudflared.

## Tests (`outils-tests/`)

Pas de node : tout tourne dans Chrome sans fenêtre.
- `python3 essai.py ../en-ligne/index.html aventure-test.js 100` : joue un test dans la page. Options : taille `390,800` ou `1366,768`, et `LANGUE=ja` devant la commande.
- `aventure-test.js` (38 énigmes + parties contre robots), `tuto-test.js`, `tuto-engins-test.js` (tutoriels et travaux des engins spéciaux, au doigt), `langue-test.js` (restes de français, débordements ; à lancer dans chaque langue), `bascule-test.js` (avec `LANGUE=en` seulement), `jour-test.js` (avec `390,800 jour-avant.js` à la fin).
- `liste-test.js` (`1366,768`, `820,1180`, `390,800`, `360,640`, `667,331`, et dans chaque langue) : liste de l'Aventure, tutoriel d'abord, chapitres fermés, rien ne déborde.
- `retrait-test.py 1|2|3` : retirer un joueur (salon et partie à 3 ; duel, absent et demandes pendant les coups ; cinq appareils). Lancer les trois ensemble, environ 1 min.
- `maj-test.py` : mise à jour automatique, 10 cas sur un faux site local (appli endormie, partie en cours, salon, site en retard ou cassé, lien de salon). 20 s.
- `python3 safari.py page.html test.js 100 390,664` : pareil que `essai.py`, dans WebKitGTK, le moteur de Safari (`PHOTO=x.png` pour une image). Ne montre ni la barre d'adresse, ni l'encoche, ni le blocage du son : un vrai iPhone reste nécessaire. Minimum iOS 16 (tailles en `cqw`, `color-mix` à partir de 16.2).
- `couche-test.js` (`844,340`, `667,331`, `740,360`) : téléphone couché, plateau entier et boutons visibles. `plein-test.py` : plein écran avec de vrais clics (PC, Android, iPhone simulé).
- `fiche-test.js` (`390,800`, `360,640` et `1366,768`) : fiches, cases grises, grue, coups refusés, zone de dynamite.
- `accueil-test.js` (`390,800`, `1366,768`, `667,331`) : premier lancement, menu, Réglages, compte proposé une seule fois.
- `erreur.py` : première erreur au démarrage de la page, à lancer après chaque modification.
- `testeurs.py` : banc pour faire jouer des agents qui ne connaissent pas le jeu (ils ne voient que l'écran et ne peuvent que toucher ; mode d'emploi en tête). Leur donner un personnage, interdire de lire le code, finir par le même questionnaire (poids, forces, dalles rouges, dynamite, but) pour comparer deux versions. Leur donner une **copie** de la page.
- `boulons-test.js` : compteur de boulons, à lancer en `390,800`, `360,640` et `1366,768`.
- `boutique-test.js` (mêmes 3 tailles) : achats, offres, reprise d'une ancienne progression, réunion de deux appareils, faux messages. `reactions-test.py [dossier photos]` : 1 PC et 3 téléphones simulés. `reactions-relais-test.py` : par les vrais relais.
- `langue-test.js` se lance avec `LANGUE=en` (ou es, de, ja, zh, ta) : en français il signale tout. 4 dépassements de 3 px en chinois, connus.
- `video-test.py` : bouton Vidéo dans un vrai Chrome, avec ce qui est téléchargé (`site` : avec la vidéo du vrai site et les protections de `jouer.py`).
- `compte-vrai-test.py` : comptes et règles de la base avec le vrai Google ; crée deux comptes d'essai et les efface.
- `compte-test.js` : comptes, avec un faux Google dans la page (deux appareils, conflit, hors ligne, appareil partagé).
- `enligne-test.js` : à lancer deux fois en même temps, en ajoutant en tête `const CODE='ABC234',INDEX=0;` puis `INDEX=1` avec un code au hasard. Passe par les vrais relais.
- `moteur.sh 'expression' fichier.js` : évalue avec le moteur seul. `preuve.js` prouve qu'une énigme est faisable et que son minimum est exact. **Prouver toute nouvelle énigme** : `./moteur.sh "PUZZLES.map(preuve).filter(Boolean)" preuve.js` doit rendre `[]`. Énigmes du jour : `./moteur.sh 'banque(0,224)' preuve.js jour-preuve.js` (idem), et `./moteur.sh 'tours()' jour-preuve.js` (en miroir et tournées, sur 1792 jours).
- `python3 salon-test.py [dossier de photos]` : le jeu en ligne complet, 1 PC et 3 téléphones simulés avec un faux relais (50 s). `salon.py` est le banc lui-même, à réutiliser pour tout nouveau scénario ; il prend aussi des captures d'écran.
- `./moteur.sh 'banc(3,20)' effondrement.js` : parties entre robots, compte les îlots et les engins piégés (3 joueurs, 20 parties par terrain). `PAGE=autre.html` devant pour comparer deux versions.
- `python3 engins-salon-test.py [dossier de photos]` : choix des engins au salon, puis les 3 spéciaux joués au doigt, vus depuis 3 appareils.
- `./moteur.sh 'engins()' engins-test.js` : règles et équité sur tous les terrains. `nombre()` et `finsN(2)` : pareil avec 1 à 4 engins par équipe. `fins(2)`, `fuite(2)` (le pire cas) : les parties finissent. `forces(4)` : chutes provoquées par type d'engin. `valeur('pelle')` : % de duels gagnés avec cet engin à la place d'un bulldozer.
  Pelleteuse mesurée le 2026-12-22 (robots) : 47 % ± 3, presque un bulldozer. Creuser une dalle vide tout de suite n'y change rien (47 %), creuser derrière l'engin voisin non plus (49 %), force 2 donne 50 %. Règle gardée telle quelle.
- `python3 appli-test.py <adresse>` : Chrome accepte d'installer le site, icônes lisibles, ouverture sans barre.
- `python3 site-test.py https://augustinlet.github.io/au-trou-3ndb4ni3/` : deux téléphones simulés jouent par le vrai site.
- `python3 arrivee-test.py local` : page d'arrivée dans les 7 langues, morceaux coupés ou perdus. `python3 arrivee-test.py fr` : temps réel par le vrai tunnel (jouer.py arrêté).

## Énigmes (`outils-enigmes/`)

`gen.cpp` cherche et `desc.cpp` résout (g++ -O2 -std=c++17, mode d'emploi en tête de chaque fichier). Les règles du moteur sont recopiées dans `regles.h` : **toute règle changée dans le jeu doit l'être là aussi**, puis tout revérifier avec `preuve.js`. Énigme du jour : une par jour de semaine, 3 coups le lundi à 7 le dimanche, 32 semaines, puis en miroir ou tournées (`turnLevel`).

## Traductions (`outils-langues/`)

`cles.json` = textes français dans l'ordre ; `xx.txt` = une traduction par ligne, repère `@n` toutes les 10 lignes. Après avoir ajouté un texte dans le jeu : `python3 manquants.py`, compléter avec `python3 ajoute.py nouveau.json` (**à la fin** des fichiers), puis `python3 construire.py`, qui vérifie l'alignement et les variables. Un texte non traduit reste en français. Ajouter une langue : `LANGS` et les polices `:lang(xx)` dans `index.html`, le texte d'attente de `arrivee.html`, puis `jouer.py`, `ajoute.py`, `construire.py` et `arrivee-test.py`. Le tamoul a des signes de voyelle : les noms de joueurs les acceptent (`tidy`).

## Trailer (`trailer/`)

Vidéo de 31 s (1080p, 30 images/s), entièrement faite par script avec Blender 4.5 LTS portable (`~/Applications/blender-4.5.18-linux-x64/blender`, B ci-dessous). Musique et bruitages calculés en Python, donc libres de droits ; police Saira Stencil One (licence libre).

- `modeles.py` : engins, décor, effets, caméra. `plans.py` : les 11 plans (une scène Blender chacun, `p01`…`p11`). `son.py` → `son.wav`. `montage.py` : textes, flashs, son, export MP4.
- Refaire : `B -b --factory-startup -P construire.py` (→ `trailer.blend`), rendre les plans (`B -b trailer.blend -S 09_grue -a`, images dans `images/<plan>/`), `python3 son.py`, puis `B -b trailer.blend -P montage.py`. Tout refaire prend environ 25 min.
- Version légère pour le jeu : `B -b --factory-startup -P web.py` (15 s), puis `../publier.sh`.
- Vérifier vite : `B -b trailer.blend -P apercu.py -- dossier 09:1,30,60` (petites images), `python3 planche.py sortie.png images*.png` (planche).
- **Pièges** : `construire.py -- p09 p11` ne garde **que** ces plans dans `trailer.blend`, donc tout reconstruire avant le rendu final. Un plateau `Plateau([...])` décrit les cases ('_' = trou) : un engin ne doit jamais être posé sur un '_'. 2 rendus en parallèle au maximum (carte graphique de 4 Go). En arrière-plan, mettre `bpy.context.window.scene = s` avant `frame_set`.
- Montage calé sur la musique à 120 battements/min (15 images par temps). Durées des plans en images : 120, 60, 60, 90, 30, 90, 75, 75, 75, 60, 195 = 930.
- `v1/` : trailer d'origine non corrigé (30 s). `v2/` : variante écartée, une seule partie suivie du début à la fin (31 s), avec ses scripts et ses images.

## Série en reels (`serie/`)

Dessin animé vertical (1080×1920, 30 images/s, environ 1 min 30 par épisode) avec les engins du jeu. **Lire `serie/BIBLE.md` avant d'écrire un épisode** : personnages, voix, décors, saison, règles anti faux raccord. Le dossier travaille sur sa propre copie de `modeles.py`, jamais dans `trailer/`.

- `anim.py` : personnages joués par pistes (`Perso` : `va`, `cap`, `humeur`, `regarde`, `dit`, `bond`), caméra (`Plan`). `village.py` : la ville (Tout-Plat), avec les dalles de la place une par une. `decors.py` : `fond()`, le fond du trou. Un décor = **une seule scène Blender jouée en continu**, la caméra coupe dedans. `realisme.py` : matières usées, ciel, montagnes et poussière (mêmes noms de matières que le jeu, rien d'autre à changer). `sons.py` : instruments et bruitages calculés.
- `ep01/` : `texte.py` (répliques), `scenes.py` (action et plans), `raccords.py` (contrôle automatique des sauts, collisions, dalles tombées et côté de caméra), `son.py`, `montage.py` (sous-titres, titres, carte de fin). `ep01/v1-chantier/` : première version, écartée (plateau du jeu au lieu de la ville).
- Refaire un épisode, depuis `serie/` (B = le Blender du trailer, V = `~/.cache/claude_voix/venv/bin/python`) : `lourd 5G V voix.py ep01 [codes]`, `lourd 4G V choix_voix.py ep01 [codes]`, `./construire.sh ep01`, `./rendre.sh ep01` (reprend où il s'est arrêté), `V ep01/montage.py`.
- Rendu complet : environ 1 h pour 2 666 images. Pendant qu'il tourne, `V ep01/montage.py ep01/debut.mp4 --debut` monte les plans déjà faits. Couleurs, coins sombres et grain sont ajoutés au montage (`pellicule`) : les changer ne demande pas de refaire le rendu.
- **Avant le long rendu**, un brouillon : `lourd 3G B -b ep01/ep01.blend -P brouillon.py -- dossier` (3 min), puis `IMAGES=dossier V ep01/montage.py ep01/brouillon-ep01.mp4 --brouillon`.
- Qualité finale sur quelques images : `./essai.sh dossier 6 A:1,60 B:30`. Première compilation des matières : pointe à 4 Go, donc `lourd 5G`.
- Vérifier vite : `./voir.sh dossier 6 A:1,60 B:30` (planche de petites images), `./villes.sh dossier 6 x,y,z:x,y,z:focale` (la ville seule), `V ep01/montage.py dossier A:100 --test` (avec les textes).
- Voix de femme = personnage féminin, voix d'homme = personnage masculin : `lourd 4G V casting.py juge "$PWD/ep01/voix/*.wav"` mesure le genre et la hauteur. Voix trop aiguë : `CIBLE` et `TON` dans `choix_voix.py`.
- Voix : Qwen3-TTS (licence Apache 2.0), sur le PC, rien n'est envoyé. La voix de chaque personnage est dans `serie/voix/<nom>.wav` : ne pas la refaire, sinon elle change d'un épisode à l'autre. Une réplique enregistrée au micro et posée dans `ep01/voix/micro/<code>.wav` passe avant la synthèse : relancer depuis `choix_voix.py`.
- **Pièges** : dans `scenes.py`, une variable réutilisée (`ti`) doit être figée dans la fonction de caméra (`ti=ti`). Blender 4.5 : une action sans emplacement (`action_slot`) ne joue pas, sans message.
