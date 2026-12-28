# Mayele Studio 1.1.1 — distribution et ressources Microsoft Store

Concepteur et développeur : **Niya Bwenge Daniel**.

**[Télécharger la version actuelle : Windows, Debian/Ubuntu/Linux Mint et Fedora](https://github.com/Daniel-Niya/mayele-studio-releases/releases/latest)**

La release regroupe le Setup Windows x64 et son ZIP, les paquets Linux DEB et RPM,
les empreintes SHA-256 et le guide d'installation. Le dépôt public contient les
fichiers de distribution et les visuels ; le code source de l'application reste privé.

## Paquet destiné à la fiche MSIX

[Télécharger Mayele Studio 1.1.1.0 pour Partner Center](https://github.com/Daniel-Niya/mayele-studio-releases/releases/download/v1.1.1/Mayele-Studio-1.1.1-Store-x64.msix)

Chargez ce fichier dans la fiche MSIX de Partner Center avec l'identité officielle
`HEAVENSOFTCORPORATION.MAYELESTUDIO`. Microsoft assurera la signature après
certification. Les contrôles locaux MakeAppx et les diagnostics du contenu ont
réussi ; le paquet téléchargé n'est pas encore signé pour une installation autonome.

Le choix de langue est proposé avant l'installation EXE Windows, ou au premier
lancement pour les éditions Linux et MSIX. Français, anglais, arabe et portugais
sont embarqués dans le logiciel.

### Dossier des fiches anglaise, arabe et portugaise

**[Télécharger le dossier Microsoft Store EN / AR / PT pour la version 1.1.1](https://github.com/Daniel-Niya/mayele-studio-releases/releases/download/v1.1.1/Mayele-Studio-1.1.1-MS-Store-EN-AR-PT.zip)**

Extraire le ZIP puis ouvrir **00-COMMENCER.html**. Il contient trois fiches prêtes
à copier dans Partner Center : anglais **en-US**, arabe **ar** et portugais
**pt-PT**. La fiche française déjà saisie est conservée.

Chaque langue dispose de six captures de l'interface réelle en 1920 × 1080,
de sept tailles du logo officiel, de deux affiches 2:3 et de deux illustrations
16:9. Les descriptions, fonctionnalités, mots-clés, légendes et informations
de support sont localisés. Le paquet MSIX officiel est inclus dans **00-MSIX**.

Les dimensions, limites de texte et empreintes des fichiers ont été vérifiées.
Les fiches se remplissent manuellement : ce dossier ne soumet rien au Store et
ne constitue pas un fichier CSV d'import. Les textes complets de la licence et
de la politique de confidentialité restent en français.

#### Image d'affiche — accès direct aux deux tailles

**[Télécharger uniquement les six affiches EN / AR / PT en ZIP](https://github.com/Daniel-Niya/mayele-studio-releases/releases/download/v1.1.1/Mayele-Studio-1.1.1-Affiches-Store-EN-AR-PT.zip)**

Extraire le ZIP puis ouvrir **00-AFFICHES.html**, ou enregistrer un PNG directement :

| Langue | 720 × 1080 | 1 440 × 2 160 |
| --- | --- | --- |
| Anglais — en-US | [PNG](assets/1.1.1/affiches/en-US/image-affiche-720x1080.png) | [PNG](assets/1.1.1/affiches/en-US/image-affiche-1440x2160.png) |
| Arabe — ar | [PNG](assets/1.1.1/affiches/ar/image-affiche-720x1080.png) | [PNG](assets/1.1.1/affiches/ar/image-affiche-1440x2160.png) |
| Portugais — pt-PT | [PNG](assets/1.1.1/affiches/pt-PT/image-affiche-720x1080.png) | [PNG](assets/1.1.1/affiches/pt-PT/image-affiche-1440x2160.png) |

Ces dimensions correspondent au ratio **2:3** dans la
[documentation Microsoft](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/screenshots-and-images).
Si votre formulaire indique « 9:16 » avec ces dimensions, choisissez les dimensions
affichées : les PNG fournis font exactement 720 × 1080 et 1440 × 2160 pixels.
Ce sont les mêmes illustrations que dans le dossier complet, regroupées sans
recadrage ni modification. Chargez un PNG dans le champ Image d'affiche de sa
langue ; ne chargez pas le ZIP comme image.

### Visuels de la fiche française

`export-store-assets.ps1` compile un outil séparé contre le JAR déjà construit.
Il exporte quatre vues de l'interface réelle en **PNG 1920 × 1080**, le logo officiel
en **PNG 1080 × 1080**, une affiche **PNG 720 × 1080** et des légendes françaises. Il utilise uniquement
les exemples de bibliothèque intégrés, sans charger les projets personnels ni les
préférences utilisateur. Aucun outil de capture n'est ajouté au JAR ou au Setup.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\export-store-assets.ps1
```

Les fichiers se trouvent dans `dist/store-assets-0.11.1`, avec l'archive
`dist/Mayele-Studio-0.11.1-Visuels-Store.zip`. Le script contrôle le format PNG,
les dimensions, la taille inférieure à 50 Mo et la différence entre les images.
Les légendes sont destinées aux champs du Store ; elles ne sont pas superposées
aux captures. Le logo source reste intact et sa transparence est conservée.

Fichiers officiels pour la fiche française :

- [Logo principal PNG 1080 × 1080](https://raw.githubusercontent.com/Daniel-Niya/mayele-studio-releases/store/assets/0.11.1/logo-store-1080.png).
- [Affiche portrait 2:3 PNG 720 × 1080](https://raw.githubusercontent.com/Daniel-Niya/mayele-studio-releases/store/assets/0.11.1/affiche-store-720x1080.png).
- [Quatre captures, logo, affiche et légendes en ZIP](https://raw.githubusercontent.com/Daniel-Niya/mayele-studio-releases/store/assets/0.11.1/Mayele-Studio-0.11.1-Visuels-Store.zip).

L'affiche reprend les couleurs du splash et le logo officiel, avec des motifs
de modélisation discrets. Le nom du logiciel, le logo et les textes restent dans
les deux tiers supérieurs pour éviter les superpositions du Store en bas d'image.
Le crédit reprend `AppInfo.DESIGNER`. L'affiche ne contient ni photo ni numéro de
version intégré ; son export ne modifie pas les captures ou le logo source.
Importer ce fichier dans **Illustration d'affiche 2:3**.

## Visuels complémentaires pour la fiche MSIX

Les icônes PNG conservent le logo officiel et sa transparence :

- [Icône 1:1 — 300 × 300](assets/vignettes/logo-vignette-300.png)
- [Icône 1:1 — 150 × 150](assets/vignettes/logo-vignette-150.png)
- [Icône 1:1 — 71 × 71](assets/vignettes/logo-vignette-71.png)

Illustrations promotionnelles 16:9, assorties au logo et à l'affiche :

- [PNG 1920 × 1080](assets/illustrations/illustration-16x9-1920x1080.png)
- [PNG 3840 × 2160](assets/illustrations/illustration-16x9-3840x2160.png)

Ces illustrations ne comportent pas de texte, de drapeau, de photo ou de capture
d'interface. Les éléments essentiels restent dans les deux tiers supérieurs,
selon les [consignes Microsoft](https://learn.microsoft.com/fr-fr/windows/apps/publish/publish-your-app/msix/screenshots-and-images).
Choisir le PNG de la taille demandée dans chaque champ Partner Center.

Les quatre captures présentent l'architecture SysML, les cas d'utilisation UML,
les onglets et propriétés d'un diagramme de classes, puis le guide UML/SysML intégré.
Importer les images PNG dans la fiche **Français** ; copier les légendes proposées
dans les champs correspondants. Le ZIP doit être extrait avant l'importation.

### Packages et mises à jour

Le code source reste dans le dépôt privé. Les installateurs actuels sont regroupés
dans la release publique 1.1.1. L'édition EXE utilise le canal officiel de mise à
jour ; le MSIX est géré par le Microsoft Store après certification. Les éditions
Linux se mettent à jour avec le nouveau paquet `.deb` ou `.rpm`.

## Bande-annonce de présentation

**[Télécharger la bande-annonce et les fichiers d'accessibilité en ZIP](assets/bande-annonce/Mayele-Studio-Bande-annonce-Store.zip)**

Extraire le ZIP puis charger le MP4 dans **Bandes-annonces**. Associer ensuite :

- la [miniature PNG 1920 × 1080](assets/bande-annonce/Mayele-Studio-Miniature-1920x1080.png) ;
- les [sous-titres français WebVTT](assets/bande-annonce/Mayele-Studio-Sous-titres-fr.vtt) ;
- l'[audiodescription française MP3](assets/bande-annonce/Mayele-Studio-Audiodescription-fr.mp3).

Titre : **Mayele Studio — Concevez et modélisez avec UML et SysML**.

Le montage dure environ 45 secondes en Full HD et présente les composants réels
du logiciel avec des manipulations scriptées et des projets de démonstration.
La narration est une voix française de synthèse. Le concepteur et développeur
est **Niya Bwenge Daniel**. Aucun code source n'est inclus dans l'archive.
