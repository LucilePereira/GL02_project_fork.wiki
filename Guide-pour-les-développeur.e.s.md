**Manière dont le code est organisé :**

Le script principal est _main.js_ il récupère toutes les fonctions situés dans le fichier libs. Chaque script dans libs permet de faire une action du menu du *main.js* : 

* *createExamFile.js* : correspond à la commande 1; Créer un examen
* *searchAddQuestion.js* : correspond à commande 2; Rechercher, visualiser une question et l'ajouter à un examen
* *createCVar.js* : correspond à la commande 3; Générer un fichier d'identification d'un enseignant
* *qualiteExam.js* : correspond à la commande 4; Vérifier la qualité d'une fichier d'examen
* *simulTest.js* : correspond à la commande 5; Simuler un test et afficher le bilan
* *analyzeExam.js* : correspond à la commande 6; Analyser les données des examens
* *visualizeProfil.js* : correspond à la commande 7; Composer et visualiser le profil d'un examen
* *compareProfil.js* : correspond à la commande 8; Comparer un profil d'examen à l'un de ceux de la banque de question

Le fichier *askAndOpen.js* permet de récupérer les données des utilisateur.e.s



**Pistes d'évolution à moyen terme :**

* Créer un parser pour plus de précision
* Avoir plus de messages d'erreur, plus précis, lors de l'utilisation du logiciel
* Pouvoir supprimer des caractères et qu'ils soient pris en compte dans l'input
* Permettre d'exporter un fichier d'examen en pdf ou un autre format


