# Installer et mettre à jour Mayele Studio

Mayele Studio est gratuit à utiliser. Il s'agit d'un logiciel propriétaire :
le fichier **LICENCE-UTILISATION.txt** précise les droits accordés.
Le téléchargement officiel est autorisé ; la redistribution du logiciel nécessite
une autorisation écrite. Vous pouvez partager le lien officiel.

## Télécharger la version actuelle

Ouvrez les [téléchargements officiels](https://github.com/Daniel-Niya/mayele-studio-releases/releases).
Ce dépôt ne présente que la dernière distribution actuelle. Vous pouvez télécharger :

- **Mayele-Studio-x.y.z-Windows-x64.zip** : le Setup, son empreinte, ce guide,
  la licence et la notice regroupés dans une archive. Faites un clic droit sur le
  ZIP, choisissez **Extraire tout**, puis ouvrez le Setup `.exe` dans le dossier extrait.
- **Mayele-Studio-x.y.z-Setup-win-x64.exe** : le Setup seul, également utilisé par
  le mécanisme de mise à jour. Ici, x.y.z désigne la version.

Chaque téléchargement dispose d'un fichier `.sha256` pour vérifier son empreinte.
L’archive ZIP est sans mot de passe ; son contenu reste soumis aux contrôles de
sécurité du navigateur et de Windows.

Le code source de l'application n'est pas publié dans ce dépôt. Les archives
automatiques « Source code » proposées par GitHub correspondent uniquement aux
documents et informations du canal de distribution.

## Première installation

### Linux : Debian, Ubuntu, Linux Mint et Fedora

La release propose aussi un paquet `.deb` pour Debian 12+, Ubuntu 24.04+ et
Linux Mint 22+, et un paquet `.rpm` pour Fedora. Dans le dossier du téléchargement :

```sh
# Debian / Ubuntu / Linux Mint
sudo apt install ./Mayele-Studio-x.y.z-linux-all.deb
# Fedora
sudo dnf install ./Mayele-Studio-x.y.z-linux-noarch.rpm
```

Remplacez `x.y.z` par la version téléchargée. Java et les polices sont installés
par APT ou DNF si nécessaire : une connexion peut être requise. Lancez ensuite
**Mayele Studio** dans le menu des applications, puis choisissez votre langue.
Les mises à jour Linux s'effectuent en installant le nouveau paquet ; le programme
ne lance pas le Setup Windows. Pour désinstaller : `sudo apt remove mayele-studio`
ou `sudo dnf remove mayele-studio`. Vos projets personnels sont conservés.

### Windows

1. Utilisez **Windows 10 ou 11 en 64 bits**. Java est inclus dans le Setup :
   aucun JDK ni installation séparée de Java n'est nécessaire.
2. Si vous avez choisi le ZIP, extrayez toute l'archive. Ouvrez ensuite le Setup
   `.exe` téléchargé depuis la page officielle ou présent dans le dossier extrait.
3. Lisez puis acceptez la licence si vous souhaitez poursuivre.
4. Choisissez le dossier d'installation et, si vous le souhaitez, un raccourci bureau.
5. Terminez l'installation, puis ouvrez Mayele Studio depuis le menu Démarrer,
   le raccourci ou la dernière page du Setup.

L'installation s'effectue pour l'utilisateur courant. Le dossier proposé est
`%LOCALAPPDATA%\Programs\Mayele Studio`.

L'installateur ne possède pas de signature d'éditeur Windows Authenticode.
Le canal de mise à jour de l'application vérifie séparément la signature des
informations de version et l'empreinte de l'installateur. Si Windows ou un logiciel
de sécurité bloque l'exécution, vérifiez l'origine du fichier et suivez la procédure
autorisée par votre environnement ; Mayele ne désactive aucune protection.

## Commencer à modéliser

- Dans **Méthodes**, choisissez **Processus unifié** et suivez **Par où commencer ?**.
  **Commencer cette tâche** ouvre le diagramme conseillé avec des consignes repliables.
- **Ctrl+clic**, **Maj+clic** ou un rectangle dans une zone libre sélectionne plusieurs
  objets. **Clic droit → Supprimer** agit sur la sélection ; **Ctrl+Z** annule.
- L'outil **Texte libre** (T) place un texte. Le **double-clic sur un texte modifiable**
  ouvre sa saisie : **Entrée** applique, **Maj+Entrée** ajoute une ligne, **Échap** annule.
- **Édition → Insérer une image…** (**Ctrl+I**) ajoute un PNG, JPEG, GIF ou BMP, par
  exemple une image de robot. Elle est intégrée au projet et reste disponible sans
  le fichier source. La palette et le clic droit proposent aussi cet outil.
- Déplacez et redimensionnez les images comme les figures. Leur légende est
  modifiable par double-clic ; les propriétés proposent **Remplacer l'image…**.

Les projets des versions précédentes restent lisibles. Un projet contenant des
textes libres ou des images est enregistré en **.mayele v5**, qui nécessite
**Mayele Studio 0.9.0** ou une version ultérieure.

## Mettre à jour depuis le logiciel

1. Ouvrez **Aide → Rechercher des mises à jour**.
2. Consultez la version proposée, puis cliquez sur **Télécharger** si elle est plus récente.
3. Attendez la fin du téléchargement et de sa vérification. Le travail dans les
   diagrammes reste possible pendant cette opération.
4. Cliquez sur **Installer la mise à jour**. Les projets modifiés doivent être enregistrés.
   Vous pouvez annuler : l'application et les projets restent ouverts.
5. Après vérification, Mayele ferme sa fenêtre et ouvre l'installateur. Suivez ses
   étapes puis rouvrez le logiciel. L'installateur attend la fin de l'ancienne
   instance avant de remplacer ses fichiers ; il n'arrête aucun programme de force.

L'option **Rechercher les mises à jour au démarrage** est désactivable dans cette
fenêtre. Une vérification automatique réussie n'est répétée qu'après 24 heures ;
la recherche manuelle reste possible à tout moment. Aucun téléchargement ni
lancement d'installateur ne se fait automatiquement.

## Si votre ancienne version n'a pas encore ce menu

Enregistrez et fermez vos projets, téléchargez le Setup actuel sur le dépôt officiel,
puis lancez-le pour mettre l'application à niveau. Le mécanisme intégré sera
disponible dans la nouvelle version installée.

## Projets, paramètres et fichiers personnels

Conservez vos projets `.mayele` dans un dossier personnel, par exemple Documents.
Une mise à jour conserve les projets, paramètres et déclarations de soutien locaux.
Les projets enregistrés peuvent ensuite être rouverts par **Fichier → Ouvrir**.
Les anciens formats v1, v2 et v3 restent lisibles ; les enregistrements récents
utilisent le format v4, qui nécessite Mayele Studio 0.7.0 ou une version ultérieure.

Le cache de téléchargement est dans `%LOCALAPPDATA%\MayeleStudio\Updates`.
Il peut être supprimé lorsque le logiciel et l'installateur sont fermés : un prochain
téléchargement sera alors nécessaire. Les projets sont dans d'autres dossiers.

## Hors connexion ou en cas d'échec

L'application reste utilisable sans Internet. Réessayez la recherche plus tard
ou ouvrez les téléchargements officiels depuis la fenêtre de mise à jour.
Un fichier incomplet, altéré ou non authentifié n'est pas lancé. Si l'enregistrement
d'un projet échoue, corrigez ce problème avant d'installer une mise à jour.

## Désinstaller

Utilisez **Paramètres Windows → Applications → Mayele Studio → Désinstaller**,
ou le raccourci de désinstallation du menu Démarrer. Les fichiers personnels
ajoutés au dossier d'installation et les données du profil sont préservés.
Conservez vos sauvegardes de projets avant toute opération de maintenance.

## Documentation et contact

Le guide UML/SysML, le Processus unifié et la démarche agile sont disponibles hors
connexion dans le logiciel. **METHODES.html**, **LICENCE-UTILISATION.txt** et ce guide
sont également livrés dans le dossier d'installation.

Contact : **supportmayelefintech@gmail.com**.

**Concepteur et développeur : Niya Bwenge Daniel**<br>
**Formation :** Génie Logiciel<br>
**Établissement :** Université Révérend KIM (URKIM), site de Lingwala<br>
**Nationalité :** Congolaise
