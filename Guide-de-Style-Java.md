*** 
# Code de Style pour la programmation Java
***

Ce document a pour but de montrer les règles communement adoptées par la communauté de devellopeurs java destinée à simplifier la relecture du code source.

## Les identificateurs

1.	les identificateurs Java doivent commencer par une lettre minuscule ou un caractère souligné (_).
2.	Ils peuvent ensuite contenir n'importe quelle combinaison des caractères suivants :

-	lettre minuscule

-	lettre majuscule
	
-	chiffre
		
-	caractère souligné

## Les classes et interfaces
Tout nom de classe ou d'interface doit commencer par une Majuscule suivie de minuscules. Si ce nom est constitué de plusieurs mots, on utilisera une majuscule pour chaque nouveau mot. L'usage du caractère tiret bas est proscrit car fatiguant la vision. 

Exemple: `CreerUtilisateur`, `Discussion` , `PoursuiteCible`

## Membres

A l'exception notable des constantes, le nom d'un attribut d'instance commence toujours par une minuscule.A l'instar des noms de classes ou d'interfaces, on utilise exclusivement des combinaisons de minuscules.

### attributs d'instance

`int identifiant;`

`Discussion discutionDeBase;` 

`java.awt.Color couleur;`

### Methode d'instance

`Discusion getDiscussion();`
`void changerUser(Utilisateur nouvelUtilisateur);`

### Les constantes
l'identificateur d'une constante est toujours totalement en MAJUSCULES. Exemple:
`public static final int    NOMBRE_MAXIMAL_AUTORISE=10;`

`public static final double SEUIL_CORRELATION=0.7;`

##Positionnement du code et indentation

En règle général, il est toujours recommandé de placer une accolade sur une ligne isolée. La taille la plus courante d'indentation étant de 2 colonnes.

### bloc if

	if (condition)
	instruction simple;
	
	***********************
	if (condition)
	{
 		bloc d'instructions;
	}
	
	************************
	if (condition1)
	{
 	 	bloc d'instructions;
	}
	else
	{
 		bloc d'instructions;
	}
	
	************************
	if (condition1)
	{
  		bloc d'instructions;
	}
	else if (condition2)
	{
 		bloc d'instructions;
	}
	else
	{
 		bloc d'instructions;
	}



### Block switch

	switch (discriminant)
	{
  		case cas1:
    		instruction1;
   			instruction2;
    		break;
  		case cas2:
 		case cas3:
    		instructions;
   			 break;
  		default:
    		instruction;
	}
	
### Boucles

La disposition des boucles obéit aux mêmes règles que celles des instructions conditionnelles.

	while (condition)
  		instruction simple;
  	**************************
	while (condition)
	{
  		instructions;
	}

### Boucles do While
Dans ce cas, et afin d'éviter des confusions, il est préconisé de placer le while directement à la suite de l'accolade fermante si vous utilisez un bloc d'instructions.

	do
	{
  	  instructions;
	} while (condition);
	
### Boucle for
le placement des trois sous parties de l'entête se font sur la même ligne

	for (initialisation ; test ; mise a jour)
  	{
  		instructions;
  	}
  	
## Présentation des classes
### Géneral
De manière générale, on commence par les déclarations publiques avant les parties plus privées de la classe de manière à donner la priorité de lecture aux informations qui sont disponibles aux clients de la classe.

De même, il faut éviter de définir plusieurs classes dans le même fichier source. La notion de package est faite pour cela.

Au début de chaque classe, veillez à insérer un cartouche expliquant le but de la classe, ainsi que ses éventuelles classes imbriquées. L'utilisation de commentaires commençant par /** permet de générer automatiquement la documentation à l'aide de l'utilitaire javadoc.

### Declaration des attributs ou des variables locales
On ne met qu'un seul attribut (respectivement, une seule variable) par ligne de déclaration. Cela simplifie considérablement la lecture, surtout s'il y a des initialisations ! En outre, on veillera à aligner les noms des identificateurs. 

### Definition des méthodes
Une méthode se présente à la manière d'un bloc de code précédé d'un entête, lequel est composé des éléments suivants :

-	Type de retour
-	Identificateur de la méthode
-	Liste des paramètres

Il y a plusieurs méthodes de présentation de cet entête.il est préfèrable de le laisser sur la même ligne que l'identificateur accompagné du premier paramètre. Les autres paramètres étant alignés verticalement avec le premier. Ce qui nous donne :


	type_de_retour 	identificateur(type_premier_parametre   identificateur1,
                              
                        		   type_second_parametre    identificateur2,
                                  ...)
	{
  		Declarations locales 
  		Code
	}
	
Au début de chaque méthode, il est fortement recommandé de placer un commentaire expliquant le rôle de la méthode ainsi que la signification de chacun des paramètres.Ce commentaire pourra être utilisé par l'utilitaire javadoc lors de la création de la documentation 