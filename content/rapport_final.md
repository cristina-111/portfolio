# Rapport final

## Susceptibilité au ruissellement de surface à Locarno

## 2.1 Contexte et objectifs

Le ruissellement de surface peut provoquer des dommages lorsque les eaux de pluie s’écoulent sur le terrain et s’accumulent dans les zones plus basses. Ce projet étudie la susceptibilité au ruissellement dans la commune de Locarno.

La question de recherche est la suivante : quels secteurs de Locarno présentent une susceptibilité élevée au ruissellement de surface et dans quelle mesure cette susceptibilité est-elle associée à l’altitude et à la pente ?

## 2.2 Méthodologie

### Géodonnées

La variable à expliquer Y provient de la carte de ruissellement de l’OFEV. Cette variable distingue les cellules potentiellement concernées par le ruissellement (Y=1) des autres cellules (Y=0). L’OFEV précise que ces données n’ont pas été vérifiées sur le terrain et doivent être validées avant d’être utilisées pour planifier des mesures de protection. https://www.bafu.admin.ch/fr/ruissellement.

L’altitude a été extraite du modèle numérique de terrain swissALTI3D de swisstopo, utilisé avec une résolution de 2 m ; la pente a donc été calculée à partir de ce modèle. À partir de ce raster d’altitude, j’ai déterminé l’altitude et la pente moyenne pour chaque cellule de 100 m.
https://www.swisstopo.admin.ch/en/height-model-swissalti3d.

La limite communale de Locarno provient de swissBOUNDARIES3D, fourni par swisstopo. La limite de Locarno sert à définir la zone d’étude.
https://www.swisstopo.admin.ch/it/modello-del-territorio-swissboundaries3d.

Ces données ont été téléchargées le 29 octobre 2026.

### Chaîne de pré-traitement

La chaîne de prétraitement a été automatisée dans le modeleur graphique de QGIS (.model3). J'ai d'abord découpé la grille de 100 m en fonction des limites de la commune de Locarno.  J'ai ensuite utilisé les statistiques zonales pour calculer l'altitude et la pente moyenne dans chaque cellule à partir des rasters correspondants. Les cellules ont enfin été comparées aux zones de la carte de l'OFEV afin d'attribuer la valeur Y=1 ou Y=0. J'ai regroupé les résultats dans un tableau, table_analyse, qui a été enregistré dans le fichier projet_Locarno.gpkg, puis utilisé dans le notebook Python pour ajuster et évaluer le modèle.

## 2.3 Résultats et discussion

Le tableau d’analyse contient 2'709 cellules, 2'002 cellules appartiennent à la classe Y=1 et 707 à la classe Y =0. Les cartes montrent que l’indice estimé varie spatialement au sein de Locarno. Les valeurs les plus élevées apparaissent surtout dans certaines parties du secteur nord-ouest, tandis que des valeurs plus faibles sont visibles dans plusieurs zones à l’est. 

### Régression logistique

Une régression logistique a été ajustée avec l’altitude moyenne et la pente moyenne comme variables explicatives. Les données ont été séparées en un ensemble d’entrainement et un ensemble de test (80%/20%), avec une stratification et une graine fixée à 42. Le modèle retenu utilise une pondération des classes, car les deux classes sont déséquilibrées. 
Sur les 542 cellules de test, l’AUC est de 0.916. Au seuil de la classification choisi par validation croisée, la matrice de confusion contient 177 vrais négatifs, 379 vrais positifs, 24 faux positifs et 22 faux négatifs, donc 496 cellules sur 542 sont correctement classées. 
La carte de l’indice présente la probabilité estimée d’appartenir à la classe Y=1, exprimée sur une échelle de 0 à 100. Elle est enregistrée dans la couche indice_susceptibilité_modele. La carte d’incertitude représente la largeur de l’intervalle Bootstrap à 95% pour chaque cellule. 


### Incertitudes

L’incertitude des prédictions a été estimée par Bootstrap : le modèle a été réajusté 100 fois à partir d’échantillons tirés avec remise dans les données d’entrainement. Les intervalles obtenus décrivent la variation des prédictions liée à l’échantillon d’entrainement. Leur largeur médiane est de 4,34 points sur 100. Les largeurs cartographiées vont d’environ 1,36 à 43,78 points. Ces intervalles ne couvrent pas toutes les incertitudes des données et ne prennent pas en compte la dépendance spatiale entre cellules. 
La résolution de la grille est 100m. les cartes généralisent dont les résultats à l’échelle de chaque cellule. La représentation de l’indice et de l’incertitude utilise cinq classes, ce qui simplifie les variations continues en catégories visuelles. La précision altimétrique de swissALTI3D ne correspond pas à une incertitude équivalente sur la pente ou sur les prédictions finales. Par ailleurs, la carte de l’OFEV n’ayant pas été validée sur le terrain, l’incertitude de la variable Y reste une limite importante. 


### Figures

[Figure 1 — Carte de susceptibilité au ruissellement à Locarno (PDF)](img/carte_susceptibilite.pdf)

[Figure 2 — Carte de l’incertitude des prédictions (PDF)](img/carte_incertitude.pdf)

![Figure 3 — Analyse exploratoire de Y, de l’altitude moyenne et de la pente moyenne](img/analyse_exploratoire.png) 
*Figure 3 — Analyse exploratoire de la variable Y, de l’altitude moyenne et de la pente moyenne.*


## 2.4 Données et métadonnées

Le projet empaqueté est disponible ici : https://unils-my.sharepoint.com/:u:/r/personal/cristina_bortolotti_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fcristina%5Fbortolotti%5Funil%5Fch%2FDocuments%2FBortolotti%5FCristina%5Fprojet%2Ezip&parent=%2Fpersonal%2Fcristina%5Fbortolotti%5Funil%5Fch%2FDocuments&share=cQowaULaVBneTaey6QTmEOHPEgUD0%5FahjSuIW%5FkB9J%2DzJHpKcA 

Le projet comprend le GeoPackage, les rasters nécessaires, le notebook python, le README, le projet QGIS et le modèle .model3. Les couches sont organisées dans les groupes source, temp, input et results. Les métadonnées doivent préciser, pour chaque couche, son titre, producteur, date, système de cordonnées, résolution, source et son rôle dans l’analyse. 

## Conclusion

Cette analyse identifie des variations spatiales de la susceptibilité estimée au ruissellement à Locarno. Le modèle distingue assez bien les deux classes dans l’échantillon de test, mais ses résultats restent exploratoires : il utilise seulement l’altitude et la pente, et la carte de l’OFEV n’a pas été validée sur le terrain. Une analyse future pourrait intégrer des données d’imperméabilisation et tenir compte de la dépendance spatiale entre cellules.

## Annexe

![Chaîne de pré-traitement dans le modeleur graphique de QGIS](img/Screenshot%202026-12-24%20alle%2010.02.39.png)

*Figure 4 — Chaîne de pré-traitement dans le modeleur graphique de QGIS.*





