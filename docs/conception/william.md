# Conception — William

BF dont je suis responsable : BF-01 (boost), BF-05 (caméra de boost), BF-09 (échappement du boost), BF-13 (son du boost), BF-17 (barre de boost).

## 1. Matrice CRUD de mes données

| Donnée | Persistante? | C · Créer | R · Lire | U · Modifier | D · Supprimer |
|---|---|---|---|---|---|
| Énergie disponible du boost | Non | BF-01 · `CarBoost` initialise la réserve à sa capacité maximale. | BF-01 · `CarBoost` vérifie l’énergie restante avant d’appliquer le boost. BF-17 · `BoostUI` affiche la valeur disponible. | BF-01 · `CarBoost` consomme l’énergie pendant le boost et la régénère au relâchement. | — La réserve reste définie même quand elle vaut zéro. Elle est réinitialisée à la prochaine instanciation du véhicule. |
| État actif ou inactif du boost | Non | BF-01 · `CarBoost` calcule le premier état à partir des conditions d’activation. | BF-05 · `PlayerCamera` reçoit l’état via `SetBoosting(bool)`. BF-09 et BF-13 · `CarBoost` consulte le même état pour les particules et le son dans l’implémentation actuelle. | BF-01 · `CarBoost` recalcule l’état quand les conditions changent, par exemple quand la touche est relâchée ou que la réserve est épuisée. | — L’arrêt du boost remet l’état à inactif. Il n’y a pas d’opération de suppression. |
| Meilleur temps de la piste (proposé) | Oui | BF proposé · `DepotMeilleurTemps` (classe proposée) enregistre le premier temps valide. | BF proposé · `DepotMeilleurTemps` lit le record sauvegardé pour comparer le temps final. | BF proposé · `DepotMeilleurTemps` remplace le record si le nouveau temps est inférieur. | — Aucune réinitialisation du record n’est prévue dans la proposition. |

Le meilleur temps est proposé comme donnée persistante pour couvrir la partie équipe du laboratoire en solo. Le BF-20 prévoit l’indication d’un record, sans préciser sa conservation entre les sessions.

## 2. Mes classes et leur couche

| Classe | Couche | Rôle en une phrase |
|---|---|---|
| `CarController` | Logique | Applique les commandes de déplacement du véhicule. |
| `CarBoost` | Logique | Pilote l’activation du boost, la consommation d’énergie et la force appliquée au véhicule. |
| `BoostUI` | Présentation | Affiche l’énergie de boost disponible dans le HUD. |
| `PlayerCamera` | Présentation | Configure le suivi du véhicule et anime la caméra pendant le boost. |
| `DepotMeilleurTemps` (classe proposée) | Données | Lit et enregistre le meilleur temps entre les sessions. |

## 3. Constats SOLID

### C1 — PlayerCamera · SRP · Violé

- Ce que montre le diagramme : `ChangeCamPrefs(vehicle, distance, height)` configure le suivi, tandis que `SetBoosting(bool)` et `boostAnimator` pilotent l’animation du boost.
- Pourquoi c’est violé : modifier le cadrage du véhicule et modifier la transition du champ de vision sont deux raisons indépendantes de modifier la même classe.
- Proposition : déplacer `SetBoosting(bool)` et `boostAnimator` vers `EffetCameraBoost` (classe proposée, Présentation). Ce composant reçoit l’état produit par `CarBoost`. `PlayerCamera` garde `ChangeCamPrefs(...)` et le suivi.
- BF touchés : BF-05, déclenché par BF-01.
- Issue : #59.

### C2 — PlayerCamera · OCP · Respecté pour les réglages de suivi

- Ce que montre le diagramme : `ChangeCamPrefs(vehicle, distance, height)` reçoit la cible et les réglages comme paramètres.
- Pourquoi c’est respecté : un véhicule qui requiert une distance ou une hauteur différente peut fournir d’autres valeurs au même appel. Aucun changement à cette méthode n’est nécessaire pour ce cas.
- BF touché : BF-05.

### C3 — CarBoost · DIP · Respecté pour la persistance

- Ce que montre le diagramme : `energieActuelle` est un attribut de `CarBoost` et `ConsommerEnergie(deltaTime)` modifie cette réserve de partie. Le diagramme ne montre aucune méthode de sauvegarde ni relation vers un stockage pour cette classe.
- Pourquoi c’est respecté : dans ce scénario, la logique de boost travaille sur une valeur en mémoire. Elle ne lit ni n’écrit elle-même un fichier ou des préférences. Ce constat porte sur la frontière entre Logique et Données.
- BF touchés : BF-01, BF-17.
