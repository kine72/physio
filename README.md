# Bilan kiné et suivi des séances — BP Physio

Adresse : https://kine72.github.io/physio/ (Chrome, PC ou tablette Android ; menu ⋮ › Installer l'application).

- `bilan_kine.html` : l'outil, **tel que livré** par les conversations « Bilan » du projet Claude « cabinet » (version affichée en bas de la colonne Patients). Ne pas le modifier ici à la main.
- `index.html`, `manifest.json`, `sw.js`, icônes : enveloppe qui rend l'outil installable et utilisable hors ligne. Elles ne changent rien au fonctionnement.

## Mettre à jour
Remplacer `bilan_kine.html` par la nouvelle version (même nom), puis changer le numéro `physio-vN` dans `sw.js` pour que les tablettes rechargent.

## Données
- Base dans le navigateur (IndexedDB « bp_physio ») **propre à chaque appareil et à chaque adresse** : la base du fichier ouvert sur le PC (`file:///…`) n'est pas celle de cette adresse. Pour démarrer : ⋯ Outils › Importer une sauvegarde, ou choisir le dossier de sauvegarde.
- ⋯ Outils › Dossier de sauvegarde : un fichier JSON par patient dans le dossier choisi (en clair).
- **Conflits** : la fusion se fait patient entier, le plus récent gagne. Un même patient modifié sur deux appareils = les séances de l'un écrasent celles de l'autre.

Aucune donnée patient dans ce dépôt.
