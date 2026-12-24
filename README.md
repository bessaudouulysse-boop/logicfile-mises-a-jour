# LogicFile : mises à jour

LogicFile lit ce dépôt pour savoir si une nouvelle version existe. Chaque version est signée, et LogicFile refuse tout fichier modifié.

Dernière version : [LogicFile 0.8.1 pour Windows](https://raw.githubusercontent.com/bessaudouulysse-boop/logicfile-mises-a-jour/main/LogicFile_0.8.1_x64-setup.exe)

- « Connecter » a un assistant : dépose un fichier ou un dossier, il va au bon endroit, et LogicFile te dit pourquoi et vérifie ses liens.
- Il comprend le contexte : fichiers du même nom, nom des dossiers (« slime » va dans « ennemis »), type, durée d'un son, taille d'une image, scène qui attend un fichier.
- Rangement par type puis par nom : plusieurs fichiers « heros » se retrouvent dans « images/heros ».
- Il hésite entre deux dossiers ? Il demande une fois. Tu le corriges avec « Ailleurs… » ou en déplaçant le fichier ? Il s'en souvient.
- Il te prévient si un fichier a besoin d'un autre qui manque dans le projet.
- Dans un dossier ordinaire, « Photos » ou « Musique » déjà là sont utilisés, sans créer « Images » ou « Audio » à côté.
- Corrigé : un nouveau dossier « images » posé dans un projet devenait « images/images ».
- Annuler un seul fichier d'un rangement remet aussi les liens des scènes vers lui, et les autres fichiers ne bougent pas.
