# UML 

## introduction

## À qui s'adresse ce document

<div class=text-justify>Ce document s'adresse aux collaborateurs du projet, il permet d'expliquer brièvement les choix d'implémentation du projet. Ce document peut subir des changements au fur et à mesure de l'avancement du projet.</div>

## Diagramme 

![Alexandre.Gabrielli](Diagrame_UML.PNG)

## Vote

<div class=text-justify>Nous avons choisi que lorsqu'un utilisateur vote une relation soit créée entre lui (User) et le message pour lequel il a voté. Un booléen "up" sera stocké, s'il est true alors cela voudrait dire que le vote est positif sinon la valeur sera à false. 
Cela nous permet de savoir si un utilisateur a déjà voté pour un message, ainsi que ce qu'il a voté. Afin qu'il ne puisse pas voter plusieurs fois et qu'il puisse changer son vote. </div>

## Discussion

<div class=text-justify>Nous avons choisi qu'une discussion possède un seul et unique message racine (premier message de la discussion). Tous les messages du fil de discussion seront soit des réponses à ce message racine, soit des réponses à des réponses (il n'y a pour l'instant pas de limites à la cascade de réponses).</div>