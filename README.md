# TLD (tir longue distance)

Une distance = un nombre de clics. Application web hors-ligne pour le tir sportif longue distance, avec des lunettes en MIL ou en MOA.

L'application démarre vide : on crée son profil (prénom), puis sa lunette, son arme et sa munition. Tout reste sur le téléphone.

## Mettre en ligne sur GitHub Pages

1. Envoyer tous les fichiers de ce dossier à la racine du dépôt.
2. **Settings → Pages** : Source « Deploy from a branch », branche `main`, dossier `/ (root)`, puis **Save**.
3. Une à deux minutes plus tard, l'appli est sur `https://<compte>.github.io/<dépôt>/`.

Sur iPhone : ouvrir l'adresse dans Safari, puis Partager → Sur l'écran d'accueil.

## Compte en ligne (Firebase)

Réglages à faire une fois dans la console Firebase (projet `tirs-d7854`) :

1. **Authentication → Méthode de connexion** : activer **E-mail/Mot de passe**, et **Google** si souhaité.
2. **Authentication → Paramètres → Domaines autorisés** : ajouter `<compte>.github.io`.
3. **Firestore Database → Créer une base** (mode production, région Europe), puis onglet **Règles** : coller le contenu de `firestore.rules` et **Publier**.

Le PDF d'un document s'affiche dans l'appli grâce à pdf.js (fichiers `pdf.min.js` et `pdf.worker.min.js`, licence Apache 2.0, Mozilla).

Les clés Firebase dans `index.html` sont publiques par conception ; seules les règles protègent les données. Le profil, le carnet et les documents (photos réduites ou PDF de 650 Ko maximum) sont envoyés dans le compte de l'utilisateur, lisibles par lui seul.

## Écrans

- **Distance** : clics verticaux et latéraux pour la distance choisie, vent météo ou saisi, tir en pente, relevés de clics réels qui recalent l'appli.
- **Corriger** : « je suis trop haut de … cm, trop à gauche de … cm », ou une photo de la cible (deux points pour l'échelle, le centre, puis chaque impact).
- **Table** : toutes les distances, imprimable.
- **Carnet** : séances (distance, coups, groupement, conditions) et trophées.
- **Profil** : armes, lunettes, munitions, documents (licence, carte de tir, certificat médical, assurance) avec échéance et rappel à l'ouverture, compte en ligne, conditions du jour, sauvegarde sur fichier.

## Calcul

- MIL = cm × 10 ÷ m. MOA = cm ÷ (2,91 × centaines de m). Clics = angle ÷ valeur du clic.
- Trajectoire : modèle point-masse avec tables de traînée G1 et G7, densité de l'air selon température et altitude, tir en pente (gravité inclinée), vent latéral et de face.
- Vent : vitesse, direction et rafales viennent d'Open-Meteo.com (données CC BY 4.0, gratuit pour un usage non commercial, sans clé). Le vent météo est donné à 10 m du sol ; l'appli en retient 75 % à hauteur de tir (constante `ABRI` dans `index.html`). Le côté du vent = direction du vent moins direction de tir (boussole du téléphone ou saisie en degrés).
- Non pris en compte : dérive gyroscopique, vent variable le long du trajet.

## Données

- Les réglages, le carnet, les relevés et les documents sont enregistrés dans le navigateur du téléphone. Les photos de cible ne quittent jamais l'appareil. Avec un compte, profil, carnet et documents sont aussi copiés dans Firebase (Google).
- Seule la position arrondie (environ 1 km) part vers Open-Meteo, quand on appuie sur « Vent météo ».
- **Profil → Exporter** crée un fichier de sauvegarde ; **Importer** le relit sur un autre téléphone.

Le calcul est une estimation : toujours confirmer les clics au stand, en commençant par les courtes distances.

© BERNARD 2026
