# Audit d'accessibilité PokéQuiz (KMP_Lab)

30 novembre 2026, 
Ahmed, Yassine, Koussay et Oumaima

## Périmètre et méthode

L'application PokéQuiz (KMP_Lab, Compose Multiplatform) présente des défauts d'accessibilité sur les trois axes du cours (contrastes, lecteur d'écran, Switch Access), ainsi que sur la taille du texte et le temps limité.

- Analyse statique du code de tous les écrans : accueil, Pokédex, fiche Pokémon, question, révélation, pseudo, classement. Les thèmes clair et sombre sont couverts, ainsi que les ressources, le manifeste et la version web.
- Ratios de contraste calculés avec la formule WCAG 2.1 à partir des couleurs exactes du thème (`PokeQuizTheme.kt`).
- Constats des deux analyses du groupe fusionnés. Chaque point a été vérifié dans le code.
- Vérification sur appareil : Accessibility Scanner et TalkBack sur émulateur Android, Switch Access sur un téléphone réel (Infinix, thème sombre).

Seuils retenus :

- Contraste : 4,5:1 pour le texte normal, 3:1 pour le texte large et les éléments graphiques (WCAG 1.4.3 et 1.4.11).
- Taille de cible : 48 x 48 dp (recommandation Android).

## Contrastes

18 combinaisons de couleurs n'atteignent pas le seuil, dont 13 puces de type Pokémon sur 18.

| Élément | Écran | Couleurs | Ratio | Seuil |
| --- | --- | --- | --- | --- |
| Texte `onSurfaceVariant` (n° Pokémon, nom anglais, temps écoulé, compteur Pokédex, en-têtes classement, « Votre réponse ») | Plusieurs | `#C9B8BA` sur `#FFFBFF` (clair) | 1,85:1 | 4,5:1 |
| Texte « Bonus +1 si tu réponds maintenant » et barre bonus | Question | `#FFCB05` sur `#FFFBFF` (clair) | 1,49:1 | 4,5:1 / 3:1 |
| Texte blanc du bandeau « Bonne réponse ! » | Révélation | `#FFFFFF` sur `#8BD48F` (clair et sombre) | 1,76:1 | 4,5:1 |
| « +N points » si bonne réponse | Révélation | `#8BD48F` sur `#FFFBFF` (clair) | 1,72:1 | 4,5:1 |
| « +N points » si mauvaise réponse | Révélation | `#C62828` sur `#1A1112` (sombre) | 3,30:1 | 4,5:1 |
| Puces de type, texte blanc (`onTypeColor`) | Fiche Pokémon | electric 1,50 · ice 1,59 · ground 1,77 · steel 1,97 · grass 2,08 · bug 2,19 · normal 2,48 · rock 2,58 · flying 2,65 · fire 2,69 · fairy 2,69 · water 3,10 · psychic 3,15 | 1,50 à 3,15:1 | 4,5:1 |

Causes dans le code :

- `onSurfaceVariant` clair trop pâle : `PokeQuizTheme.kt:40`.
- Couleurs de feedback `QuizColors.Correct`/`Wrong` fixes, sans variante sombre : `PokeQuizTheme.kt:74`, `RevealContent.kt:70,98`.
- `tertiary` jaune utilisé comme couleur de texte : `QuestionContent.kt:108,115`.
- `onTypeColor` ne passe au noir que si la luminance dépasse 0,9, ce qui n'arrive pour aucun type. Il faudrait choisir la couleur de texte qui donne le meilleur ratio.

Les autres couleurs du thème passent : rouge primaire 4,97:1, secondaire 6,67:1, erreur 6,31:1, mode sombre hors feedback 10:1 et plus.

## Lecteur d'écran (TalkBack / VoiceOver)

Les trois défauts les plus graves : le résultat du quiz n'est jamais lu, toutes les cartes du Pokédex sont annoncées « carte », et l'erreur du pseudo n'est ni affichée ni annoncée.

| Gravité | Constat | Écran | Emplacement | Critère WCAG |
| --- | --- | --- | --- | --- |
| Bloquant | Bandeau « Bonne réponse ! » / « Mauvaise réponse » masqué par `clearAndSetSemantics {}`. Le résultat n'est alors transmis que par la couleur. | Révélation | `RevealContent.kt:76` | 1.3.1, 1.4.1 |
| Bloquant | Chaque carte remplacée par `contentDescription = "carte"` : nom et numéro perdus, libellés identiques pour toutes les cartes. | Pokédex | `PokedexScreen.kt:119` | 1.1.1, 2.4.6, 4.1.2 |
| Bloquant | Erreur du pseudo jamais affichée (`supportingText = null`) : seul le contour rouge signale le problème. | Pseudo | `EnterPseudoContent.kt:77` | 3.3.1, 1.4.1 |
| Majeur | Image en niveaux de gris : `contentDescription = url`, TalkBack lit l'URL brute. Sinon le texte lu est « img_artwork_png ». | Question, fiche, Pokédex | `PokemonImage.kt:62`, `strings.xml` (`pokemon_artwork`, `mystery_pokemon` = « image ») | 1.1.1 |
| Majeur | `Box(modifier.clickable {})` sans action : l'image est annoncée « double-appuyez pour activer » et ne fait rien. | Toutes les images | `PokemonImage.kt:51` | 4.1.2 |
| Majeur | Bouton retour du haut = `Text("←")` cliquable, sans `Role.Button` ni libellé. | Toutes sauf accueil | `App.kt:102` | 4.1.2 |
| Majeur | Retour de la fiche et du classement affiche « < » (chaîne `back`), lu « inférieur à ». La version de la fiche est un `Text` cliquable sans rôle. | Fiche, classement | `PokemonDetailScreen.kt:75`, `strings.xml` | 2.4.6, 4.1.2 |
| Majeur | Libellé « Mode expert : silhouette » non lié au `Switch` : le switch est lu sans nom. L'import `toggleable` existe mais n'est pas utilisé. | Accueil | `HomeScreen.kt:90-97` | 1.3.1, 4.1.2 |
| Majeur | « Classement » (accueil) et « Indice » (question) sont des `Text` cliquables sans `Role.Button`. Une fois utilisé, « Indice » est désactivé sans état annoncé. | Accueil, question | `HomeScreen.kt:105`, `QuestionContent.kt:154` | 4.1.2 |
| Majeur | Aucune annonce au passage Question → Révélation → Pseudo, ni à l'apparition de l'indice ou d'une erreur réseau (pas de `liveRegion` ni de `paneTitle`, et le focus ne bouge pas). | Quiz | `QuizScreen.kt`, `QuestionContent.kt` | 4.1.3 |
| Majeur | Lignes du classement lues en fragments (« dièse 1 », pseudo, « Série de 3 », points, « 1:23 »), sans lien avec les en-têtes. La ligne du joueur n'est marquée que par la couleur et le gras. | Classement | `LeaderboardScreen.kt:180` | 1.3.1, 1.4.1 |
| Mineur | Champ de réponse avec `placeholder` seul, sans `label` : l'indication disparaît pendant la saisie. | Question | `QuestionContent.kt:131` | 3.3.2 |
| Mineur | Puces de type en `AssistChip(onClick = {})`, annoncées comme des boutons sans action. Les types sont en anglais brut (« Fire »), mal prononcés par la synthèse vocale française. | Fiche Pokémon | `PokemonDetailScreen.kt:83` | 4.1.2, 3.1.2 |
| Mineur | Titres non balisés `heading()` : titre de l'accueil, « Quel est ce Pokémon ? », classement. L'import `heading` est présent mais pas utilisé dans `HomeScreen` et `QuestionContent`. | Accueil, question, classement | — | 1.3.1, 2.4.6 |
| Mineur | Barres de progression (questions, bonus) sans `stateDescription` : seul un pourcentage brut est lu. | Question | `QuestionContent.kt` | 1.1.1 |
| Mineur | Version web : `lang="en"` sur une interface en français. | Web | `webApp/.../index.html` | 3.1.1 |

## Switch Access, clavier et cibles tactiles

5 éléments interactifs sont sous les 48 x 48 dp, et 2 faux contrôles ajoutent des arrêts inutiles au balayage.

| Gravité | Constat | Écran | Emplacement |
| --- | --- | --- | --- |
| Majeur | Switch silhouette réduit à 26 x 16 dp (`requiredSize`), taille minimale Material désactivée (`LocalMinimumInteractiveComponentSize provides 0.dp`) | Accueil | `HomeScreen.kt:90-94` |
| Majeur | Flèche retour « ← » de 20 x 20 dp | Toutes sauf accueil | `App.kt:103` |
| Majeur | Lien « Classement » en `labelSmall` avec 2 dp de marge | Accueil | `HomeScreen.kt:105` |
| Majeur | « Indice » en texte cliquable avec 4 dp de marge | Question | `QuestionContent.kt:154` |
| Majeur | Retour « < » en texte cliquable avec 4 dp de marge | Fiche Pokémon | `PokemonDetailScreen.kt:75` |
| Mineur | Arrêts inutiles au balayage : image `clickable {}` vide et puces de type sans action | Question, fiche, Pokédex | `PokemonImage.kt:51`, `PokemonDetailScreen.kt:83` |
| Mineur | Aucun focus initial sur « Question suivante » : tout l'écran est à parcourir à chaque question | Révélation | `RevealContent.kt` |
| Mineur | Défilement automatique vers le score du joueur (`animateScrollToItem`) sans déplacement du focus | Classement | `LeaderboardScreen.kt` |

Critères WCAG : 2.5.8 (taille de cible, AA en 2.2) et 2.4.3 (ordre du focus).

## Taille de texte, lisibilité et autres

| Gravité | Constat | Emplacement | Critère WCAG |
| --- | --- | --- | --- |
| Majeur | Compteur du Pokédex en 8 sp, illisible même avec le grossissement système | `PokedexScreen.kt:84` | 1.4.4 |
| Majeur | Bonus limité à 10 s (`FAST_THRESHOLD`) sans option pour l'allonger ou le désactiver ; pénalise les utilisateurs de TalkBack et de contacteur | `ScoreCalculator.kt:10` | 2.2.1 |
| Mineur | Police pixel Press Start 2P pour les titres : peu lisible pour les personnes dyslexiques ou malvoyantes, risque de débordement en grande police | `PokeQuizTheme.kt` | — |
| Mineur | Colonnes du classement à largeur fixe (`88.dp`, `56.dp`) et pseudo sur une ligne : troncature probable à 200 % (à tester) | `LeaderboardScreen.kt` | 1.4.4 |
| Mineur | Shimmer en boucle, crossfade et animation de saturation, sans prise en compte de la réduction des animations | `PokemonImage.kt` | 2.3.3 |
| Mineur | Version web en canvas (Compose Wasm) : accessibilité très limitée, `overflow: hidden` empêche zoom et défilement natifs | `webApp/.../styles.css` | 1.4.10 |
| Mineur | Mélange tutoiement et vouvoiement (« Devine… » / « Votre réponse ») | `strings.xml` | 3.2.4 |

## Points conformes

- Boutons principaux en vrais composants Material : Jouer, Pokédex, Valider, Question suivante, Enregistrer.
- Dialogues de confirmation pour l'abandon de partie et pour vider le classement.
- `heading()` présent sur la fiche Pokémon et sur l'écran du pseudo.
- Pluriels gérés, `supportsRtl` activé, pas de verrouillage d'orientation.
- Thème sombre globalement bien contrasté, sauf les couleurs de feedback.
- `imePadding` et défilement présents sur les formulaires.
- Validation au clavier par la touche Terminé sur les champs de réponse et de pseudo.

## Confirmation par captures

Sur les 9 captures de l'appli (Android 16, langue anglaise), 12 constats de l'audit sont visibles. Les défauts de libellés français et ceux qui concernent le lecteur d'écran ne peuvent pas être confirmés par une simple capture.

| Constat | Écran | Statut |
| --- | --- | --- |
| Texte gris pâle illisible : « Time: 0:00 », « Your answer », « No. 1 », nom anglais, en-têtes du classement | Question, révélation, fiche, classement | Confirmé visuellement |
| Texte blanc sur le bandeau vert « Correct! » | Révélation | Confirmé visuellement |
| « +11 points » en vert pâle | Révélation | Confirmé visuellement |
| « Grass » en blanc sur vert clair | Fiche | Confirmé visuellement |
| Compteur « 10 Pokémon » en 8 sp | Pokédex | Confirmé visuellement |
| Flèche « ← » minuscule en haut à gauche | Toutes sauf accueil | Confirmé visuellement |
| Switch silhouette réduit | Accueil | Confirmé visuellement |
| « Leaderboard » en petit texte cliquable | Accueil | Confirmé visuellement |
| « Hint » en petit texte cliquable | Question | Confirmé visuellement |
| Retour de la fiche en texte simple, sans aspect de bouton | Fiche | Confirmé visuellement |
| Ligne du joueur distinguée seulement par la couleur et le gras | Classement | Confirmé visuellement |
| Police pixel sur les titres longs, coupée sur plusieurs lignes | Question, révélation, pseudo, fiche | Confirmé visuellement |
| Champ de réponse avec placeholder seul | Question | Non confirmable par capture : vide, un label et un placeholder s'affichent pareil ; il faut taper du texte |
| Bouton retour lu « < », image lue « img_artwork_png » | Fiche, images | Non applicable en anglais : les chaînes anglaises sont correctes (« Back », « Illustration officielle du Pokémon »). Défaut limité à la version française |
| Cartes lues « carte », bandeau muet, URL lue, switch sans nom, erreur pseudo absente, absence d'annonces | Plusieurs | Non confirmable par capture : nécessite TalkBack |
| Barre et texte du bonus | Question | Absents des captures de l'émulateur, mais présents sur le téléphone réel (capture SA 7) : problème propre à l'émulateur |

Remarque hors accessibilité : sur l'émulateur, le chrono reste à 0:00 sur toutes les captures, y compris le temps total et le classement. Sur le téléphone réel, il fonctionne normalement (« Temps : 0:15 », capture SA 7).

### Captures en anglais

Captures prises sur émulateur Android 16, langue anglaise, thème clair, avant correctifs.

**1. Accueil** : switch silhouette réduit, lien « Leaderboard » en petit texte, titre en police pixel.

![Accueil](images/en-01-accueil.png)

**2. Question** : « Time: 0:00 » en gris pâle, flèche retour minuscule, « Hint » en petit texte, titre en police pixel sur deux lignes.

![Question](images/en-02-question.png)

**3. Révélation, bonne réponse** : texte blanc sur bandeau vert clair, « +11 points » en vert pâle, flèche retour au rendu anormal.

![Révélation, bonne réponse](images/en-03-revelation-correcte.png)

**4. Révélation, mauvaise réponse** : « Your answer: POKE » en gris pâle. Le bandeau rouge et « +0 points » passent le contraste en thème clair.

![Révélation, mauvaise réponse](images/en-04-revelation-fausse.png)

**5. Pseudo** : titre en police pixel, temps total bloqué à 0:00.

![Pseudo](images/en-05-pseudo.png)

**6. Classement** : en-têtes en gris pâle, ligne du joueur distinguée seulement par la couleur et le gras.

![Classement](images/en-06-classement.png)

**7. Pokédex** : compteur « 10 Pokémon » en 8 sp, numéros « No. X » en gris pâle.

![Pokédex](images/en-07-pokedex.png)

**8. Question, mode silhouette** : mêmes défauts que la capture 2.

![Question en mode silhouette](images/en-08-question-silhouette.png)

**9. Fiche Pokémon** : « No. 1 » et nom anglais en gris pâle, « Grass » en blanc sur vert clair, retour en texte simple.

![Fiche Pokémon](images/en-09-fiche.png)

### Captures en français

Captures prises sur émulateur Android, langue française, thème clair, avant correctifs. Elles confirment en français les mêmes défauts visuels qu'en anglais et en révèlent quatre nouveaux.

Nouveaux constats :

- **En-tête « Classement » coupé en « Classe / ment »** dans le classement. La colonne rang fait 48 dp de large (`RankWidth`), trop peu pour ce mot, alors que la police est à taille normale. Correctif : `<string name="leaderboard_rank">Rang</string>` et une largeur minimale au lieu d'une largeur fixe. Critère 1.4.4.
- **Titres en police pixel qui touchent le bord de l'écran** : « La bonne réponse était : Évoli » arrive au bord droit, et « Bonne réponse ! » passe sur deux lignes dans le bandeau. Le texte français, plus long, aggrave le problème de la police pixel.
- **Mélange tutoiement et vouvoiement confirmé** : « Devine le Pokémon caché ! » sur l'accueil, « Votre réponse » sur la révélation.
- **Noms des Pokémon en anglais dans l'interface française** du Pokédex (Bulbasaur, Charmander, Squirtle), alors que la fiche affiche le nom français. Le nom affiché change de langue d'un écran à l'autre. Critères 3.1.2 et 3.2.4.

Le retour « < » de la fiche est confirmé en français (capture FR 7). Seuls les libellés lus par TalkBack restent à confirmer.

**FR 1. Accueil** : switch réduit, lien « Classement » en petit texte, « Devine » (tutoiement).

![Accueil en français](images/fr-01-accueil.png)

**FR 2. Révélation, bonne réponse** : texte blanc sur vert clair, bandeau sur deux lignes, « +11 points » en vert pâle, flèche retour au rendu anormal.

![Révélation, bonne réponse, en français](images/fr-02-revelation-correcte.png)

**FR 3. Question** : « Temps : 0:00 » en gris pâle, « Indice » en petit texte, flèche retour minuscule.

![Question en français](images/fr-03-question.png)

**FR 4. Révélation, mauvaise réponse** : « Votre réponse » en gris pâle (vouvoiement), titre en police pixel jusqu'au bord de l'écran.

![Révélation, mauvaise réponse, en français](images/fr-04-revelation-fausse.png)

**FR 5. Classement** : en-tête « Classe / ment » coupé, en-têtes en gris pâle, ligne du joueur distinguée seulement par la couleur et le gras.

![Classement en français](images/fr-05-classement.png)

**FR 6. Pokédex** : compteur « 10 Pokémon » en 8 sp, « N° X » en gris pâle, noms en anglais dans l'interface française.

![Pokédex en français](images/fr-06-pokedex.png)

**FR 7. Fiche Pokémon** : bouton retour affiché « < » en petit texte, « Electric » en blanc sur jaune (1,50:1, le pire ratio de l'appli), type non traduit, « N° 25 » et nom anglais en gris pâle.

![Fiche Pokémon en français](images/fr-07-fiche.png)

## Résultats Accessibility Scanner

Le Scanner, lancé sur 21 écrans (langue française, thème clair), confirme les contrastes et les cartes du Pokédex lues « carte ». Il ajoute 3 constats. Les ratios qu'il mesure sont identiques à ceux calculés dans l'audit : 1,85:1 pour `#C9B8BA` sur `#FFFBFF`, 1,50:1 pour « Electric » (`#FFFFFF` sur `#F7D02C`).

| Suggestion du Scanner | Écran | Lien avec l'audit | Capture |
| --- | --- | --- | --- |
| Text contrast 1,85:1 : en-têtes du classement (Classement, Pseudo, Points) | Classement | Confirme `onSurfaceVariant` | AS 5, 6, 7 |
| Text contrast 1,85:1 : compteur « 10 Pokémon » | Pokédex | Confirme contraste et 8 sp | AS 9 |
| Text contrast 1,85:1 : « N° 25 » et nom anglais | Fiche | Confirme `onSurfaceVariant` | AS 11, 12 |
| Text contrast 1,50:1 : « Electric » | Fiche | Confirme puces de type | AS 13 |
| Text contrast 1,85:1 : « Temps : 0:00 » | Question | Confirme `onSurfaceVariant` | AS 14 |
| Text contrast 1,85:1 : « Votre réponse » | Révélation | Confirme `onSurfaceVariant` | AS 17 |
| Item descriptions : « carte » identique sur 8 cartes ; Unexposed Text « N°1 » et « Bulbasaur » | Pokédex | Confirme le défaut de `clearAndSetSemantics` : nom et numéro cachés au lecteur d'écran | AS 10 |
| Unexposed Text sur l'image (« Quel est », « Ce », « réponse ») | Question, révélation | L'image est exposée comme un élément à part entière (effet du `clickable {}` vide). Le texte détecté vient du titre et du bandeau qui chevauchent sa zone. Le Scanner ne juge pas que le libellé est une URL | AS 3, 4, 18 |
| **Nouveau** – Text contrast 1,85:1 : placeholder « Nom français » | Question | Le placeholder du champ réponse utilise aussi `onSurfaceVariant`. Corrigé par le même changement de couleur | AS 15 |
| **Nouveau** – Item descriptions : titre « PokéQuiz » en double (barre du haut et titre de l'accueil), « Classement » en double (titre et en-tête) | Accueil, classement | Mineur. Le titre de l'accueil peut être marqué `heading()`, et l'en-tête renommé « Rang » | AS 1, 5 |
| **Nouveau** – Item descriptions : « 49 points » en double | Classement | Vient des lignes lues en fragments. Corrigé par la fusion de chaque ligne en une seule annonce | AS 8 |
| Text contrast 1,16:1 : bouton « Valider » désactivé | Question | Non retenu : WCAG 1.4.3 exempte les éléments désactivés | AS 16 |
| Unexposed Text « Jouer au quiz » | Accueil | Non retenu : faux positif de la reconnaissance de texte. Le texte d'un `Button` Compose est bien exposé | AS 2 |

Ce que le Scanner n'a pas remonté sur les captures fournies : le bandeau de résultat masqué, le libellé de l'image (URL), le « < » lu « inférieur à », l'erreur du pseudo absente. Ces points relèvent de TalkBack. Les cibles tactiles trop petites n'apparaissent pas non plus sur ces captures.

**AS 1. Accueil, titre en double**

![Scanner, accueil, titre](images/as-01.png)

**AS 2. Accueil, « Jouer au quiz » (faux positif)**

![Scanner, accueil, Jouer au quiz](images/as-02.png)

**AS 3. Question, image**

![Scanner, question, image](images/as-03.png)

**AS 4. Révélation, image**

![Scanner, révélation, image](images/as-04.png)

**AS 5. Classement, en-tête « Classement »**

![Scanner, classement, en-tête rang](images/as-05.png)

**AS 6. Classement, en-tête « Pseudo »**

![Scanner, classement, en-tête pseudo](images/as-06.png)

**AS 7. Classement, en-tête « Points »**

![Scanner, classement, en-tête points](images/as-07.png)

**AS 8. Classement, « 49 points » en double**

![Scanner, classement, 49 points](images/as-08.png)

**AS 9. Pokédex, compteur**

![Scanner, Pokédex, compteur](images/as-09.png)

**AS 10. Pokédex, carte lue « carte »**

![Scanner, Pokédex, carte](images/as-10.png)

**AS 11. Fiche, « N° 25 »**

![Scanner, fiche, numéro](images/as-11.png)

**AS 12. Fiche, nom anglais**

![Scanner, fiche, nom anglais](images/as-12.png)

**AS 13. Fiche, « Electric » 1,50:1**

![Scanner, fiche, type Electric](images/as-13.png)

**AS 14. Question, « Temps : 0:00 »**

![Scanner, question, temps](images/as-14.png)

**AS 15. Question, placeholder « Nom français »**

![Scanner, question, placeholder](images/as-15.png)

**AS 16. Question, « Valider » désactivé (non retenu)**

![Scanner, question, Valider désactivé](images/as-16.png)

**AS 17. Révélation, « Votre réponse »**

![Scanner, révélation, votre réponse](images/as-17.png)

**AS 18. Question en mode silhouette, image**

![Scanner, question silhouette, image](images/as-18.png)

## Résultats TalkBack

TalkBack (langue française, sortie vocale affichée à l'écran) confirme les deux défauts de description d'image relevés dans le code.

| Élément | Ce que TalkBack lit | Constat | Capture |
| --- | --- | --- | --- |
| Image de la fiche Pokémon | « img_artwork_png » | Libellé technique sans sens. Le nom du Pokémon n'est pas donné | TB 1 |
| Image de l'écran question | L'URL complète : « https://raw.githubusercontent.com/Yarkis01/TyraDex/images/sprites/150/regular.png » | Libellé illisible. Il révèle en plus le numéro du Pokémon (150), ce qui donne un indice sur la réponse aux seuls utilisateurs de lecteur d'écran | TB 2 |

Les deux images sont sélectionnables par TalkBack comme des éléments à part entière (cadre vert), ce qui confirme l'effet du `clickable {}` vide dans `PokemonImage.kt`.

**TB 1. Fiche Pokémon, image lue « img_artwork_png »**

![TalkBack, fiche, image](images/tb-01.png)

**TB 2. Question, image lue comme une URL**

![TalkBack, question, image](images/tb-02.png)

## Résultats Switch Access

Switch Access (accès par contacteur) a été testé sur un téléphone réel (Infinix, Android, langue française, thème sombre), avec 2 contacteurs : volume bas pour « Suivant », volume haut pour « Sélectionner », en balayage linéaire. Switch Access n'est plus inclus dans l'Android Accessibility Suite : c'est désormais une appli Google séparée, à installer depuis le Play Store. Elle n'était pas disponible sur l'émulateur.

Le balayage confirme trois défauts relevés dans le code : le switch silhouette est sélectionné sans son libellé, « Classement » est une cible minuscule, et l'image du Pokémon est un arrêt inutile.

| Élément balayé | Constat | Lien avec l'audit | Capture |
| --- | --- | --- | --- |
| Ordre de balayage de l'accueil | 5 questions → 10 questions → Jouer au quiz → switch → Pokédex → Classement. L'ordre est logique et suit la lecture de l'écran | Conforme | SA 1 à 6 |
| Puces « 5 questions » / « 10 questions » | Cadre correct, chaque puce est une cible distincte | Conforme | SA 1, 2 |
| « Jouer au quiz » et « Pokédex » | Le cadre couvre tout le bouton | Conforme | SA 3, 5 |
| Switch « Mode expert : silhouette » | Le cadre entoure uniquement le petit interrupteur, pas le texte « Mode expert : silhouette ». Le libellé n'est pas lié au switch, et la zone à activer est réduite | Confirme `requiredSize(26.dp, 16.dp)` et l'absence de `toggleable` sur la ligne (`HomeScreen.kt:90-97`) | SA 4 |
| Lien « Classement » | Le cadre est serré autour du texte, sans marge : cible bien plus petite que les autres boutons | Confirme le texte cliquable avec 2 dp de marge (`HomeScreen.kt:105`) | SA 6 |
| Image du Pokémon (écran question) | L'image est un arrêt du balayage alors qu'elle ne déclenche aucune action. L'utilisateur doit la passer à chaque question | Confirme le `clickable {}` vide (`PokemonImage.kt:51`) | SA 7 |

Nouveau constat sur le téléphone réel : le titre « PokéQuiz » de l'accueil est coupé en « PokéQu / iz » (capture SA 1). La police pixel déborde même sur le titre principal quand la police système de l'appareil est plus large. Critère 1.4.4.

**SA 1. Accueil, puce « 5 questions » sélectionnée, titre coupé « PokéQu / iz »**

![Switch Access, 5 questions](images/sa-01-5-questions.png)

**SA 2. Accueil, puce « 10 questions » sélectionnée**

![Switch Access, 10 questions](images/sa-02-10-questions.png)

**SA 3. Accueil, « Jouer au quiz » sélectionné**

![Switch Access, Jouer au quiz](images/sa-03-jouer.png)

**SA 4. Accueil, switch sélectionné sans son libellé**

![Switch Access, switch silhouette](images/sa-04-switch.png)

**SA 5. Accueil, « Pokédex » sélectionné**

![Switch Access, Pokédex](images/sa-05-pokedex.png)

**SA 6. Accueil, « Classement » : cible minuscule**

![Switch Access, Classement](images/sa-06-classement.png)

**SA 7. Question, l'image du Pokémon est un arrêt inutile du balayage**

![Switch Access, image de la question](images/sa-07-question-image.png)

## Correctifs proposés

Les couleurs de remplacement ci-dessous sont des propositions : leurs ratios ont été recalculés et passent tous 4,5:1.

### Contrastes

Thème clair, `PokeQuizTheme.kt` : assombrir `onSurfaceVariant` (1,85 → 9,07:1).

```kotlin
onSurfaceVariant = Color(0xFF534346),
```

Couleurs de feedback : un vert plus foncé pour le bandeau (texte blanc 1,76 → 5,13:1). Le rouge `#C62828` reste (5,62:1).

```kotlin
object QuizColors {
    val Correct = Color(0xFF2E7D32)
    val Wrong = Color(0xFFC62828)
}
```

`RevealContent.kt` : ne plus écrire « +N points » en vert ou rouge. Le bandeau porte déjà le résultat, et la couleur de texte normale passe en clair comme en sombre.

```kotlin
Text(
    text = pluralStringResource(Res.plurals.points_gained, result.points, result.points),
    style = MaterialTheme.typography.titleLarge,
    color = MaterialTheme.colorScheme.onSurface,
)
```

`QuestionContent.kt` : texte du bonus en `onSurfaceVariant` au lieu du jaune (1,49 → 9,07:1). Barre bonus en `secondary` (6,67:1).

```kotlin
LinearProgressIndicator(
    progress = { bonusProgress },
    color = MaterialTheme.colorScheme.secondary,
    modifier = Modifier.fillMaxWidth().testTag("quiz_bonus"),
)
Text(
    text = stringResource(Res.string.bonus_hint),
    style = MaterialTheme.typography.bodySmall,
    color = MaterialTheme.colorScheme.onSurfaceVariant,
)
```

Puces de type : choisir noir ou blanc selon le meilleur ratio. Avec ce calcul, les 18 types passent (de 5,58:1 pour poison à 14,01:1 pour electric).

```kotlin
fun onTypeColor(type: String): Color {
    val l = typeColor(type).luminance()
    val vsWhite = 1.05f / (l + 0.05f)
    val vsBlack = (l + 0.05f) / 0.05f
    return if (vsBlack >= vsWhite) Color.Black else Color.White
}
```

### Lecteur d'écran

`strings.xml` (et `values-en`) : remplacer les libellés inutilisables avant de les réutiliser.

```xml
<string name="back">Retour</string>
<string name="mystery_pokemon">Pokémon mystère à deviner</string>
<string name="pokemon_artwork">Illustration de %1$s</string>
<string name="leaderboard_row_a11y">Rang %1$d, %2$s, %3$s, temps %4$s</string>
<string name="leaderboard_you">Votre score</string>
```

`PokemonImage.kt` : supprimer le `clickable {}` vide et laisser chaque écran fournir la description. Avec `null`, l'image est décorative.

```kotlin
@Composable
fun PokemonImage(
    url: String,
    grayscale: Boolean,
    contentDescription: String?,
    modifier: Modifier = Modifier,
    silhouette: Boolean = false,
) {
    // ...
    Box(modifier) { // plus de .clickable {}
        // ...
        AsyncImage(
            model = url,
            contentDescription = contentDescription,
            // ...
        )
    }
}
```

Appels selon l'écran :

```kotlin
// QuestionContent : ne pas donner la réponse
contentDescription = stringResource(Res.string.mystery_pokemon)
// RevealContent et PokemonDetailScreen
contentDescription = stringResource(Res.string.pokemon_artwork, pokemon.nameFr)
// PokemonCard (Pokédex) : le nom est déjà écrit sous l'image
contentDescription = null
```

`PokedexScreen.kt` : retirer `clearAndSetSemantics { contentDescription = "carte" }`. `ElevatedCard(onClick)` fusionne déjà son contenu, donc TalkBack lira « N° 25, Pikachu, bouton ».

```kotlin
ElevatedCard(onClick = onClick, modifier = Modifier.fillMaxWidth()) { /* inchangé */ }
```

`RevealContent.kt` : rendre le bandeau lisible et l'annoncer dès l'affichage.

```kotlin
Text(
    text = stringResource(if (result.correct) Res.string.reveal_correct else Res.string.reveal_wrong),
    style = MaterialTheme.typography.headlineSmall,
    modifier = Modifier
        .padding(horizontal = 24.dp, vertical = 12.dp)
        .semantics {
            heading()
            liveRegion = LiveRegionMode.Polite
        },
)
```

`EnterPseudoContent.kt` : afficher l'erreur et la transmettre à TalkBack.

```kotlin
OutlinedTextField(
    // ...
    isError = error != null,
    supportingText = error?.let { { Text(it) } },
    modifier = Modifier
        .widthIn(max = 400.dp).fillMaxWidth()
        .semantics { if (error != null) error(error) }
        .testTag("pseudo_input"),
)
```

`QuestionContent.kt` : un vrai `label` au lieu du `placeholder`, le titre de la question balisé, et l'indice annoncé quand il apparaît.

```kotlin
OutlinedTextField(
    // ...
    label = { Text(stringResource(Res.string.answer_label)) },
)
Text(
    text = stringResource(Res.string.question_prompt),
    style = MaterialTheme.typography.headlineSmall,
    modifier = Modifier.semantics { heading() },
)
if (hint != null) {
    Text(
        text = stringResource(Res.string.hint_label, hint),
        modifier = Modifier.semantics { liveRegion = LiveRegionMode.Polite },
    )
}
```

Barres de progression : donner un état lisible.

```kotlin
val progressLabel = stringResource(Res.string.question_progress, index + 1, total)
LinearProgressIndicator(
    progress = { index / total.toFloat() },
    modifier = Modifier.fillMaxWidth().semantics { stateDescription = progressLabel },
)
```

`HomeScreen.kt` : balisage du titre de l'appli (même chose pour le titre du classement).

```kotlin
Text(
    text = stringResource(Res.string.app_name),
    style = MaterialTheme.typography.displayMedium,
    color = MaterialTheme.colorScheme.primary,
    modifier = Modifier.semantics { heading() },
)
```

`LeaderboardScreen.kt` : une seule annonce par ligne. La ligne du joueur est signalée autrement que par la couleur.

```kotlin
val points = pluralStringResource(Res.plurals.points, score.points, score.points)
val s = score.totalTime.inWholeSeconds
val time = "${s / 60} min ${s % 60} s"
val rowLabel = stringResource(Res.string.leaderboard_row_a11y, row.rank, score.pseudo, points, time)
val you = stringResource(Res.string.leaderboard_you)
Surface(
    color = container,
    shape = MaterialTheme.shapes.medium,
    modifier = Modifier.fillMaxWidth().clearAndSetSemantics {
        contentDescription = rowLabel
        if (row.highlighted) stateDescription = you
    },
) { /* inchangé */ }
```

`PokemonDetailScreen.kt` : les types deviennent des étiquettes non cliquables, avec un nom en français.

```kotlin
@Composable
private fun TypeChip(type: String) {
    Surface(color = typeColor(type), shape = MaterialTheme.shapes.small) {
        Text(
            text = typeLabelFr(type),
            color = onTypeColor(type),
            style = MaterialTheme.typography.labelLarge,
            modifier = Modifier.padding(horizontal = 12.dp, vertical = 6.dp),
        )
    }
}

private fun typeLabelFr(type: String): String = when (type) {
    "fire" -> "Feu"; "water" -> "Eau"; "grass" -> "Plante"; "electric" -> "Électrik"
    "psychic" -> "Psy"; "ground" -> "Sol"; "flying" -> "Vol"; "bug" -> "Insecte"
    "rock" -> "Roche"; "ghost" -> "Spectre"; "dragon" -> "Dragon"; "dark" -> "Ténèbres"
    "steel" -> "Acier"; "fairy" -> "Fée"; "ice" -> "Glace"; "fighting" -> "Combat"
    "poison" -> "Poison"; "normal" -> "Normal"
    else -> type.replaceFirstChar { it.uppercase() }
}
```

Imports utiles : `androidx.compose.ui.semantics.*` (`heading`, `liveRegion`, `LiveRegionMode`, `stateDescription`, `error`, `contentDescription`, `clearAndSetSemantics`).

### Switch Access et cibles tactiles

`App.kt` : bouton retour du haut dans un `IconButton` (48 x 48 dp, rôle bouton). Le projet n'inclut pas les icônes Material, donc la flèche texte est gardée mais masquée au lecteur d'écran.

```kotlin
navigationIcon = {
    if (backStack.size > 1) {
        val backLabel = stringResource(Res.string.back)
        IconButton(
            onClick = goBack,
            modifier = Modifier.semantics { contentDescription = backLabel },
        ) {
            Text("←", modifier = Modifier.clearAndSetSemantics {})
        }
    }
},
```

Avec la dépendance `org.jetbrains.compose.material:material-icons-core`, on peut utiliser `Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = backLabel)` à la place.

`HomeScreen.kt` : switch à taille normale, toute la ligne cliquable avec le rôle `Switch`, et libellé fusionné.

```kotlin
Row(
    modifier = Modifier
        .widthIn(min = 240.dp)
        .toggleable(value = silhouette, role = Role.Switch, onValueChange = onSilhouetteChange)
        .padding(vertical = 8.dp)
        .testTag("home_silhouette"),
    verticalAlignment = Alignment.CenterVertically,
    horizontalArrangement = Arrangement.spacedBy(12.dp),
) {
    Switch(checked = silhouette, onCheckedChange = null) // plus de requiredSize ni de CompositionLocalProvider
    Text(stringResource(Res.string.home_silhouette))
}
```

Textes cliquables remplacés par des `TextButton` (cible de 48 dp et rôle bouton inclus) :

```kotlin
// HomeScreen : lien Classement
TextButton(onClick = onLeaderboard) { Text(stringResource(Res.string.home_leaderboard)) }

// QuestionContent : Indice (désactivé et annoncé comme tel après usage)
TextButton(onClick = onHint, enabled = hint == null, modifier = Modifier.testTag("quiz_hint")) {
    Text(stringResource(Res.string.hint_button))
}

// PokemonDetailScreen : retour
OutlinedButton(onClick = onBack) { Text(stringResource(Res.string.back)) }
```

`RevealContent.kt` : focus initial sur « Question suivante », pour ne pas reparcourir l'écran au clavier ou au contacteur.

```kotlin
val nextFocus = remember { FocusRequester() }
LaunchedEffect(result) { nextFocus.requestFocus() }
Button(
    onClick = onNext,
    modifier = Modifier.focusRequester(nextFocus).testTag("reveal_next"),
) { /* inchangé */ }
```

Le faux contrôle de l'image disparaît avec le correctif de `PokemonImage`. Celui des types disparaît avec le nouveau `TypeChip` (section Lecteur d'écran).

### Texte, temps limité et web

`PokedexScreen.kt` : compteur en style standard (12 sp) au lieu de 8 sp.

```kotlin
Text(
    text = pluralStringResource(Res.plurals.pokedex_count, items.size, items.size),
    style = MaterialTheme.typography.labelMedium,
    color = MaterialTheme.colorScheme.onSurfaceVariant,
)
```

`LeaderboardScreen.kt` : laisser le pseudo passer sur 2 lignes pour limiter la troncature en grande police.

```kotlin
Text(text = score.pseudo, maxLines = 2, overflow = TextOverflow.Ellipsis)
```

Bonus de 10 s : ajouter sur l'accueil une option « Sans chrono » (même modèle que le switch silhouette) qui désactive le bonus. On peut aussi doubler le délai quand un lecteur d'écran est actif.

```kotlin
// QuestionContent : masquer la barre et le texte bonus si relaxed = true
if (!relaxed && elapsed < ScoreCalculator.FAST_THRESHOLD) { /* texte bonus */ }
```

Police pixel : la réserver au titre de l'accueil et garder la police par défaut pour `headlineMedium` et `headlineSmall` dans `pokeQuizTypography()`.

Animations : ne lancer le shimmer que pendant le chargement. C'est déjà le cas. Sur Android, on peut désactiver `crossfade` quand l'échelle d'animation système vaut 0 (`Settings.Global.ANIMATOR_DURATION_SCALE`).

`webApp/.../index.html` : déclarer la bonne langue.

```html
<html lang="fr">
```

