Cette page regroupe les informations sur l'organisation générale du projet sur Unity.

Nous Travaillons donc sur la version : Unity 6 (6000.0.34f1)

L'organisation des dossiers suivra les recommendations unity et se fera comme ceci:

- Assets
  - Art
    - Materials
    - Meshes
    - Textures
    - UI
  - Audio
    - Ambiance
    - SFX
  - Prefabs
  - Resources
    - Fonts
  - Scene
    - Dev
  - Code
    - Scripts
    - Shaders
  - Settings
  
Quelques conseils et méthodes à suivre pour réduire au maximum les risques de conflict:

- ## Les branches
  - Lorsque vous clonerez votre projet, créez une branche pour le prototypage (si besoins) et une branche de développement/production.
  Les branches doivent être nommées, en minuscules, comme suit : **prototype-prénom** et **prod-prénom**. 
  N'hésitez pas à demander à un dev. de vous refaire un petit rappel de Fork si besoins ou avant de faire des bêtises.

- ## Les dossiers 
  - Respectez la structure des dossiers en place pour toutes les assets ou posez la question à Christopher en cas de doutes.

- ## La nomenclature
  - Utilisez autant que possible la convention de nomenclature **Unreal** pour vos assets.
    Si vous souhaitez ajouter et commit des assets de _"tests"_, considérez-là comme une assets _réelle_. 
    Trouvez le dossier correspondant, mais rajoutez le suffixe **_TEST-prénom** pour la reconnaître, par exemple : **T_Robot_BC_TEST-charlie** ou **M_Room_TEST-charlie**
  - Quelques assets sont sans conventions sur Unity, on vous propose donc cette petite liste :
    - Prefab : **P_**
    - Animation Clip : **A_**
    - Animation Controller : **AC_**
    - Particles Effects ou Visual Effects : **VFX_**
    - Shaders : **SL_**
    - Sound Clips : **SC_**
    - Audio Mixers : **Mix_**
    - Sprites (UI et autres) : **SPR_**
    - Font asset : **Font_**

- ## Les scènes
  - Les scènes sont les seules assets qui ne sont pas nommées de la même façon : les scènes de productions auront un nom unique, sans affixes.
Un sous-dossiers _**Dev**_ acceuillera toutes scènes prototypes ou qui servent de tests. Ces scènes de _"test"_ doivent rester dans ce sous-dossier et être nommées comme suit :
**dev-nomDeLaScène-prénom**.

- ## Les prefabs
  - Si vous avez besoins de modifier un prefab mais que vous n'êtes pas sûr si quelqu'un travaille dessus où l'a déjà modifié,
choisissez la prudence et faites une copie du prefab en rajoutant le suffixe **__CopyPrénom_** comme dans l'exemple suivant : **P_Player_CopyCharlie**.

- ## Les commit / push
  - Pensez à commit régulièrement votre travail avec nom et une description claire de commit, pour faciliter le travail de gestion de branche.

