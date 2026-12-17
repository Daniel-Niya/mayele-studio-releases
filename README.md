# Mayele Studio — préparation Microsoft Store

Concepteur et développeur : **Niya Bwenge Daniel**.

## URL directe du package 0.11.1

L'installateur Windows x64 est disponible sans redirection à cette adresse :

```text
https://raw.githubusercontent.com/Daniel-Niya/mayele-studio-releases/store/Mayele-Studio-0.11.1-Setup-win-x64.exe
```

La branche publique `store` contient l'installateur, son empreinte, les documents
et les visuels de la fiche du Store. Elle ne contient pas le code source.
Le fichier est identique à celui publié dans la release officielle 0.11.1 :

- Taille : **29 285 753 octets**.
- SHA-256 : `97e417c51e0a66152afd5f03026127155063fde605ef363042084d77f08a75ca`.
- Architecture : **x64** ; type : **EXE** ; installation silencieuse : **`/S`**.
- Installation pour l'utilisateur courant ; Java est inclus, sans téléchargement
  de composants pendant l'installation.

Les liens `github.com/.../releases/download/...` passent par une redirection.
Les adresses temporaires obtenues après cette redirection ont une expiration :
elles ne conviennent pas pour une URL de package permanente.

## Codes de retour de l'installateur

L'installateur NSIS 0.11.1 utilise les codes suivants, sans codes personnalisés :

| Code | Signification | Champ Partner Center |
| --- | --- | --- |
| `0` | Exécution normale, sans erreur signalée | Installation réussie |
| `1` | Installation annulée par l'utilisateur | Installation annulée par l'utilisateur |
| `2` | Installation interrompue par le programme d'installation | Divers scénarios d'échec d'installation |

Le code `2` couvre notamment un contrôle initial incompatible (Windows ou
architecture non pris en charge) ou l'échec de l'attente d'une application à fermer.
Il n'identifie pas à lui seul un problème de disque, de réseau ou de sécurité.
Aucun code distinct n'est implémenté pour ces scénarios : laisser leurs champs vides.

Documentation publique de ces codes pour Partner Center :

```text
https://github.com/Daniel-Niya/mayele-studio-releases/blob/store/README.md#codes-de-retour-de-linstallateur
```

Référence : [NSIS — Error Levels](https://nsis.sourceforge.io/Docs/AppendixD.html#D.1).

## Vérifier l'adresse et les octets

La réponse à la requête initiale doit être **HTTP 200**, avec le fichier binaire,
sans en-tête `Location`. Pour vérifier les en-têtes, ne pas suivre les redirections :

```powershell
curl.exe -I --max-time 30 "https://raw.githubusercontent.com/Daniel-Niya/mayele-studio-releases/store/Mayele-Studio-0.11.1-Setup-win-x64.exe"
```

Un téléchargement complet doit également avoir la taille et le SHA-256 ci-dessus.
Une réponse HTTP correcte ne constitue pas une certification Microsoft Store.

## Signature et certification

Le Setup 0.11.1 actuel n'est **pas signé avec Authenticode**. Cette publication
résout l'accès direct au fichier ; elle ne rend pas le package conforme à toutes
les exigences du Store. Pour la soumission EXE/MSI, l'installateur et ses fichiers
Portable Executable doivent porter une signature de code reconnue par Microsoft.
La signature RSA du manifeste de mise à jour Mayele ne remplace pas Authenticode.

Un fichier signé aura des octets différents : publier une nouvelle version et
une nouvelle URL, avec ses empreintes et son manifeste, plutôt que modifier
l'installateur 0.11.1 déjà publié.

## Maintenir la distribution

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

Le dépôt source reste privé. La branche `main`, ses documents et le canal de
mise à jour restent indépendants de la branche `store`. Les téléchargements GitHub
Releases continuent à fonctionner pour le site et les mises à jour de l'application.

Ne pas remplacer le fichier associé à une URL soumise au Store. Conserver cette
adresse tant qu'elle est référencée par le Store ; la suppression automatique des
anciennes releases ne gère pas la branche `store`. Pour une version suivante,
préparer et vérifier sa nouvelle URL, mettre à jour Partner Center, puis examiner
le retrait de l'ancien package après son remplacement dans le Store.

Références Microsoft : [packages EXE/MSI](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msi/upload-app-packages)
et [exigences des packages](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msi/app-package-requirements).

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
