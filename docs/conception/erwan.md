# Conception — Erwan

BF dont je suis responsable : BF-02 (points de contrôle), BF-06 (compte à rebours), BF-10 (dérapage), BF-14 (son des points de contrôle), BF-18 (chronomètre).

L’analyse s’appuie sur le [diagramme officiel du TP06-07-08](../uml/UML_Classes.pdf) et sur le code de `6e263f4` dans la branche locale `erwan/bf-10-derapage`. La référence locale `origin/main` est à `cbada83`. Elle contient déjà la validation BF-02, le chrono cumulé BF-18 et le bip BF-14. Sur cette référence, le calcul de fin de tour est encore dans `AddNextCheckpoint`. L’extraction de `CompleteLapTiming`, les changements BF-06 et l’extraction de la règle de poussière BF-10 sont visibles sur la branche locale.

## 1. Matrice CRUD de mes données

| Donnée | Persistante? | C · Créer | R · Lire | U · Modifier | D · Supprimer |
|---|---|---|---|---|---|
| Entrées de la liste des points de contrôle restants (`_currentList`) | Non | BF-02 · `LapsManager.PopulateList` ajoute les anneaux du tour au démarrage, puis au changement de tour. | BF-02 · `LapsManager.AddNextCheckpoint` vérifie si la liste est vide, puis lit le premier anneau si elle en contient encore. | — : une entrée désigne un anneau fixe. La progression retire une entrée complète. L’activation change l’état de l’objet dans la scène. | BF-02 · `LapsManager.RemoveLastCheckpoint` retire l’entrée d’index 0 avec `RemoveAt(0)` après validation. L’objet Unity est désactivé et reste dans la scène. |
| Temps de course (`_timer`, `_currentTime`, `_totalTime`) | Non | BF-18 · `LapsManager` initialise les compteurs à zéro lors de la création de son instance. | BF-18 · `LapsManager.Update` lit le cumul et le temps du tour pour l’affichage. `AddNextCheckpoint` transmet le cumul final à `HighscoreController.EndGame`. | BF-18 · `LapsManager.Update` ajoute `Time.deltaTime` une fois la course démarrée et jusqu’à sa fin. `CompleteLapTiming` ajoute le temps du tour au cumul, puis remet `_timer` à zéro. | — : remettre le compteur à zéro change sa valeur. Aucun effacement du temps de course n’est prévu pendant la partie. |
| Valeur du compte à rebours (`UIManager.timer`) | Non | BF-06 · `UIManager` définit une valeur initiale de 3 s, exposée dans l’Inspector. | BF-06 · `UIManager.Update` lit la valeur pour choisir entre le nombre à afficher et « GO! ». | BF-06 · `UIManager.Update` soustrait `Time.smoothDeltaTime` pendant le décompte. | — : `UIManager.HideTimer` masque le texte après « GO! ». La valeur reste dans le composant. |

Dans le PDF, `currentList` et `timer` de `LapsManager` correspondent à `_currentList` et `_timer` dans le code. Les détails du cumul et de l’affichage figurent dans le code. Le bip de BF-14 est un effet déclenché après validation, et la règle BF-10 décide si la poussière doit être affichée.

**Persistance à valider en équipe.** `GameManager.SaveHighscore` met à jour le meilleur temps par véhicule dans `highscoreData`, conservé en mémoire entre les scènes via `DontDestroyOnLoad`. Le code étudié ne montre aucune écriture sur disque pour ces records. Si aucune autre matrice ne couvre une donnée persistante prévue au cahier des charges, un membre doit ajouter le meilleur temps comme « BF proposé », avec un stockage local et une classe de données proposée.

## 2. Mes classes et leur couche

| Classe | Couche | Rôle en une phrase |
|---|---|---|
| `LapsManager` | Logique, avec des tâches de présentation | Orchestre la progression de la course en pilotant aussi directement le compteur, le texte du temps, la minimap et le bip (BF-02, BF-14, BF-18). |
| `LapRing` | Logique | Transmet au gestionnaire la sortie du volume de déclenchement de son anneau (BF-02). |
| `UIManager` | Présentation, avec une décision de logique | Présente les consignes et le compte à rebours, dont la fin autorise le départ via `GameManager.IsGameStarted` (BF-06, BF-18). |
| `CarController` | Logique, avec des effets de présentation | Contrôle le mouvement et le contact des roues tout en pilotant leurs effets visuels de dérapage (BF-10). |
| `TireDustRule` (présente dans le code, à ajouter au diagramme si retenue) | Logique | Décide si les conditions de surface, de dérapage et de vitesse permettent d’émettre de la poussière (BF-10). |
| `GameManager` (code, hors diagramme) | Logique | Conserve l’état partagé de la course et les meilleurs temps de la session en mémoire (BF-06, BF-18). |
| `HighscoreController` | Présentation, avec des tâches de logique | Affiche le classement après avoir marqué la course comme terminée et transmis le temps à `GameManager` (BF-18). |
| `MinimapController` et `TimePopup` (code, hors diagramme) | Présentation | Le premier affiche les repères de la minimap et le second anime l’affichage temporaire du temps du tour (BF-02, BF-18). |
| `PauseMenu` (code, hors diagramme) | Présentation, avec une tâche de logique | Gère le menu de pause et repositionne le véhicule au dernier point valide quand le joueur demande une récupération (BF-03, point fourni par BF-02). |

Aucune des trois classes attribuées à Erwan ne sauvegarde des données entre deux lancements du jeu. Le PDF décrit une classe `RespawnController`. Dans le parcours du code vérifié, `PauseMenu.FindPlayerAndRecover` lit directement `LapsManager.LastCheckpoint`. Le rôle de `ResultsUI` apparaît dans le PDF. Dans le code vérifié, `HighscoreController.Update` remplit lui-même les textes du classement.

## 3. Constats SOLID

### C1 — LapsManager · SRP · Violé

- Ce que montre le diagramme : `currentLap`, `currentList`, `RemoveLastCheckpoint` et `AddNextCheckpoint` décrivent la progression. `timer` indique que cette classe possède aussi le temps de course.
- Pourquoi c’est violé : le code confirme plusieurs raisons indépendantes de modifier la classe. `RemoveLastCheckpoint` valide l’anneau et appelle `PlayCheckpointSound`. `Update` fait avancer le chronomètre et écrit le texte. `PopupSaveLastTime` construit et colore une nouvelle ligne d’affichage. Le format du temps ou le bip peuvent changer même si les règles de validation restent les mêmes. Ces détails d’affichage et de son ne figurent pas dans la boîte UML.
- Proposition (si violé) : garder dans `LapsManager` l’ordre des anneaux, la progression des tours et la référence de réapparition. Confier le calcul du chrono à `RaceTimer` (classe proposée, Logique), le format et le temps rouge à `RaceHud` (classe proposée, Présentation), et `PlayCheckpointSound` à `CheckpointAudio` (classe proposée, Présentation). Le HUD reçoit les valeurs à afficher et le son se déclenche sur une notification de passage valide. On peut modifier un effet visuel ou sonore sans toucher à la validation. La garde BF-02 reste testable séparément.
- BF touchés : BF-02, BF-14, BF-18. Le chrono conserve le départ donné par BF-06.
- Issue : à renseigner après publication.

### C2 — CarController · OCP · Violé

- Ce que montre le diagramme : `Move` et `HandleMovement` appartiennent à la classe de base `CarController`. Le PDF ne détaille ni le traitement par roue ni les surfaces. Le parcours de ces méthodes dans le code permet de vérifier le point d’extension.
- Pourquoi c’est violé : `HandleMovement` passe par `AreAnyWheelsOnGround`, qui appelle `HandleWheelOnGround(Wheel, ref int, ref bool)`. `HandleFriction` reconnaît `Grass` et `Road` avec des tests sur le nom du matériau. Une nouvelle surface avec sa propre adhérence, par exemple le gravier, obligerait à modifier cette méthode commune. La règle `TireDustRule.ShouldEmit` est déjà isolée et testable. Le choix des réglages de surface demeure codé dans le contrôleur.
- Proposition (si violé) : utiliser une table de profils de surface configurable dans l’Inspector, avec le matériau, les coefficients d’adhérence avant et latérale, et un profil par défaut. Garder la règle actuelle de poussière pour l’herbe. Ajouter le gravier devrait demander une entrée de configuration plutôt qu’un nouveau test dans `HandleFriction`. Les réglages route et herbe restent vérifiables sans réécrire la méthode.
- BF touchés : BF-10.
- Issue : à renseigner après publication.

### C3 — LapRing · DIP · Violé

- Ce que montre le diagramme : le champ `lapsManager: LapsManager` relie l’anneau au gestionnaire concret, avec `OnTriggerExit(other: Collider)` d’un côté et `RemoveLastCheckpoint(ring: GameObject)` de l’autre.
- Pourquoi c’est violé : `LapRing.Start` cherche précisément `LapsManager` à deux niveaux au-dessus de l’anneau. `OnTriggerExit` appelle ensuite ce composant. Le signal de sortie est donc lié à une classe et à une structure de scène précises. Si le montage change, la recherche peut échouer et le passage ne sera pas transmis. Le problème concerne une dépendance entre composants de logique. L’anneau n’effectue aucun accès à un fichier ou à une base de données.
- Proposition (si violé) : introduire le contrat `ICheckpointExitReceiver` (interface proposée) pour recevoir l’anneau qui signale une sortie. Assigner dans l’Inspector un champ de type `MonoBehaviour`, vérifier qu’il implémente le contrat au démarrage, puis utiliser l’interface dans `OnTriggerExit`. `LapsManager` implémente le contrat et délègue à sa méthode de validation. Un test peut brancher un autre récepteur et la hiérarchie de la scène peut évoluer sans changer `LapRing`.
- BF touchés : BF-02, avec effet indirect sur BF-14 et BF-18 si le passage n’arrive pas au gestionnaire.
- Issue : à renseigner après publication.
