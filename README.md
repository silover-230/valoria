# Valoria ☁️

Une appli mobile pour trouver ses 4 valeurs et décider comment les incarner au quotidien.

## Les étapes

1. **Choisir** : 100 mots à swiper, à droite pour garder, à gauche pour refuser.
2. **Grouper** : les mots gardés arrivent dans des nuages, à glisser dans 4 groupes. Un bouton peut les ranger automatiquement, et chaque mot peut être retiré.
3. **Nommer** : chaque groupe reçoit un nom, qui devient une valeur.
4. **Vivre** : pour chaque valeur, on répond à « Comment est-ce que je souhaite incarner cette valeur au quotidien ? »

À la fin, les 4 valeurs s'affichent avec un dessin et se téléchargent en PDF.

## Lancer l'appli

Ouvrir `index.html` dans un navigateur. Il n'y a rien à installer : tout le code est dans ce fichier.

## Où vont les réponses

- **Hors de Claude** : dans le navigateur de l'appareil (`localStorage`). Elles ne sont pas synchronisées, et vider les données du navigateur les efface.
- **Dans Claude** : aussi dans l'espace privé du compte, ce qui les synchronise entre appareils.

Aucune réponse n'est enregistrée dans ce dépôt.
