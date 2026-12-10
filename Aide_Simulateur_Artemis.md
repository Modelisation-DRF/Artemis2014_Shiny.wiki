![Logo Artémis](https://github.com/user-attachments/assets/bbf13803-d102-4efe-8c7b-c66c49b4d9e6)

# Bienvenue dans le Wiki de l'aplication R du simulateur Artémis 2014

L'application R du simulateur Artémis est une Shiny qui permet d'utiliser toutes les fonctionnalités du package Artémis 2014.

Le package Artémis 2014 regroupe une grande partie des fonctionnalités d'Artémis 2014 sur Capsis en plus de permettre de simuler des données climatiques et d'utiliser différents modules d'accroissements et de mortalité sensibles au climat. Il est à la fois possible d'utiliser les paramètres les plus récents d'Artémis 2014 (version 4.3.2) de même que des équations sensibles au climat. Cette application a été développée dans le but de faire des prévisions de croissance qui sont alimentée par des projections climatiques.


# **Aide application R du simulateur Artémis 2014**
Le simulateur Artémis-2014 est un simulateur de croissance à l’échelle de l’arbre indépendant des distances. Il est adapté à la simulation de l’évolution des peuplements de la majorité des types de forêts du Québec. Il simule l’évolution des caractéristiques dendrométriques des arbres de plus de 9,0 cm. Il nécessite des données d’initialisation qui sont généralement contenus dans les inventaires dendrométriques usuels effectués au Québec. Il se base sur 3 modules de croissance (mortalité, accroissement en diamètre et recrutement d’arbres marchands) et différents modules statique (estimation de la hauteur, tarif de cubage, billonnage). L’application R en plus d’intégrer la version de base du simulateur, inclue des fonctions d’accroissement et de mortalités sensibles au climat qui peuvent être activées par l’utilisateur. Lors de l’utilisation des fonctions d’accroissement et de mortalité sensibles au climat, l’utilisateur doit fournir des projections climatiques ou utiliser le module de génération de prévisions climatiques intégré à cette version du simulateur.

**Pour plus d’informations :**
> Power, H. 2016. Comparaison des biais et de la précision des estimations des modèles Artémis-2009 et Artémis-2014 pour la surface terrière totale des peuplements forestiers avec et sans coupe partielle, sur une période de 40 ans. Gouvernement du Québec, ministère des Ressources naturelles et de la Faune, Direction de la recherche forestière. Note de recherche forestière no 143. 21 p.
 
> Fortin, M. et L. Langevin, 2010. ARTÉMIS-2009 : un modèle de croissance basé sur une approche par tiges individuelles pour les forêts du Québec. Gouvernement du Québec, ministère des Ressources naturelles et de la Faune, Direction de la recherche forestière. Mémoire de recherche forestière no 156. 68 p.

# **Section Acceuil de l'application**


<img width="1000" height="750" alt="Figure 1 2026" src="https://github.com/user-attachments/assets/e029108b-861b-496a-9a9a-23beedd407f3" />



**Figure 1 Interface d'acceuil de l'application**

**a.** Choix d'onglets "Acceuil" et "Données"

En cliquant sur l'onglet "Acceuil", on accède à la page des description de l'application ainsi qu'au lien pour télécharger la documentation ou des exemple de dopnnées d'inventaire forestier ou de données climatiques. Si on clique sur l'onglet "Données" on accède au menu permetant de charger des données dans l'application et par la suite de faire des simulations.

**b.** Lien pour accèder à la documentation de l'application

**c.** Lien pour télécharger des exemple de données forestières et de données climatiques pour utiliser l'application

# **Section Données de l'application**



<img width="1000" height="750" alt="Figure 2 2026" src="https://github.com/user-attachments/assets/e1032956-e402-4edc-bd27-45b2c007a811" />

**Figure 2 Section téléchargement des données**

**a.** Importation des données d’inventaire forestier

L’utilisation du simulateur nécessite qu’on lui fournisse des données d’inventaire forestier de départ. Ces données doivent être fournies dans un fichier de format csv **dont le caractère de délimitation est le point-virgule (;)**. La sélection du fichier se fait en cliquant sur le bouton **« Parcourir » (Figure 2-a)**. Les données d’inventaire doivent prendre la forme d’une liste d’arbres regroupés au sein de **placettes échantillon de 400m2 de superficie**. Si les données proviennent de placettes de dimensions différentes, les valeurs inscrites dans le champ « Nombre » devront être ajustées en conséquence. Chaque ligne inclut l’information spécifique à un arbre ou à un groupe d’arbres partageant les mêmes caractéristiques. Les arbres recensés dans le fichier doivent avoir plus de 9,0 cm de diamètre à hauteur de poitrine (1,3 m). Le fichier doit comprendre chacune des colonnes présentées au **Tableau 1**. Le nom des colonnes doit être respecté (non sensible à la casse), mais leur ordre peut être différent. Si les données de certaines colonnes ne sont pas disponibles, on doit laisser la colonne vide ou y inscrire la valeur « NA ».

**Tableau 1. Liste des colonnes du fichier d’inventaire forestier de départ.**

Nom de la colonne | Type | Peut être laissé vide | Description|
-- | -- | -- | -- |
PlacetteID | Alphanumérique | Non | Identifiant unique d’une placette contenant des   arbres.
OrigTreeID | Numérique | Oui | Numéro d’arbre. Ce numéro doit être unique pour   chaque arbre d’une placette.
Latitude | Numérique | Non | Latitude de la placette en degrés décimaux. La   latitude doit être située sur le territoire québécois.
Longitude | Numérique | Non | Longitude de la placette en degrés décimaux. La   longitude doit être située sur le territoire québécois.
Altitude | Numérique | Non | Altitude de la placette en mètres.
Sdom_Bio | Alphanumérique | Non | Sous-domaine bioclimatique de la classification   écologique du Québec dans lequel se trouve la placette. Le sous-domaine est   un code qui juxtapose sans espace le numéro du domaine bioclimatique et la   région est ou ouest (ex. « 5EST »).
Reg_Eco | Alphanumérique | Non | Code de la région écologique dans laquelle se   trouve la placette échantillon (ex. « 5c »).
Veg_Pot | Alphanumérique | Non | Code de végétation potentielle dans laquelle se trouve la placette.
Type_Eco | Alphanumérique | Non | Code de type écologique de la placette.
Cl_Drai | Numérique | Non | Code à deux chiffres indiquant la classe de   drainage de la placette conforme à celui utilisé par la Direction des   inventaires forestiers du Québec (ex. 31).
Espece | Alphanumérique | Non | Code de l’espèce de l'arbre, à trois lettres,   identique à celui utilisé par la Direction des inventaires forestiers du   Québec (Annexe1).
Etat | Numérique | Non | Code d'état de l'arbre conforme à ceux utilisés   par la Direction des inventaires forestiers du Québec (voir Annexe 2).
DHPcm | Numérique | Non | Diamètre de l'arbre à 1,3 m de hauteur, exprimé   en centimètres.
Nombre | Numérique | Non | Nombre d'arbres dans la placette représentés par   la ligne dans le cas où les données d'entrée sont sous la forme d'une table   de peuplement. Si la superficie de la placette est différente de 400 m2,   le nombre doit être mis à l’échelle d’une placette de 400 m2 (ex. dans   une placette de 200m2 chaque arbre représente 2 arbres dans une   placette de 400m2 la colonne Nombre devra être multipliée par 2). .
Ptot | Numérique | Oui | Précipitations annuelles totales (mm).
Tmoy | Numérique | Oui | Température annuelle moyenne (°C).
cec_015cm | Numérique | Oui | Capacité d’échange cationique de l’horizon 5 à 15   cm estimé à partir de la carte des propriétés des sols du Québec. https://www.donneesquebec.ca/recherche/dataset/siigsol-100m-carte-des-proprietes-du-sol
sand_015cm | Numérique | Oui | Proportion de sable dans l’horizon de sol de 5 à   15 cm estimé à partir de la carte des propriétés des sols du Québec. https://www.donneesquebec.ca/recherche/dataset/siigsol-100m-carte-des-proprietes-du-sol
Pente | Numérique | Oui | Inclinaison de la pente de la placette exprimée   en %.
Exposition | Numérique | Oui | Exposition en degrés (0 à 360) de la pente.   L’exposition égale à 0 correspond à une exposition nulle.
Age_moy | Numérique | Oui | Age moyen des arbres dominants et codominant de   la placette. L’âge est nécessaire pour l’utilisation du module   d’accroissement Wang 2023 et du module de mortalité Power 2025.|


# **Données climatiques**
L’application d’Artémis peut utiliser des modules d’accroissement en diamètre et de mortalité sensibles au climat. L’utilisation de ces modules demande des données climatiques détaillées et des projections de l’évolution de ces données dans le temps. Ces informations ne sont pas nécessaires lorsque l’on utilise la version de base du modèle. Deux options s’offrent à l’utilisateur il peut soit laisser l’application simuler les données ou fournir un fichier de données climatiques annuelles et un fichier de données climatiques mensuelles (Figure 2 b). 

## **Simulation des données climatiques**
Si on sélectionne l’option « Simuler les données climatiques », les données sont récupérées à partir d'une couche matricielle de 4km2 et sont basées sur des simulation du logiciel Biosim. Une interface permettant de régler les paramètres de la simulation apparaît (Figure 3). Les simulation à la base de la couche matricielle ont été effectuées avec 3 modèles de circulation générale avec 50 répétitions de chacun des modèles. La prévision médiane des 150 simulations a été retenue. Les simulations ont été effectuées selon les scénarios CMIP6. 

<img width="925" height="707" alt="Figure 3 2026" src="https://github.com/user-attachments/assets/8f8b5b45-d03a-4c88-a894-1f74122a52cc" />

**Figure 3 Simulation des données climatiques.**

**a.** Année de départ de la simulation. Ce champ permet de moduler l’année de départ de la simulation.

**b.** L’utilisateur doit entrer le nombre d’années qui sera couvert par la simulation climatique. Cette valeur doit être un multiple de 10. Le nombre d’années des simulations climatiques définira par la suite le nombre d’années de simulation de croissance. Si la couverture temporelle des simulations climatique dépasse 2100, les données climatiques seront simulées jusqu’en 2100. Pour les années de simulation de croissance dépassant 2100, le climat de la dernière décennie de simulation de données climatiques (2091-2100) sera reproduit pour les années subséquentes de la simulation.

**c.** Un scénario d’évolution du climat doit être sélectionné. Les deux choix disponibles sont les scénarios RCP 4,5 (Scénario moyen) et le scénario RCP 8,5 (scénario pessimiste).

**d.** Le bouton « Simuler les données climatiques » permet de lancer la simulation.

**Une fois la simulation des données climatiques terminée, une fenêtre permettant de télécharger les fichiers de données climatiques annuelles et mensuelles apparaît (Figure 3). Le téléchargement des données climatique permet de conserver les résultats des simulations pour leur utilisation ultérieures. Si l'utilisateur sélectionne le bouton "Suivant" sans télécharger les données climatiques, celle-ci demeurent en mémoire et peuvent être utilisées pour la simulation courante mais elles seront perdues à la fin de la simulation.**



![Figure 3](https://github.com/user-attachments/assets/32bac8b8-6d05-40b1-b2ee-7edf5a513935)

**Figure 3 Fenêtre de téléchargement des données climatiques.**

## **Importation des données climatiques**
Si on sélectionne « Fournir les données climatiques » (Figure 1-c) on doit fournir un fichier de données climatiques annuelles et un fichier de données climatiques mensuelles (Figure 4). Les variables à être inclues sont présentées au tableau 2 et au tableau 3.


**Tableau 2.** Liste des variables climatiques des fichiers climat annuel.

| **Variable** | **Description** |
|--------------|-----------------|
| PlacetteID | Identifiant unique de placette. Pour chacun des identifiants de placette présent dans le fichier de données (tableau 1), une ligne avec le même identifiant doit être présent dans le fichier climat annuel.|
| rcp |  Type de scénario climatique simulé soit RCP45 pour rcp 4.5 et RCP 85 pour rcp 8.5.|
| Année | Année pour laquelle les valeurs climatiques sont rapportées. Pour chaque année, le climat doit couvrir l’entièreté de la période de simulation.|
| FFP | Le nombre maximal de jours consécutif sans gels observés dans l’année.|
| PTot | Précipitation totale annuelles en mm |
| TMoy | Température annuelle moyenne (Degrés Celsius)|
| Tmax_yr | Moyenne annuelle de la température maximale|
| Aridity | Indice d’aridité composé de la somme des différences mensuelles entre l’évapotranspiration potentielle et les précipitations. La variable est exprimée en millimètres.|
| DD | Somme annuelle des degrés jours au-dessus du seuil de 5 degrés Celsius.|
| CMI | Climate moisture index calculé comme la somme des précipitations des mois de mai à septembre inclus, moins la somme l’évapotranspiration potentielle pour ces mêmes cinq mois. La variable est présentée en **mm**.|
| CMIcm | Climate moisture index calculé comme la moyenne des différnces entre les précipitations et l’évapotranspiration potentielle pour les mois de juin à août. La variable est présentée en **cm**.|
| UtilVPD | La moyenne du déficit de pression vapeur pour les mois de juin à août. La variable est présentée en **hPA**|
| TotalVPD | La moyenne du déficit de pression vapeur pour les jours où la température minimal et la température maximale dépasse 0. La variable est présentée en **hPA**|

**Tableau 2.** Liste des variables climatiques des fichiers climat mensuel.

| **Variable** | **Description** |
|--------------|-----------------|
| PlacetteID | Identifiant unique de placette. Pour chacun des identifiants de placette présent dans le fichier de données (tableau 1), une ligne avec le même identifiant doit être présent dans le fichier climat annuel.|
| rcp |  Type de scénario climatique simulé soit RCP45 pour rcp 4.5 et RCP 85 pour rcp 8.5.|
| Année | Année pour laquelle les valeurs climatiques sont rapportées. Pour chaque année, le climat doit couvrir l’entièreté de la période de simulation.|
| Mois | Chiffre de 1 à 12 identifiants le mois pour lequel est présenté les données.|
| Tmin | Température minimal mensuelle moyenne.|
| Tmax | Température maximale mensuelle moyenne.|
| PTot | Somme des précipitations mensuelles en mm.|

Lorsque l'option "Fournir les données climatiques est sélectionné (Figure 1-c), l'onglet d'importation des données climatiques apparaît (Figure 4)



![Figure4](https://github.com/user-attachments/assets/d812464e-6c4c-4f92-9bac-3d52c74261fc)

**Figure 4. Onglet d’importation des données climatiques.**

**a.** Bouton pour importer les fichiers de données climatiques annuelles.

**b.** Bouton pour importer le fichier de climat mensuel.

**c.** Un scénario d’évolution du climat doit être sélectionné. Les deux choix disponibles sont les scénarios RCP 4,5 (Scénario moyen) et le scénario RCP 8,5 (scénario pessimiste). Il est important que le scénario sélectionné soit présent sous la colonne rcp des deux fichiers climatiques fournis. Si les scénarios sélectionnés n’est pas présent sous le champ rcp des données climatique, une erreur surviendra lors de la simulation de croissance.

**d.** Le bouton « Simuler les données climatiques » permet de lancer la simulation.

La couverture temporelle des variables climatiques doit couvrir la période de simulation désirée. Par la suite l’horizon de la simulation sera automatiquement ajusté au nombre d’années pour lesquelles la simulation climatique a été effectuée.


# **Simulations de croissance**

Suite à la simulation des données climatiques, à l’importation des données climatiques ou au choix de simuler sans données climatiques une fenêtre demandant si on veut effectuer une simulation apparaît. Si l’Utilisateur sélectionne « Oui », il sera dirigé vers le menu permettant de sélectionner les paramètres de simulation (Figure 5 et Figure 6). Si l’option « Non » est sélectionné, l’utilisateur retournera à l’étape de la sélection de données.



<img width="700" height="500" alt="Figure 5" src="https://github.com/user-attachments/assets/baf6ae3f-3a54-4484-a304-0217e16924c0" />


**Figure 5 Menu des paramètres de simulation**

**a.** Bouton permettant d’utiliser l’option d’ajustement des paramètres de recrutement. Cette option permet d’utiliser des paramètres de recrutement ajusté pour mieux représenter l’apport du hêtre à long terme. Cette option fonctionne sur les végétations potentielles FE2 et FE3. Pour plus d’information on peut consulter Bilodeau-Gauthier et al. (2021).

**b.** Lorsqu’une coupe partielle a été réalisée dans le peuplement depuis moins de 10 ans, l’utilisateur devrait sélectionner cette option. Cette fonctionnalité permet d’informer le modèle qu’une coupe a récemment été effectuée. Les premières années de simulations seront alors affectées pour tenir compte de la période d’adaptation du peuplement aux nouvelles conditions de croissance.

**c.** Il est possible d’utiliser différents modules d’accroissement pour effectuer les simulations avec l’application R du simulateur Artémis. Les équations de Wang et al. (2023), D’Orangeville et al. (2018) et Fortin (2026) ne sont disponible seulement que si on a préalablement fourni ou simulé les données climatiques. L’équation Original utilise le module d’accroissement d’Artémis 2014 (Power 2021).

**d.** Comme pour le module d’accroissement, il est possible d’utiliser le module de mortalité basé sur les équations de Power (2025) ou de Power (2026) si des données climatiques ont été fournie ou simulées. Les équations de Power 2026 couvrent la vaste majorité des essences commerciales au Québec et se base sur des données du Canada et des États-Unis. Si le module de mortalité original est sélectionné c’est alors le module de mortalité d’Artémis 2014 qui est appliqué (Power 2021).




![Figure 6](https://github.com/user-attachments/assets/98997910-587a-4f33-93d0-515533cf45ea)

**Figure 6 Menu des paramètres de simulation (suite)**

**a.** Le nombre d’années de simulation peut être ajusté par l’utilisateur. Le nombre d’années doit être un multiple de 10 puisque les simulations d’Artémis se font par pas de 10 ans. Lorsque que l’on effectue préalablement une simulation des données climatiques, le nombre d’années de simulation est ajusté automatiquement au nombre d’années de la simulation climatique.

**b.** On peut choisir d’effectuer la simulation avec un climat évolutif ou avec un climat constant. Cette option est seulement disponible lorsque l’on a préalablement simulé des données climatiques ou importée des simulations de données climatiques. Lorsque l’option évolution du climat est sélectionnée, le modèle utilisera le climat correspondant à la période calendaire de chaque pas de simulation. Lorsque ce n’est pas le cas, le climat moyen de la période 1991-2020 sera utilisé.

## **Traitements de coupe**

L’application R du simulateur Artémis permet de simuler des traitements de coupe à différentes étapes de simulation. Lorsque la case « Traitement de coupe » est activée, un menu permettant de paramétrer les traitements de coupe est activé (Figure 7).




![Image 7](https://github.com/user-attachments/assets/3de09d65-f317-43a4-a282-4fd498bcc959)

**Figure 7. Interface de modulation des traitements de coupe**

**a.** La case "Décennie de coupe" permet d'identifier à quelle période de simulation la coupe s'appliquera. Il est possible de faire des coupes sur plusieurs périodes de simulations. Il suffit de sélectionner une après l'autre les décennies avec les types de coupes à appliquer.

**b.** Le type de coupe permet de sélectionner un algorithme de prélèvement afin d'effectuer la coupe. Les algorithme de prélèvement établissent une probabilité de prélèvement en fonction de l'espèce, la taille et le type de coupe effectué (Fortin 2014). Les types de coupes disponibles sont similaires à l'option "Coupes automatisées pour les forêts du Québec" disponible dans la version Capsis du modèle.

**c.** L'application permet de moduler le prélèvement de l'algorithme pour diminuer ou augmenter la probabilité de prélèvement. L'optin modificateur simple permet d'entrer directement dans la case "Modificateur %" le facteur de modulation souhaité. Si le facteur est positif (ex. 50%), le prélèvement sera augmenté de 50% alors que si il est négatif (ex. -50%), il sera diminué de cette proportion. L'option Fichier permet d'importer un fichier où la modulation est spécifique à chacune des essences. Ce fichier doit être de format .csv ou .xls et contenir une colone "ess_ind" pour identifier l'essence sur l'aquelle la dodification doit être appliquée et une colone "modifier" qui est le % de modification. Les valeurs dans la colone "modifier" doivent se situer entre -80 et 160%. Si la valeur de la colone "modifier dépasse cette valeur, aucun modificateur sera appliqué.

**d.** Le bouton "Effacer toutes les coupes" permet de réinitialiser le module de coupe

**e.** La fenêtre "Configuraton actuelle des coupes" permet de visualiser les numéros de traitment qui sont appliqué à chacune des décennies ainsi que leurs modificateurs associés.

## **Simulation de la Tordeuse des bourgeons de l'épinette**

L'application permet de simuler l'évolution des placettes échantillon en période de défoliation modérées à sévères causées par la tordeuse des bourgeons de l'épinette (Figure 8). Cette option n'est cependant possible que si les modules d'accroissement et de mortalité sélectionnés sont les modules originaux d'Artémis 2014.  




![Figure 8](https://github.com/user-attachments/assets/8e89bcf8-9ac0-4413-af53-5ca137266ba4)

**Figure 8. Interface de modulation des traitements de coupe**

**a.** Période de simulation à la quelle appliqué un effet de défoliation modéré à sévère de la tordeuse des bourgeons de l'épinette. Lorsque l'onsélectionne l'option "Défoliation TBE" Présent avec une décennie de simulation, le modèle appliquera cet effet à cette période. On peut une à la suite de l'autre appliquer des défoliations TBE à différentes decennies.

**b.**  Le boutton "Effacer défoliation TBE" permet de réinitialiser les défoliation TBE et de revenir à un scénario d'évolution sans effet TBE.

**c.** La fenêtre de configuration actuelle TBE permet de visualiser quelles décennies se veront affecté par un effet de défoliation par la TBE.

# Résultats de simulation

Lorsque la simulation est terminée, la page des résultats de la simulation s'affiche (Figure 9).



![Figure 9](https://github.com/user-attachments/assets/2bd80c2b-840d-41e1-b5bd-d0f03d8d5c19)

**Figure 9. Résultats de simulation**

**a.** La fenêtre d'option de visualisation permet de sélectionner le groupe d'espèce, la variable et les placettes pour lesquelle on veut visualiser les résultats. Par défault, le groupe d'espèce "TOT" est sélectionné. Ce groupe représente la somme de tout les groupes d'espèces présents dans les simulations. Tous les groupes d'espèces présents dans les résultats de simulation peuvent être sélectionnés. Les variable que l'on peut sélectionner pour visualisation sont: la surface terrière marchande, le volume marchand brut, le diamètre moyen quadratique et le nombre de tiges marchande par hectare. Selon les vartiable sélectionnées le graphique affichés à la fenêtre "c" seront mis à jours.

**b.** Le bas de la fenêtre "Option de visualisation" présente une sommaire des options de simulation choisies.

**c.** la Fenêtre de visualisation permet de visualiser graphiquement les résultats de la simulation.

**d.** Le bouton "Réinitialiser" permet d'effacer les résultats de simulation et de revenir à l'étape d'initilisation du modèle.

**e.** La fenêtre "Exportation des résultats" permet d'exporter les résultats de simulation sous format .csv. Trois échelles d'exportation sont disponible soit l'échelle de l'arbre où chaque ligne représente un arbre d'une placette à une étape de simulation, l'échelle de la placette où les arbres de chaque groupe d'espèce et de chaque placette sont sommés pour chaque période de simulation. Il est également possible de sélectionner la sortie à l'échelle du billon où chaque arbre de chaque placette à chaque étape de simulation est divisé en billon. Le billonnage des arbre d'essence feuillus nobles est effectué selon la classification de Petro et Calvert à l'aide des équation de Havreljuk et al. (2015) pour l'option DHP_Provincial ou de Havreljuk en préparation pour l'option "DHP_Régionalisé". Le billonnage des feuillus intolérants et des résineux est fait à l'aide du modèle Sybille (Schneider et al. 2013).

# **Références**

**Bilodeau-Gauthier, S., H. Power, F. Guillemette et S. Bédard.** 2021. Solutions pour mieux simuler l’évolution des peuplements situés sur les végétations potentielles de l’érablière dans un contexte d’envahissement par le hêtre. Gouvernement du Québec, Direction de la recherche forestière. Avis technique SSRF-24. 26p.

**D’Orangeville, L., D. Houle, L. Duchesne, R.P. Phillips, Y. Bergeron et D. Kneeshaw.** 2018. Beneficial effects of climate warming on boreal tree growth may be transitory. Nature Communications. DOI: 10.1038/s41467-018-05705-4.

**Fortin, M. et L. Langevin.** 2010. Artémis-2009 : un modèle de croissance basé sur une approche par tiges individuelles pour les forêts du Québec. Gouvernement du Québec, Direction de la recherche forestière. Mémoire de recherche no 156. 48p.

**Fortin, M.** 2014. Using a segmented logistic model to predict trees to be harvested in forest growth forecasts. Forest Systems 23(1): 139-152.

**Havreljuk, F., F. Guillemette, I. Auger et S. Bédard.** (soumis). Modèles régionalisés de répartition des volumes par classes de qualité des billes pour l’érable à sucre et le bouleau jaune. Gouvernement du Québec, Direction de la recherche forestière. Note de recherche forestière. 

**Havreljuk, F., S. Bédard, F. Guillemette, et J. DeBlois.** 2015. Predicting log grade volumes in northern hardwood stands of southern Quebec. ISCHP 2015: 5th International Scientific Conference on Hardwood Processing. Quebec City, Canada, p. 107-114.

**Power, H., I. Auger, M.-C. Lambert, M. Fortin, M. Bouchard et L. D'Orangeville.** 2026 - En préparation.

**Power, H., I. Auger, M.-C. Lambert, M. Fortin et M. Bouchard.** 2025. The effect of ontogeny, competition, site and climate on background mortality for trees of nine species in Canadian boreal forest. Can. J. For. Res. 55:1-15.

**Power, H.** 2021. Artémis 2014 v. 4.2.0. Une nouvelle version du modèle de croissance. Gouvernement du Québec, Direction de la recherche forestière. Avis technique SSRF-27. 15p.

**Schneider, R., M. Fortin et J.-P. Saucier.** 2013. Équations de défilement en forêt naturelle pour les principales essences commerciales du Québec. Gouvernement du Québec, Direction de la recherche forestière. Mémoire de recherche forestière no 167. 40p.

**Wang, J., A. Taylor et L. D’Orangeville.** 2023. Warming-induced tree growth may help offset increasing disturbance across the Canadian boreal forest. PNAS 120 (2):1-10. https://doi.org/10.1073/pnas.2212780120.
