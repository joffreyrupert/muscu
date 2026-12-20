# Muscu élastiques

Appli web (un seul fichier `index.html`, HTML + CSS + JS, sans build ni serveur) pour s'entraîner à la maison avec des élastiques :

- **Semaine** : planning type (4 séances + 1 optionnelle), séance du jour, séances faites cette semaine.
- **Séances** : A Poussée · B Fessiers & hanches · C Tirage · D Circuit full body · E Genou/mobilité (optionnelle).
- **Exos** : 30 exercices animés (bonhomme + élastique qui rougit quand il se tend), consignes, erreurs à éviter, variante mini-bande, progression, notes genou.
- **Matériel** : tes élastiques (tubes, mini-bandes) avec couleur et résistance. Tu choisis lequel tu utilises à chaque série (et tu peux combiner 2 tubes).
- **Mode séance** : échauffement, séries/reps, chrono pour les gainages, minuteur de repos avec bip et vibration, écran qui reste allumé, suggestion de passer à plus dur (double progression).
- **Suivi** : historique et courbe de progression par exercice.
- **Conseils** : règles de progression, semaine légère, genou, nutrition, planning modifiable, export/import JSON.

Les données restent sur le téléphone (localStorage). **Exporte régulièrement** (Conseils → Mes données).

## Utiliser

- En local : double-clic sur `index.html`.
- En ligne (recommandé, pour l'avoir tout le temps sur le téléphone) : GitHub Pages, voir ci-dessous.

## Mettre en ligne avec GitHub Pages

1. Fusionne le code dans la branche `main`.
2. Sur GitHub : **Settings → Pages → Build and deployment → Source : « Deploy from a branch »**, branche `main`, dossier `/ (root)`, puis **Save**.
   - Avec un compte GitHub gratuit, Pages ne fonctionne que si le dépôt est **public** (Settings → General → Danger Zone → Change visibility). Le dépôt ne contient aucune donnée personnelle : tes séances restent sur ton téléphone.
3. Après 1–2 minutes, l'appli est sur `https://joffreyrupert.github.io/muscu/`.
4. Sur le téléphone, ouvre l'adresse puis :
   - iPhone : Safari → Partager → **Sur l'écran d'accueil**
   - Android : Chrome → menu ⋮ → **Installer l'application**

Elle marche ensuite hors-ligne (service worker). Après une mise à jour du code, change `VERSION` dans `sw.js`.

## Modifier le programme

Tout est en haut du script de `index.html` :
- `EXERCISES` : exercices (textes + poses de l'animation),
- `SESSIONS` : séances (séries, fourchette de reps, repos),
- `DEFAULT_PLAN` : planning par défaut,
- `DEFAULT_GEAR` : élastiques par défaut.
