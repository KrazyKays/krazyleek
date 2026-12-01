# Pièges connus

> À enrichir à chaque bug découvert : symptôme → cause → correctif.

1. **Limite d'opérations** : dépasser la limite du tour stoppe l'IA net (le poireau ne joue plus
   ses actions restantes). `getPathLength` dans une boucle sur toutes les cases est la cause n°1.
   → Pré-calculer, mettre en cache dans une `global`, réduire l'espace de recherche.
2. **`setWeapon` coûte 1 PT** : ne changer d'arme que si nécessaire, et en tenir compte dans le budget de PT.
3. **Distance ≠ chemin** : `getCellDistance` ignore les obstacles ; une cible « à portée » peut être
   hors de vue. Toujours vérifier `lineOfSight` ou `canUseWeapon`.
4. **Ordre déplacement / attaque** : se déplacer consomme des PM, pas des PT. Penser
   « attaquer puis fuir » (kite) aussi bien que « avancer puis attaquer ».
5. **Cible morte en cours de tour** : après un kill, `getNearestEnemy()` change ; recalculer la cible
   avant de continuer à tirer.
6. **`global` initialisée une seule fois** : une `global` avec une valeur calculée (ex. `getCell()`)
   garde la valeur du premier tour.
7. **`include` sans extension** : `include("lib/utils")` → fichier introuvable.
   Il faut écrire `include("lib/utils.leek")`.
8. **Réveiller un coffre** : un coffre à 100 % de PV est inoffensif ; une seule touche (y compris
   une zone qui déborde, ex. éclair) le réveille et il frappe très fort. Ne jamais l'inclure dans
   une zone d'effet ; ne l'attaquer que pour l'achever (`ai/lib/threat.leek`).
9. **Coût en opérations mesuré** : planificateur ≈ 40 000 opérations/tour (limite 1 M avec 1 cœur).
10. **Minimum local derrière un mur** : choisir sa case par distance de Manhattan bloque le poireau
    contre un obstacle. Utiliser le vrai chemin (`moveToward`, `moveTowardCells`,
    `getCellsToUseWeapon/Chip`). Ne jamais « reculer » un tour où on n'a pas attaqué.
    (Combat 54965116, `fights/notes/2026-11-26-defaite-etincelle-derriere-mur.md`.)
11. **Cibler une invocation** : un bulbe a peu de PV, donc un ciblage « PV les plus bas » le choisit.
    Toujours exclure `isSummon(e)` tant qu'un poireau adverse est vivant (combat 54977534).
12. **Plan sans dégâts jeté** : filtrer les cases sur « dégâts > 0 » élimine les plans purement défensifs
    (Solidification + Bouclier) que le planificateur a pourtant jugés meilleurs → « aucune attaque possible »
    et tour vide. Garder une case si elle a des dégâts OU des puces sur soi (combat 54977580, tours 4, 6, 8).
13. **Tirs amis** : les effets de dégâts ciblent aussi les alliés (cibles 31). L'éclair (zone cercle 1)
    et surtout le **laser** (`AREA_LASER_LINE` : touche tout ce qui est aligné dans la direction du tir,
    jusqu'à la portée max) peuvent blesser un coéquipier. Vérifié par `wouldHitAlly` (lib/team.leek).
14. **Distance « à vol d'oiseau » pour se déplacer = boucle** : choisir sa case par distance de Manhattan
    vers des cases cibles fait tourner en rond autour des murs (combat 54979521 : 56 tours d'allers-retours).
    Toujours laisser le jeu calculer le chemin (`moveTowardCells`, `moveToward`) et garder un détecteur
    de boucle (`isStuck` dans lib/movement.leek).

## Outils
- `api/fight/get/<id>` répond **409 `fight_with_secret_trophy`** pour un combat qui contient un trophée secret :
  l'analyse automatique est impossible sans être connecté. Récupérer le JSON depuis le navigateur et le passer
  à `tools/analyze_fight.py <fichier.json>`.

## Tactique
- **Approche** : avancer jusqu'à « portée adverse + PM adverses » sans pouvoir tirer offre la première salve
  à l'adversaire (54991303). S'arrêter une case avant (`holdOutsideReach`).
- **Anti-boucle insuffisant** : `isStuck` détecte un retour sur une case déjà occupée, pas une dérive d'une
  case par tour (54991925). Toute logique d'attente doit avoir sa propre limite de tours.
- **Règle défensive sans limite** : toute règle « ne pas approcher / se couvrir » doit avoir un compteur de tours,
  sinon un adversaire qui maintient la condition en permanence (boucliers renouvelés) nous fige (55030551).
- **Libération ≠ suppression** : la puce réduit de **40 %** tous les effets de la cible (EFFECT_DEBUFF 40), bonus
  comme malus. Sur soi, elle réduit nos poisons mais aussi nos boucliers. Les notes antérieures au 2026-11-29
  qui disent « retire » sont à lire « réduit de 40 % ». Suppression totale = autre effet (EFFECT_TOTAL_DEBUFF).
- **Menace et dégâts de portées différentes** : décider « il va frapper » avec la portée max (étincelle 10) puis
  estimer les dégâts avec la meilleure arme (fusil à pompe, portée 5) surestime la menace → boucliers gâchés à
  15 cases (55121641). Estimer avec les seuls objets qui atteignent la case (`enemyHitProfileAt`).
- **Attente calée sur une puce faible** : attendre « hors de sa portée » en comptant l'étincelle (portée 10)
  fige le poireau à 15 cases (55121737). La portée d'attente ne compte que les objets dangereux (`threatRange`).
- **Boucliers avant le déplacement** : lancer un plan « boucliers seuls » puis décider de reculer hors de portée
  gâche 8 PT (55121980). Se placer d'abord, protéger ensuite depuis la case finale.
- **Attendre un soigneur** : chaque tour d'attente lui rend des PV (55121979 : +256). Pas d'attente s'il est blessé.
- **Salve adverse = un seul objet** : estimer ses dégâts avec son meilleur objet seul sous-estime un build
  multi-puces (571 en un tour, 55122115) → boucliers jamais rentables. Compter la salve complète (glouton).
- **Différer un plan défensif** n'a de sens que si on peut sortir de sa portée (`canEscape`), sinon boucliers d'abord.
- **Définitions de portée incohérentes** : « peut-on fuir ? » (portée max) et « faut-il attendre ? » (portée dangereuse)
  doivent utiliser la même mesure, sinon boucliers lancés puis recul (55122139). Voir `enemyThreatReaches`.
- **Laser et zones** : `areaRadius(AREA_LASER_LINE)` vaut 0, mais le laser touche tout ce qui est aligné jusqu'à sa
  portée max. Tout contrôle « ce tir touche-t-il X ? » (coffres, alliés) doit traiter le laser à part (`onLaserPath`).
- **`canUseWeapon` / `canUseChip`** ne savent rien des coffres endormis ni des alliés : refaire nos contrôles
  (`wouldWakeChest`, `wouldHitAlly`) même depuis la case actuelle.
- **Outil d'analyse — distance sur la grille** : la carte n'est pas un réseau infini. Les lignes alternent `width` et
  `width - 1` cases ; résoudre `id = 18x + 17y` sans bornes « fait le tour » (cases 210 et 122 : 5 au lieu de 34).
  `tools/analyze_fight.py` utilise `cell_xy` depuis le 2026-12-01 ; notes antérieures : distances > 10 à reprendre.
- **Mobilité adverse** : `getTotalMP(enemy)` ne compte pas des bottes non lancées. Utiliser `enemyMobility`
  (PM + bottes + saut) pour toute question de portée adverse ; et passer par `enemySalvoAt` plutôt que d'écrire
  un nouveau test de distance (cf. conseil du 2026-12-01).
