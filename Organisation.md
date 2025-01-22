Cette page regroupe les informations sur l'organisation générale du projet sur Unity.

Nous travaillons donc sur la version : <h3>Unity 6 (6000.0.34f1)</h3>

## Structure du projet :

L'organisation des dossiers suivra les recommandations Unity et se fera comme suit.
Respectez la structure des dossiers en place pour toutes les assets ou posez la question à Christopher en cas de doutes.
```
Assets
  +- Art
  |   +-- Materials
  |   +-- Meshes
  |   +-- Textures
  |   +-- UI
  +- Audio
  |   +-- Ambiance
  |   +-- SFX
  +- Plugins
  |   +-- Packages
  +- Prefabs
  +- Resources
  |   +-- Fonts
  +- Scene
  |   +-- Dev
  +- Code
  |   +-- Scripts
  |   +-- Shaders
  +- Settings
```
Quelques conseils et méthodes à suivre pour réduire au maximum les risques de conflits :

## Les branches
  - Lorsque vous clonerez votre projet, créez une branche pour le prototypage (si besoins) et une branche de développement/production.
  Les branches doivent être nommées, en minuscules, comme suit : `prototype-prénom` et `prod-prénom`. 
  N'hésitez pas à demander à un dev. de vous refaire un petit rappel de Fork si besoins ou avant de faire des bêtises.
 
## Conflits
  - Il est prévu que certains fichiers entrent en conflits entre nos différentes versions. Fichier de paramètre, prefab, package... beaucoup de choses se mettent à jour en interne et se sauvegarde en même que votre scène. Cela va générer des conflits.
Sur le moindre conflits, préférez **toujours** demander à un dev de les inspecter pour qu'il regarde si ils sont bénin ou "critiques" et qu'il fassent le nécessaire pour préserver le travail de chacun.

## La nomenclature
  - Utilisez autant que possible la convention de nomenclature **Unreal** pour vos assets.
    Si vous souhaitez ajouter et commit des assets de _"tests"_, considérez-là comme une assets _réelle_. 
    Trouvez le dossier correspondant, mais rajoutez le suffixe `_TEST-prénom` pour la reconnaître, par exemple : `T_Robot_BC_TEST-charlie` ou `M_Room_TEST-charlie`.
  - Quelques assets sont sans conventions sur Unity, on vous propose donc cette petite liste :
    - Prefab : `P_`
    - Animation Clip : `A_`
    - Animation Controller : `AC_`
    - Particles Effects ou Visual Effects : `VFX_`
    - Shaders : `SL_`
    - Sound Clips : `SC_`
    - Audio Mixers : `Mix_`
    - Sprites (UI et autres) : `SPR_`
    - Font asset : `Font_`
    - Render pipeline settings : `RP_` (+ `_Asset` ou `_Renderer`)
    - Lighting settings : `Light_` ou `Lightmapper_` (+ `_Settings`)

## Les scènes
  - Les scènes sont les seules assets qui ne sont pas nommées de la même façon : les scènes de productions auront un nom unique, sans affixes.
Un sous-dossiers _**Dev**_ acceuillera toutes scènes prototypes ou qui servent de tests. Ces scènes de _"test"_ doivent rester dans ce sous-dossier et être nommées comme suit : `dev-nomDeLaScène-prénom`.

## Les prefabs
  - Si vous avez besoins de modifier un prefab mais que vous n'êtes pas sûr si quelqu'un travaille dessus où l'a déjà modifié,
choisissez la prudence et faites une copie du prefab en rajoutant le suffixe `__CopyPrénom_` comme dans l'exemple suivant : `P_Player_CopyCharlie`.

## Plugins
  - Plugins est un dossier dédié aux assets externes, packages de systèmes (TextMeshPro, DOTween). Pour garder une hiérarchie propres, un sous-dossier "Packages" est réservé aux packages de tests qui provient d'autres projets. Pour pouvoir réimporter facilement les packages, vous devez ajouter et commit les fichiers `.unitypackage` dans le projet.

Avant d'importer un package, créez un dossier du même nom que le package, comme dans l'exemple ci-dessous :
```
// Dans le projet
Plugins
+ Packages
| - monPackage.unitypackage
| + MonPackage/ (dossier)
| | -- ... (assets du packages)
```
Ensuite, ajoutez ce dossier dans le `.gitignore`. Dans les premières lignes, chercher la mention `## Ajouter les dossiers des Packages ici ##` et à la suite, rajouter le nom du dossier à exclure, comme dans cet exemple : 

```
// Dans le .gitignore
...

## Ajouter les dossiers des Packages ici ##
/Plugins/Packages/MonPackage/
```

## Les commit / push
  - Pensez à commit régulièrement votre travail avec nom et une description claire de commit, pour faciliter le travail de gestion de branche.