# Najm Sahel – Le Jeu du Virage

Jeu de fans **non officiel** de l'Étoile Sportive du Sahel : quiz sur l'histoire du club,
jeu de rythme « Tambour du Virage », table d'ambiance de stade (chants originaux, foule,
tambours, craquage) et frise historique. Tout fonctionne hors ligne.

## Obtenir l'APK sans Android Studio (GitHub Actions)
1. Crée un dépôt GitHub (ex. `najm-sahel-apk`) et envoie tout le contenu de ce dossier.
2. GitHub compile automatiquement (onglet **Actions**, ~4 min).
3. Télécharge `NajmSahel.apk` dans l'onglet **Releases** depuis ton téléphone, puis installe-le
   (autorise « Installer des applis inconnues » pour ton navigateur).

```bash
git init && git add . && git commit -m "Najm Sahel"
git branch -M main
git remote add origin https://github.com/<ton-compte>/najm-sahel-apk.git
git push -u origin main
```

## Avec Android Studio
Ouvre ce dossier, attends la synchro Gradle, puis **Build > Build APK(s)**.

## Ajouter tes propres chants (enregistrements de tribune)
- Dans l'appli : *Ambiance Stade > Mes chants du virage > + Ajouter* (fichiers du téléphone).
- Ou intégrés à l'APK : copie les MP3 dans `app/src/main/assets/www/audio/`,
  déclare-les dans `audio/playlist.js`, puis recompile.
Utilise uniquement des enregistrements que tu as le droit de diffuser.

## Modifier le jeu
Tout le jeu est dans `app/src/main/assets/www/index.html` (quiz, chants, frise).
