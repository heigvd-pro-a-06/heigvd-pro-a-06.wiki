*** 
#Code de Style pour la programmation Java
***

Ce document a pour but de montrer les règles communement adoptées par la communauté de devellopeurs java destinée à simplifier la relecture du code source

##Les identificateurs

1.	les identificateurs Java doivent commencer par une lettre minuscule ou un caractère souligné (_).
2.	Ils peuvent ensuite contenir n'importe quelle combinaison des caractères suivants :

-	lettre minuscule

-	lettre majuscule
	
-	chiffre
		
-	caractère souligné

##Les classes et interfaces
Tout nom de classe ou d'interface doit commencer par une Majuscule suivie de minuscules. Si ce nom est constitué de plusieurs mots, on utilisera une majuscule pour chaque nouveau mot. L'usage du caractère tiret bas est proscrit car fatiguant la vision. 

Exemple: `CreerUtilisateur`, `Discussion` , `PoursuiteCible`

##Membres
A l'exception notable des constantes, le nom d'un attribut d'instance commence toujours par une minuscule.A l'instar des noms de classes ou d'interfaces, on utilise exclusivement des combinaisons de minuscules.

###attributs d'instance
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
###bloc if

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



###Block switch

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