Welcome to the SB.AugmentedReality wiki!

# Installation

 - Installer [Unity Hub](https://unity3d.com/fr/get-unity/download)
 - Via Unity Hub installer 2019.1.8f1 (j'ai essayé avec la dernière version qui n'est pas encore stable et il y a des problèmes de build android)
 - Créer un nouveau projet Unity
 - Installer Vuforia grâce au Package Manager (disponible dans l'onglet Window de Unity)
 - Aller sur le [gestionnaire de licence de Vuforia](https://developer.vuforia.com/vui/develop/licenses)
 - Se créer un compte si ce n'est pas déjà fait et générer une clé de licence
 - Copier/Coller la clé dans Window > Vuforia Configuration > App Licence Key

# Première utilisation

 - Choisir ses images target (ils doivent être nets et assez contrastés)
 - Les uploader sur la [plateforme de Vuforia](https://developer.vuforia.com/vui/develop/databases) (il faut auparavant créer une Database)
 - Vérifier qu'ils ont bien tous 4 ou 5 étoiles (en dessous ça a du mal)
 - Télécharger la base de données via Dowload Database(All) > Unity Editor
 - Importer la base de données sur Unity avec Assets > Import Package > Custom Package
 - Dans Unity créer une Caméra AR : GameObject > Vuforia Engine > AR Camera
 - Ajouter à la scène une image target : GameObject > Vuforia Engine > Image
 - Ensuite il suffit d'ajouter des objets importés en temps qu'enfant de l'image target pour que ceux-ci apparaissent au moment où l'image est repérée

# Autres projets
