# Morvane comparé aux autres jeux — pistes d'amélioration

Analyse faite sur la v4.12 (novembre 2026). Rien n'a encore été codé : on reprend ici.

**Déjà bien en place (ne rien proposer là-dessus)** : intentions ennemies avec dégâts prévus, camp qui s'ouvre peu à peu, tutoriel où l'on joue soi-même, combat sauvegardé, aperçu poison/soins sur les barres de vie, descriptions converties en tours (`js/data.js`, fonction `toTurns`).

## 1. Les bonus changent des chiffres, pas les règles — PRIORITÉ N°1
- **Ailleurs** : Balatro (jokers dont les effets se combinent), Dicey Dungeons (conditions de dé sur l'équipement : pair, impair, ≤ 3…).
- **Morvane** : sur ~57 aubaines et ~40 artefacts, presque tous donnent un pourcentage. Seules 4 aubaines touchent aux dés (`b_des1` à `b_des4`).
- **Proposition** : une quinzaine d'artefacts qui changent les règles des dés, par exemple :
  - les 1 comptent comme des 6 pour les figures ;
  - une Paire relance ton plus petit dé ;
  - tes dés Garde frappent aussi pour la moitié ;
  - dé impair joué : +1 au suivant ;
  - un Brelan déclenche ton pouvoir 1 gratuitement.
- **Effort** : moyen (un crochet moteur par effet).

## 2. Des figures qui montent en niveau
- **Ailleurs** : Balatro (on améliore ses mains préférées).
- **Morvane** : 3 figures fixes (Paire, Suite, Brelan) ; un seul bonus les touche (Main lourde, Paire).
- **Proposition** : « Paire niv. 2 », etc. au Seuil ou chez le marchand ; Grande suite (4 dés) avec Grande main.
- **Effort** : faible à moyen. Se combine bien avec le n°1.

## 3. Pouvoir annuler le dernier dé
- **Ailleurs** : Slice & Dice, dont les joueurs citent le bouton « annuler ».
- **Morvane** : un toucher joue le dé tout de suite, sans retour possible (doigt qui glisse = figure gâchée).
- **Proposition** : annuler le dernier dé tant que l'ennemi n'a pas réagi et que rien de caché n'a été révélé.
- **Effort** : moyen (enregistrer l'état du combat avant chaque dé).

## 4. Progression permanente sans limite
- **Ailleurs** : critiques fréquentes du grind dans les jeux idle/roguelite ; Slay the Spire débloque des options plutôt que des stats.
- **Morvane** : Force, Vigueur, Peau de fer à `max: 999` (META dans `js/data.js`), plus talents, pactes, sets, « toutes les stats ».
- **Proposition** : limiter ces trois améliorations (ex. 20 rangs) et débloquer à l'Autel de nouveaux dés, aubaines ou artefacts.
- **Effort** : faible pour la limite ; moyen pour les déblocages + migration des sauvegardes.

## 5. Trop de couches qui font la même chose
- **Ailleurs** : Balatro (peu de systèmes, exploités à fond) ; Jokers of Neon a dû simplifier pour ne pas noyer les nouveaux joueurs.
- **Morvane** :
  - bonus +% : Autel, Talents, Pactes, Sets, Familiers ;
  - modificateurs de descente : Présages, Conditions de salle, préfixes de monstres, Primes, Contrats, Roue, Autel maudit.
- **Proposition** : fusionner (ex. Talents → Pactes, Conditions → préfixes de salle) ; chaque système garde un rôle unique.
- **Effort** : élevé — à faire en dernier.

## 6. Petit reste à nettoyer
- « Coups par seconde » dans la fiche de stats (`js/ui.js:353`) alors que le jeu est au tour par tour.
- **Effort** : très faible.

## Sources
- TouchArcade, Slice & Dice : https://toucharcade.com/2024/04/17/slice-and-dice-iphone-review-ipad-ios-dice-based-roguelike-dungeon-crawler-steam-deck-controller/
- App Store, Slice & Dice : https://apps.apple.com/app/slice-dice/id6449848963
- Blake Crosley, Balatro : https://blakecrosley.com/fr/guides/design/balatro
- Journal du Geek, Balatro : https://www.journaldugeek.com/2025/03/15/game-design-pourquoi-balatro-est-le-jeu-le-plus-addictif-de-sa-generation/
- GamesHub, Balatro : https://www.gameshub.com/news/features/balatro-roguelike-deckbuilder-2637397
- Game Developer, Dicey Dungeons : https://gamedeveloper.com/design/witch-craft-how-i-dicey-dungeons-i-balances-chance-and-predictability
- Slay the Spire, tensions de design : https://saschb2b.github.io/game-mechanics/games/slay-the-spire/design-tensions
- Game Developer, Roguebook : https://www.gamedeveloper.com/design/tackling-deckbuilding-design-in-abrakam-s-roguebook
- TechRadar, Loop Hero et le grind : https://www.techradar.com/news/i-love-loop-hero-but-it-doesnt-respect-my-time-at-all
