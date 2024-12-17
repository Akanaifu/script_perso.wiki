## 1. Spécifique
* **Objectif**: Le programme gère des fichiers CSV représentant les stocks d'un magasin. Il permet d'afficher le solde du magasin, les catégories des produits, de trier sur les colonnes les produits et de générer un tableau récapitulatif des stocks du magasin

* **Fonctionnalités**: 

   * _Affichage du solde du magasin_ : Calculer et afficher le solde total (quantité * prix) du magasin.

   * _Affichage des catégories de produits_ : Lister toutes les catégories présentes dans le fichier CSV.

   * _Récapitulatif par catégorie_ : Générer et afficher un récapitulatif des stocks par catégorie, indiquant la quantité totale de produits et leur valeur totale.

   * _Tri des produits_ : Trier les produits par une colonne spécifique (comme la quantité ou le prix unitaire) dans l'ordre croissant ou décroissant.

   * _Filtrage des produits_ : Afficher les produits dont le prix unitaire est dans un certain intervalle, et optionnellement filtrer par catégorie.
   
    * _Affichage des produits sans en-tête_ : Lire et retourner les lignes du fichier CSV sans l'en-tête.

## 2. Mesurable

* Objectif : Il faut pouvoir vérifier et mesurer les résultats des méthodes de la classe

* Critères mesurables : 

    * Le montant que possède le magasin en produit doit être affiché en euro (€), avec les centimes d'affichés.

    * Le récapitulatif, affiche les catégories de produits de chaque du magasin avec la somme de ces derniers, en euro avec deux chiffres après la virgule.

    * Il faut pouvoir voir que les produits ont été triés par ordre croissant ou décroissant selon un nom de colonne spécifique 

    * Il faut pouvoir afficher des produits selon leur prix et/ou leur catégorie

## 3. Atteignable

* Objectif : Il faut pouvoir réaliser ce programme en utilisant des méthodes et fonctions de bases en python ainsi que des packages faciles de compréhensions

* Approche : 
    * La bibliothèque `csv` permet de lire et écrire dans les fichiers CSV

    * La bibliothèque `tabulate` permet un affichage sous forme de tableau simple 

    * Les structures de bases comme les dictionnaires et listes sont utilisées afin de manipuler les données des fichiers CSV

    * Gestion des erreurs de manipulation de fichier ou de données incorrectes afin d'éviter afin d'éviter que le programme s'arrête 

## 4. Réaliste 

* Objectif : Le programme doit savoir réaliser les tâches pour lesquels il a été crée. Il ne pas en faire trop ou répondre à des besoins qui ne concernent pas sa fonction première

* Exemples : 
    * Le programme doit fonctionner avec un fichier CSV contenant des données de stock, sans nécessiter de structures de données complexes ou d'algorithmes trop sophistiqués.
    
    * Les erreurs de conversion de données (par exemple, des valeurs manquantes ou incorrectes) doivent être gérées de manière robuste.

    * L'utilisateur doit pouvoir interagir facilement avec le programme, que ce soit pour afficher des informations, trier des produits ou générer des récapitulatifs. La navigation entre les différents doit être simple mais compréhensible

    * Les opérations doivent être rapides même pour des fichiers CSV relativement grands 

## 5. Temporel

* Objectif : Même si le fichier analysé contient plusieurs centaines ou plus de lignes de données, il doit pouvoir effectué les différents actions implémentées dans un délai le plus court possible

* Temps d'exécution : Les opérations comme le tri des produits, l'affichage du solde ou la génération du récapitulatif doivent être exécutées en quelques secondes, même pour des fichiers d'une taille raisonnable

