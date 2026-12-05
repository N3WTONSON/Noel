# Dossier musique AuraRoom (lu par Alexa)

Déposez ici vos musiques. **Un sous-dossier = une ambiance** lue en boucle, pistes dans l'ordre alphabétique (préfixez `01 `, `02 `…).
Un fichier posé directement ici = une ambiance d'une seule piste.

```
musique/
  adresse.txt            ← adresse HTTPS de publication (à renseigner une fois)
  Noel calme/            ← Alexa : « demande à aura room musique noel calme »
    01 Clochettes.mp3
    02 Douce nuit.flac
  Pluie d'ete.mp3        ← Alexa : « demande à aura room musique pluie d'ete »
```

- Le **nom du dossier est le nom prononcé** : 2 à 5 mots simples, sans chiffre au milieu, différent des vidéos (feu de cheminée, village de noël…).
- Formats : MP3, M4A, AAC, WAV, FLAC, OGG, OPUS, WMA (avec ffmpeg) ; **MP3 seulement sans ffmpeg**.
- Fichiers commençant par `.` ou `_` : ignorés.
- Musiques personnelles ou libres de droits uniquement : l'hébergement GitHub Pages est **public**.

Ensuite : lancez `PREPARER-MUSIQUE.bat` (dossier parent) et suivez `../LISEZMOI.md`, section « Musique ».
