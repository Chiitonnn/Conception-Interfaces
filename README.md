# TP1 – Audit d'interfaces

Pour chaque écran : des frictions avec un correctif et la loi ergonomique associée, puis 3 risques d'accessibilité (WCAG 2.1 AA).

**Lien Figma 4 feuilles: https://www.figma.com/design/jGdWahA03rzWn4h57mULvI/Sans-titre?node-id=0-1&p=f&t=mq3wMLy2Viyhpwgn-0**

**Lien Figma Wireframes: https://www.figma.com/design/Pm9WWXUpRxmWofvNpgzG9O/Untitled?node-id=0-1&p=f&t=rvD3yyMnYs1pqAxr-0**


---

## A1 – ModelPulse (monitoring d'un modèle)

### Frictions

| Friction | Correctif | Loi |
|---|---|---|
| Les KPI n'ont ni légende, ni échelle, ni contexte (on ne sait pas si 0.49 est bon ou mauvais) | Coller l'unité, un seuil et une tendance à chaque valeur | Gestalt (proximité) |
| Trop de statistiques affichées, les infos importantes ne ressortent pas | Garder les indicateurs clés en haut, déplacer le reste dans un second niveau | Miller |
| Precision, Recall et AUC sont les métriques les plus importantes mais au même niveau que les autres | Les regrouper dans un bloc dédié, séparé des métriques d'infrastructure (CPU, GPU, RAM…) | Miller (chunking) |
| Le statut « Healthy » s'affiche alors que la Precision est à 0.10 | Calculer le statut à partir des seuils des métriques clés et afficher les alertes dans la vue d'état | Miller (garder le signal) |

### Risques d'accessibilité

1. **Couleur seule** : l'état « Healthy » doit aussi avoir une icône ou un texte.
2. **Contraste** : les petits chiffres et libellés des KPI sont à vérifier (≥ 4,5:1).
3. **Graphique train / validation** : la légende ne repose que sur des carrés de couleur, il faut ajouter un style de trait ou un libellé explicite.

---

## A2 – TagFlow (annotation d'images)

### Frictions

| Friction | Correctif | Loi |
|---|---|---|
| 27 classes affichées d'un bloc, sans recherche | Ajouter une barre de recherche et regrouper les classes | Miller |
| Trop de choix simultanés, pas de favoris | Ajouter des favoris / classes récentes | Hick |
| Aucun bouton d'action alors que c'est l'action principale | Ajouter des boutons (valider, suivant…) grands et bien visibles | Fitts |
| La classe sélectionnée ne se distingue pas des autres | Lui donner un style différent (fond, bordure, coche) | Gestalt (similarité) |

### Risques d'accessibilité

1. **Contraste** : texte gris-bleu sur fond sombre (« Image #1284 ») et gris sur gris clair dans la liste, sous les 4,5:1.
2. **Clavier** : pas de focus visible ni d'ordre de tabulation défini, alors que l'annotation est une tâche répétitive qui se fait au clavier.
3. **Labels et couleur** : les labels techniques (`classe_01_voiture`) sont peu compréhensibles, et l'état « sélectionné » ne doit pas reposer sur la couleur seule (ajouter une coche).

---

## A3 – TrainDeck (configuration d'entraînement)

### Frictions

| Friction | Correctif | Loi |
|---|---|---|
| Trop de champs affichés sur une seule page | Passer à un parcours en étapes (wizard), paramètres avancés repliés | Hick |
| Aucun regroupement : tous les paramètres sont au même niveau | Regrouper par thème : modèle, optimisation, données, régularisation | Miller |
| Labels dans les placeholders, pas de zones encadrées, types de champs peu adaptés | Labels visibles, sections encadrées, champs adaptés (liste, curseur, interrupteur) | Gestalt (proximité, clôture) |
| Le bouton « Lancer » est en haut à droite, loin du reste du parcours | Le placer en bas du formulaire | Fitts |

### Risques d'accessibilité

1. **Labels** : le placeholder disparaît à la saisie et son gris clair sur blanc a un contraste insuffisant.
2. **Clavier** : navigation et focus à vérifier sur 30 champs, avec un ordre de tabulation logique.
3. **Erreurs** : risque de lancer un entraînement par erreur (pas de confirmation, pas d'états d'erreur ni de validation), et l'ID du run (`run_9f3a21c8…`) est illisible et sans explication.

---

## A4 – AskLab (chat IA)

### Frictions

| Friction | Correctif | Loi |
|---|---|---|
| Le bouton « Effacer la conversation » est collé à la zone de saisie et le bouton d'envoi n'est pas assez mis en avant | Éloigner « Effacer » (menu secondaire, avec confirmation), agrandir « Envoyer » | Fitts |
| Pas d'historique de chat | Ajouter une liste de conversations avec recherche | Miller (naviguer) |
| Pas de gestion des conversations | Ajouter renommer, archiver, supprimer, facilement accessibles | Fitts |
| Le choix du modèle est dans l'en-tête, pas dans le chat | Le placer dans la conversation, là où se fait l'action | Fitts |
| Trop d'options d'écriture dans la barre de prompt | Réduire la barre et regrouper modèle, style, pièces jointes et fonctionnalités dans un menu | Hick |

### Risques d'accessibilité

1. **Clic accidentel** : on peut effacer une conversation en voulant envoyer un message, à cause de la position des boutons. Ajouter une confirmation avant suppression et espacer les cibles.
2. **Clavier et labels** : barre de prompt chargée d'icônes sans texte, donc focus et ordre de tabulation à vérifier, et chaque icône doit avoir un label explicite.
3. **Couleur** : le contraste du rouge est à vérifier (≥ 4,5:1) et l'information ne doit pas passer par la couleur seule.

# TP — Wireframes du parcours

# Cadrage MD

## Persona 

Data Analyste Junior / Auto-entrepreneur gérant son propre modèle voulant regarder avec simplicité les statistiques de son modèle de prévision des ventes sur un dashboard propre, fluide, clair et professionnel. Le but étant de récolter les informations les plus importantes le plus rapidement possible grâce à la mise en page avantageuse et donner la possiblité avec facilité de re entrainer le modèle suite à une alerte sur une période de données d'entrainement choisie.

## Parcours 

Vue d'ensemble : Camille voit que la précision (82 %) est sous l'objectif (90 %) et qu'une alerte « Drift détecté » est apparue.
Alerte : elle comprend la cause (les données ont changé) et l'impact (de 92 % à 82 %).
Action : elle choisit les données et lance le ré entraînement.
Confirmation : elle voit que le réentraînement est lancé.
Résultat : elle voit que le nouveau modèle atteint 91 %, puis revient à la vue d'ensemble sur le dashboard.

## Critères de succès

Rapidité : depuis la vue d'ensemble, on comprend en moins de 5 secondes qu'il y a un problème.
Peu de clics : le réentraînement se lance en 3 clics.
Compréhension : facile d'expliquer la cause de l'alerte.
Pas d'erreur : chaque écran a un seul bouton principal, et on peut toujours revenir en arrière (Retour, Annuler)..