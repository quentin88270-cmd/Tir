# Clics Tir

Une distance = un nombre de clics. Application web hors-ligne (sauf la recherche du vent) pour le tir sportif longue distance, avec des lunettes en MIL ou en MOA.

## Mettre en ligne sur GitHub Pages

1. Créer un dépôt public, par exemple `clics-tir`.
2. **Add file → Upload files** : envoyer tous les fichiers de ce dossier à la racine, puis **Commit changes**.
3. **Settings → Pages** : Source « Deploy from a branch », branche `main`, dossier `/ (root)`, puis **Save**.
4. Une à deux minutes plus tard, l'appli est sur `https://<compte>.github.io/clics-tir/`.

Sur iPhone : ouvrir l'adresse dans Safari, puis Partager → Sur l'écran d'accueil.

## Écrans

- **Distance** : clics verticaux et latéraux pour la distance choisie, vent compensé.
- **Corriger** : « je suis trop haut de … cm, trop à gauche de … cm », et l'appli donne les clics.
- **Table** : toutes les distances, imprimable, avec les relevés faits au stand.
- **Matériel** : lunettes, munitions, température, altitude.

## Calcul

- MIL = cm × 10 ÷ m. MOA = cm ÷ (2,91 × centaines de m). Clics = angle ÷ valeur du clic.
- Trajectoire : modèle point-masse avec tables de traînée G1 et G7, densité de l'air selon température et altitude.
- Non pris en compte : dérive gyroscopique, tir en pente, vent variable le long du trajet.
- Vent : vitesse, direction, rafales, température et altitude viennent d'Open-Meteo.com (données CC BY 4.0, gratuit pour un usage non commercial, sans clé). Le vent météo est donné à 10 m du sol ; l'appli en retient 75 % à hauteur de tir (constante `ABRI` dans `index.html`).
- Le côté du vent = direction du vent moins direction de tir (boussole du téléphone ou saisie en degrés).
- Réglages enregistrés dans le navigateur du téléphone. Seule la position arrondie (environ 1 km) part vers Open-Meteo, quand on appuie sur « Vent météo ».

Le calcul est une estimation : toujours confirmer les clics au stand.

© BERNARD 2026
