# PhotoTagger pour Windows

Logiciel pour trier, taguer, retrouver et présenter ses photos, sur son propre ordinateur.

## ⬇ [Télécharger PhotoTagger.zip](https://github.com/racineal/PhotoTagger-telechargement/releases/latest/download/PhotoTagger.zip)

Windows 10 ou 11, 64 bits. Rien d'autre à installer : ni Python, ni aucun autre logiciel.

## Installer

1. Téléchargez le fichier avec le lien ci-dessus.
2. Faites un **clic droit** sur `PhotoTagger.zip` › **Extraire tout…**, dans le dossier de votre choix. Ne lancez pas le programme depuis l'intérieur du ZIP.
3. Ouvrez le dossier extrait et double-cliquez sur **Lancer PhotoTagger.bat**.

**Windows affiche « Windows a protégé votre ordinateur » ?** Le programme n'est pas signé par un éditeur payant, Windows ne le connaît donc pas encore. Vérifiez que vous l'avez bien téléchargé ici, puis cliquez sur **Informations complémentaires** › **Exécuter quand même**.

Le guide de démarrage rapide, le manuel complet, les notes de version et l'infographie sont dans le ZIP.

## Ce que fait PhotoTagger

- Mots-clés, description et note écrits dans vos photos, avec une IA gratuite sur votre ordinateur (Ollama) ou avec Claude (payant, avec votre propre clé).
- Recherche en langage courant, calendrier, carte, mosaïque des jours, visages, doublons.
- Analyse d'une photo : couleur, lumière, composition, retouche, parcours du regard.
- Diaporamas et vidéos en musique.
- JPEG, TIFF, PNG, PSD, DNG, CR3, CR2, NEF, ARW, RAF, ORF, RW2, HEIC.

## Vos photos restent chez vous

- L'index, les réglages et les clés restent sur votre ordinateur.
- Une photo n'est envoyée sur Internet que si vous demandez une analyse avec Claude ; elle est alors réduite.
- À chaque lancement, PhotoTagger envoie une statistique anonyme : un identifiant tiré au hasard, sa version, celle de Windows et le nombre de photos indexées. Pour l'arrêter : ⚙ Paramétrer › Statistiques et enregistrement.

## Vérifier le fichier

L'empreinte SHA-256 du ZIP est indiquée sur la [page de la version](https://github.com/racineal/PhotoTagger-telechargement/releases/latest). Dans PowerShell : `Get-FileHash PhotoTagger.zip`.

## Crédits

Co-réalisé par Alain Racine et Claude, by [Photo Studio Racine](https://www.alain-racine.com).
Métadonnées lues et écrites avec [ExifTool](https://exiftool.org), de Phil Harvey.
