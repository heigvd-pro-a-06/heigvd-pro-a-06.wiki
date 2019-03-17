# UML 

## introduction

## A qui s'adresse ce document

<p style='text-align: justify;'>Ce document s'adresse au collaborateur du projet, il permet d'expliquer brièvement les choix d'implémentation du projet. Ce document peut subir des changements au fur et à mesure de l'avancement du projet.</p>

## Diagramme 

![Alexandre.Gabrielli](Diagrame_UML.PNG)

## Vote

<p style='text-align: justify;'>Nous avons choisi que lorsqu'un utilisateur vote une relation est créer entre lui(User) et le message pour lequel il a voté. Un boolean "up" sera stoquer, s'il est true alors cela voudrait dire que le vote est positif sinon la valeur sera a false. 
Cella nous permet de savoir si un utilisateur a déjà voter pour un message et ce qu'il a voter afin qu'il ne puisse pas voter plusieurs fois et qu'il puisse changer son vote. </p>

## Discution

<p style='text-align: justify;'>Nous avons choisi qu'une discussion possèdera un seul et uniquement message (que nous appellerons message "root"), tout les messages du fils de discussion seront soit des réponses à ce message "root" soit des réponses a des réponses (il n'y a pour l'instant pas de limite à la cascade de réponse).</p>