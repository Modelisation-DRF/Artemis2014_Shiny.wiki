![Logo Artémis](https://github.com/user-attachments/assets/bbf13803-d102-4efe-8c7b-c66c49b4d9e6)

# **Aide application R du simulateur Artémis 2014**
Le simulateur Artémis-2014 est un simulateur de croissance à l’échelle de l’arbre indépendant des distances. Il est adapté à la simulation de l’évolution des peuplements de la majorité des types de forêts du Québec. Il simule l’évolution des caractéristiques dendrométriques des arbres de plus de 9,0 cm. Il nécessite des données d’initialisation qui sont généralement contenus dans les inventaires dendrométriques usuels effectués au Québec. Il se base sur 3 modules de croissance (mortalité, accroissement en diamètre et recrutement d’arbres marchands) et différents modules statique (estimation de la hauteur, tarif de cubage, billonnage). L’application R en plus d’intégrer la version de base du simulateur, inclue des fonctions d’accroissement et de mortalités sensibles au climat qui peuvent être activées par l’utilisateur. Lors de l’utilisation des fonctions d’accroissement et de mortalité sensibles au climat, l’utilisateur doit fournir des projections climatiques ou utiliser le module de génération de prévisions climatiques intégré à cette version du simulateur.
Pour plus d’informations :
> Power, H. 2016. Comparaison des biais et de la précision des estimations des modèles Artémis-2009 et Artémis-2014 pour la surface terrière totale des peuplements forestiers avec et sans coupe partielle, sur une période de 40 ans. Gouvernement du Québec, ministère des Ressources naturelles et de la Faune, Direction de la recherche forestière. Note de recherche forestière no 143. 21 p. 
> Fortin, M. et L. Langevin, 2010. ARTÉMIS-2009 : un modèle de croissance basé sur une approche par tiges individuelles pour les forêts du Québec. Gouvernement du Québec, ministère des Ressources naturelles et de la Faune, Direction de la recherche forestière. Mémoire de recherche forestière no 156. 68 p.

#**Initialisation du modèle**
> L’interface de l’application est représentée à la figure 1.
> Chacune des sections de cette interface est décrite par la suite.

