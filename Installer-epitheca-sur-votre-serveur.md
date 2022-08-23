# Comment implanter la base de données naturalistes epitheca ?
## De quoi avez-vous besoin ?
* une base de données Mysql ou équivalent
* un serveur apache ou équivalent capable de développer du PHP 7 ou supérieur  
## Installer la base de données  
Le fichier epitheca_db.sql contient toutes les tables nécessaires. Il ne contient par contre qu'un seul taxon. Il est nécessaire de créer votre utilisateur. Dans la table **observateurs** ajouter un utilisateur en cryptant votre mot de passe via MD5.
## Installer les fichiers php    
Il suffit ensuite de copier les fichiers et dossiers dans votre répertoire de travail. De personnaliser Util.php et Constantes.php avec vos propres codes.



