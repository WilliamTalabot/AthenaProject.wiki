# Welcome to the AthenaProject wiki!

## Ubuntu:

Dans le terminal:
- Se déplacer à la racine du disque: $ cd /
- Voire le contenu d'un dossier: $ ls
- Voir le contenu d'un dossier avec les droits : $ ll
- Effacer un fichier: $ rm /cheminDuFichier
- Créer un dossier: $ mkdir nomDuDossier
- Renommer un fichier: $ mv /home/user/MonFichier /home/user/NouveauNomDuFichier 
- Se déplacer dans les dossier: $ cd nomDuDossier/nomDuDossierSuivant/
- Installer: $ sudo apt-get install ceQuiEstàInstaller 
- Copier un fichier: aller dans le dossier où se trouve le fichier puis: $ sudo cp nomDuFichier nomDuFichier.bck
- Permettre la lecture à apache du projet: $ sudo chown -R talabot:www-data NomDuProjet
- Editer un fichier: aller dans le dossier où se trouve le fichier puis : $ sudo vi nomDuFichier
- Redémarrer un service: $ sudo service nomDuService restart
- Créer un fichier: se placer dans le dossier où le fichier doit être créé puis : $ touch nomDuFichier 


 


## ProjetAthena:


## BackOffice:


## Github:
 
- Url https://github.com/WilliamTalabot/AthenaProject.git

- Configurer git localement: 


$ git config --global github.user YOUR_USERNAME

$ git config --global user.email YOUR_EMAIL

 
Pour récupérer le code source de github :

 
- Aller dans un dossier puis saisir: 

$ git clone https://github.com/WilliamTalabot/AthenaProject.git

 
- Puis ajouter des fichiers dans le dossier, et pour commiter
:
 
$ git add --all

$ git commit –m « Ton message »

$ git push origin --all


