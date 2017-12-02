La partition étant découpée en morceaux de durée aléatoire (entre un minimum de 0.5 secondes jusqu'à 3.0 secondes), le but est de transformer ces morceaux de partition en partitions jouables indépendamment l'une de l'autre, c'est-à-dire avoir un ON et un OFF pour toute note jouée dans cet intervalle de temps.

![Partition](http://imageshack.com/a/img922/106/mWv0ih.png)

Les notes problématiques dans la partition affichée sont repérées par A,B,C et D. La façon de construire une partition relative au morceau entre tStart et tEnd est la suivante (en pseudo-code) :


_for (actual in notesOfPartition(from tStart to tEnd)){_

_if (actual == ON){_

_morceauPartition.add_last(actual)_

_puitsDesOrphelins.add_last(actual)_

_}_

_else{_

_if (ONCorrespondant(actual) in puitsDesOrphelins){_

_morceauPartition.add_last(actual)_

_}_

_else{    // c'est le cas de A_

_morceauPartition.add_first(ONCorrespondant(actual))_

_morceauPartition.add_last(actual)_

_}_

_}_

_for (orphelin in puitsDesOrphelins) {   // Les orphelins seront B,C et D_

_morceauPartition.add_last(OFFCorrespondant(orphelin))_

_}_

_}_


L'idée à la base du système est la suivante : à chaque fois que l'on analyse une note, si elle est ON, on ne cherche pas son prédécesseur, mais on l'ajoute à la liste de prédécesseurs potentiels (puitsDesOrphelins). Si elle est OFF, on cherche son prédécesseur ON. S'il existe, c'est ok, sinon, on le crée au temps tStart.
A la fin de ce processus, les prédécesseur potentiels de puitsDesOrphelins qui restent sont forcément des ON sans OFF dans le morceau, donc on ajoute les OFF correspondants au temps tEnd.