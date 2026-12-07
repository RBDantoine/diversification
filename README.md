# Diversification

Petite appli web (PWA) pour suivre la diversification alimentaire d'un bébé : aliments introduits et leur date, allergènes majeurs, PDF à transmettre à la crèche.

- Les repères viennent du carnet de santé (colonne « entre 4 et 6 mois ») et de Santé publique France, complétés par des conseils sourcés (Anses, ESPGHAN, EAACI…). Ils ne remplacent pas l'avis du pédiatre.
- **Les données restent sur le téléphone** de chaque personne (stockage du navigateur). Rien n'est envoyé sur Internet. Un bouton permet de faire une sauvegarde dans un fichier et de la restaurer.

## Installer l'appli

- **Android (Chrome)** : ouvrir le lien, puis menu ⋮ → « Installer l'application » ou « Ajouter à l'écran d'accueil ».
- **iPhone (Safari)** : ouvrir le lien, puis bouton Partager → « Sur l'écran d'accueil ».

## Publier une mise à jour

1. Modifier les fichiers.
2. Augmenter `VERSION` dans `sw.js` et `APP_VERSION` dans `index.html` (par exemple 1.0.0 → 1.0.1).
3. Envoyer les fichiers sur ce dépôt. À l'ouverture suivante, l'appli affiche « Nouvelle version disponible » ; les données sont conservées.

Ne jamais changer l'adresse du site : les données sont rattachées à cette adresse.
