# Résume Traduxio P17

### Introduction 

> [Traduxio](http://traduxio.hypertopic.org) est une plate-forme collective pour la traduction des oeuvres. Dans le cadre de l'UV IF05, nous travaillons pour participer et nous contribuer dans son évolution. Pour faciliter la gestions des traductions et la gestion des droits, nous concentrons sur la partie concernant la gestion des comptes pour l'utilisateur.   

## Entretien avec la partie prenante

Pour connaître les besoins de l'utilisateur, nous avons pris un rendez-vous avec Monsieur Guillaume JEANMAIRE, enseignant français en Corée du sud, avant de commencer améliorer cet site. Pendant la vidéo-conférence, nous avons posé des questions pour connaître l'expérience de Monsieur JEANMAIRE et aussi de ses élèves sur la fréquence d'utiliser Traduxio, les avantage de Traduxio, les problèmes qu'ils ont rencontré et leur conseil pour augmenter la satisfaction de l'utilisateur. Voici sont les spécifications que nous pensons à améliorer:

* Création du compte pour donner l'accès personnel
* Gestion des droits du compte
* Afficher le contenu selon le choix de language
* Classer les oeuvres par leur language 
* Imprimer les traductions
* Historique des corrections

## User Story

Après la vidéo conférence avec Monsieur JEANMAIRE, nous avons décidé de nous concentrer sur le cas d'usage [Enseignant/Elève](https://github.com/Hypertopic/TraduXio/issues/114). Un enseignant souhaite utiliser le site TraduXio pour faciliter l'assimilation des langues en proposant les traductions à ses élèves. Ils font les traductions individuellement ou collectivement et ils peuvent partager ses versions avec les autres en respectant les droits de l'oeuvre original et de l'auteur. 

## Priorisation des spécifications

Pour bien continuer notre projet, nous avons listé et classifié les fonctionnalités à développer dans l'espace KANBAN [KANBAN-TraduXio-IF05-P17](https://github.com/Hypertopic/TraduXio/projects/1). Pour nous, les fonctionnalités pour créer un compte, se connecter dans son compte et partager ou reserver ses oeuvres sont les trois plus importantes pour l'instant.  Quand un professeur ou un étudiant a un compte personnel, il/elle pourra posséder une espace particulière où stocke son historique des traductions et ses propres oeuvres. Et de plus, c'est lui qui décide de rendre une oeuvre publique ou pas et de partager une oeuvre avec autres participants ou pas. 

## Scénarios "Gestion des droits"

Après la priorisation des spécifications, nous avons commencé par écrire les scénarios dans le dossier "Features". Nous avons écrit les scénarios au format "étant donnée ... quand ... alors ...". Il y a quatre scénarios:

* [Authentification](https://github.com/Hypertopic/TraduXio/blob/master/features/authentification.feature)
* [Inscription](https://github.com/Hypertopic/TraduXio/blob/master/features/inscription.feature)
* [Créer une version](https://github.com/Hypertopic/TraduXio/blob/master/features/creerUneVersion.feature)
* [Partager une version](https://github.com/Hypertopic/TraduXio/blob/master/features/partagerUneVersion.feature)

Grâce au Cucumber et Cabybara, nous avons testé ces scénarios et ajouté les opérations nécessaires pour compléter les processus en utilisant la grammaire de Ruby. 

## Maquettes


## Réalisation 
## Conclusion