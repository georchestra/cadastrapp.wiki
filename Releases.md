
# Releases / Versions


## v 1.9 Septembre 2019  (EN COURS)

https://github.com/georchestra/cadastrapp/tree/Cadastrapp-V1.9
### IMPORTANT !
Les scripts liés à l'import de données au format arcOpole  ont été supprimés. A partir de cette version, les scripts permettront l'import de données uniquement au format Qgis.

### Nouveautés

* Prise en charge des évolutions MAJIC 2019 ([#478](https://github.com/georchestra/cadastrapp/issues/478))

### Autres évolutions ou corrections

* Effet de bord suite changement identifiant parcellaire du modèle QGIS sur les parcelles rejetées ([#483](https://github.com/georchestra/cadastrapp/issues/483))
* Changement de version du composant permettant de générer les PDF ([#479](https://github.com/georchestra/cadastrapp/issues/479))


## v 1.8 Juillet 2019

https://github.com/georchestra/cadastrapp/tree/Cadastrapp-V1.8

### IMPORTANT !

Á partir de cette version l'import de données au format arcOpole n'est plus garanti. Les efforts ont porté uniquement sur la source de données cadastrales au format QGIS.

### Nouveautés

* l'attribut parcelle.inspireid est désormais géré directement par le plugin QGIS qui traite les données DGFiP. Il n'est plus nécessaire de lancer spécifiquement la requête dans la mise à jour des données de cadastrapp ([#363](https://github.com/georchestra/cadastrapp/issues/363))

### Autres évolutions ou corrections

* Bordereau parcellaire : rajout d'un aperçu lors du choix du fond de plan ([#441](https://github.com/georchestra/cadastrapp/issues/441))
* Infobulle : correction de l'erreur 500 obtenue par l'infobulle sur une commune en accès non autorisé ([#287](https://github.com/georchestra/cadastrapp/issues/287))
* Infobulle : message plus explicite en cas de consultation des données sur une commune non autorisée [#287](https://github.com/georchestra/cadastrapp/issues/287))
* Unité foncière : message plus explicite en cas de consultation des données sur une commune non autorisée [#287](https://github.com/georchestra/cadastrapp/issues/287))
* Lots : renommage de l'attribut "Numéro Invariant" en "numero_local" ([#444](https://github.com/georchestra/cadastrapp/issues/444))
* Demande de documents : plus de gel de Mapfishapp sur une demande vide ([#362](https://github.com/georchestra/cadastrapp/issues/362))
* Correction d'un bogue mineur sur la nouvelle fonction de préférences des styles de sélection ([#447](https://github.com/georchestra/cadastrapp/issues/447))
* Unité foncière : 
  * correction du bogue sur le redimensionnement de la fenêtre du navigateur ([#397](https://github.com/georchestra/cadastrapp/issues/397))
  * le calcul du pourcentage est maintenant réalisé uniquement sur les données géométriques (surfaces SIG des parcelles et des bâtiments) ([#446](https://github.com/georchestra/cadastrapp/issues/446))
* Recherche par propriétaire : 
  * correction d'un bogue affectant la recherche pour des comptes communaux comportant le signe "+" ([#380](https://github.com/georchestra/cadastrapp/issues/380))
  * correction d'un bogue mineur sur la recherche par lot ([#455](https://github.com/georchestra/cadastrapp/issues/455))


### Pour les administrateurs

* Unité foncière : utilisation de la méthode POST au lieu de GET pour récupérer la liste des parcelles par WFS ([#420](https://github.com/georchestra/cadastrapp/issues/420) + [PR #452](https://github.com/georchestra/cadastrapp/pull/452))
* Suppression des url avec double slashes (//) qui ne passaient plus avec un proxy de sécurité en version 18.12 ([#445](https://github.com/georchestra/cadastrapp/issues/445)) et externalisation des urls d'appel aux services dans le manifest.json
* correction sur la production des paquets debian ([PR #443](https://github.com/georchestra/cadastrapp/pull/443))

## v 1.7.1 Mars 2019

https://github.com/georchestra/cadastrapp/tree/Cadastrapp-v1.7.1

### Autres évolutions ou corrections

* Réactivation du service getFic pour l'onglet 1. Ce service a été remplacé par un autre service en version 1.8, mais il faut que les services existants continuent de fonctionner pendant au moins 1 version.

## v 1.7 Décembre 2018

https://github.com/georchestra/cadastrapp/tree/Cadastrapp-V1.7

### Nouveautés

* Prise en charge partielle des évolutions MAJIC 2018 ([#400](https://github.com/georchestra/cadastrapp/issues/400))
* Modification du style de sélection des parcelles par un utilisateur ([#388](https://github.com/georchestra/cadastrapp/issues/388))
* L'utilisateur peut maintenant choisir le fond de plan lors de la génération du bordereau parcellaire ([#436](https://github.com/georchestra/cadastrapp/issues/436))

### Autres évolutions ou corrections

* Correction d'un problème affectant spécifiquement Internet Explorer 11. Un message "GEOR.Addons.Cadastrapp namespace should be defined" apparaissait au chargement de cadastrapp ([#387](https://github.com/georchestra/cadastrapp/issues/387))
* Fenêtre de sélection de parcelles : le tri est enfin possible sur les numéros de parcelles ([#107](https://github.com/georchestra/cadastrapp/issues/107))
* Relevé de propriété : la somme des surfaces des propriétés non bâties était vide ([#410](https://github.com/georchestra/cadastrapp/issues/410))
* bordereau parcellaire : la sélection de la parcelle pouvait ne pas apparaître selon les configurations ([#403](https://github.com/georchestra/cadastrapp/issues/403))
* Résolution du conflit des couches applicatives de cadastrapp avec l'impression du visualiseur ([#300](https://github.com/georchestra/cadastrapp/issues/300))
* Modification des mentions légales sur le bordereau parcellaire et le relevé de propriété ([#414](https://github.com/georchestra/cadastrapp/issues/414))
* Affichage des libellés à la place des codes pour l'état d'entretien d'un local ([#189](https://github.com/georchestra/cadastrapp/issues/189)) et les valeurs de filiation d'une parcelle ([#192](https://github.com/georchestra/cadastrapp/issues/192))

### Pour les administrateurs

* Mise à jour de Springs : passage de la version 4.1.8 à la version 4.3.20 ([#422](https://github.com/georchestra/cadastrapp/issues/422))
* vue deschabitation : une correction de la jointure permet de supprimer 30 % d'enregistrements inutiles dans la base de données ([#411](https://github.com/georchestra/cadastrapp/issues/411))
* En complément de ([#300](https://github.com/georchestra/cadastrapp/issues/300)) : meilleure suppression des couches applicatives à la fermeture de l'addon ([#404](https://github.com/georchestra/cadastrapp/issues/404) + [#439](https://github.com/georchestra/cadastrapp/issues/439))
* Ajout d'un index sur la table v_parcelle_surfc ([PR #409](https://github.com/georchestra/cadastrapp/pull/409))
* Le fichier cadastrapp.properties a été modifié, le nom de certaines propriétés ont été modifiés et des nouvelles propriétés ont été ajoutées


## v 1.6 Mai 2018

https://github.com/georchestra/cadastrapp/tree/Cadastrapp-v1.6

### Nouveautés

D'une manière générale des exports de données en CSV sont maintenant disponibles pour les fonctions qui proposaient déjà des sorties PDF. Les nouvelles fonctionnalités proposent d'emblée les deux formats.

* La recherche sur les parcelles porte désormais sur les parcelles de la matrice (données MAJIC III) et sur les parcelles figurant au plan (données EDIGEO). On pourra donc trouver et se localiser sur une parcelle du plan mais la fiche d'information sera logiquement vide (pas de correspondance avec la matrice) ([#201](https://github.com/georchestra/cadastrapp/issues/201)).
* Il est maintenant possible de faire un export des données qui apparaissent dans le relevé de propriété. Un relevé de propriété comportant 3 parties distinctes (propriétaires, parcelles bâties, parcelles non bâties), Cadastrapp va générer 3 fichiers CSV regroupés dans un fichier ZIP ([#378](https://github.com/georchestra/cadastrapp/issues/378))
* Une toute nouvelle fiche d'information foncière plus complète fait son apparition. L'impression est prise en charge directement par le navigateur ([#243](https://github.com/georchestra/cadastrapp/issues/243)).
* Dans l'onglet bâtiment de la fiche d'information sur une parcelle : rajout d'un bouton qui permet de consulter la liste des lots et des locaux qui composent une copropriété. Cette liste est générée en PDF ou sous la forme d'un export CSV ([#371](https://github.com/georchestra/cadastrapp/issues/371)).


### Autres évolutions ou corrections

* Bordereau parcellaire :
  * Amélioration de la qualité de la carte affichée dans le bordereau parcellaire ([#286](https://github.com/georchestra/cadastrapp/issues/286)).
  * La carte occupe désormais tout l'espace disponible et ne dépend plus de la forme de la parcelle ([#335](https://github.com/georchestra/cadastrapp/issues/335)).
  * Changement de couleur de la flèche nord et de l'échelle graphique.
* La recherche par le nom de naissance d'un propriétaire est désormais possible dans le module de demande d'informations foncières. Toutefois, sur l'acte administratif à faire signer à l'administré c'est le nom d'usage qui apparaîtra ([#160](https://github.com/georchestra/cadastrapp/issues/160)).
* La date de dernière mutation d'une parcelle n'est plus une information en accès restreint : tout le monde peut y accéder ([#383](https://github.com/georchestra/cadastrapp/issues/383) et [#385](https://github.com/georchestra/cadastrapp/issues/385)).


### Pour les administrateurs

* Le réglage de la qualité de la carte affichée dans le bordereau parcellaire (voir plus haut) et générée par GeoServer se fait dans le [cadastrapp.propreties](https://github.com/georchestra/cadastrapp/blob/master/cadastrapp/src/main/resources/cadastrapp.properties#L31-L36).
* Des précisions ont été apportées dans [la documentation](https://github.com/georchestra/cadastrapp/wiki/Guide-Administrateur#purge) sur la méthode de purge automatique des fichiers générés par la webapp sur le serveur ([#345](https://github.com/georchestra/cadastrapp/issues/345)).
* Rajout d'indexes sur les tables uf_parcelle, proprietebatie, proprietaire, co_propriete_parcelle, proprietenonbatiesufexo, lot et descdependance afin de gagner (beaucoup) en performances sur les bases de données à forte volumétrie ([#381](https://github.com/georchestra/cadastrapp/issues/381) + [6b0dcbe](https://github.com/georchestra/cadastrapp/commit/6b0dcbe8ad04674dab0932788618fa94e04c10cf#diff-6fa15ea89fa45b60666113d927311a78))
* Correction de la méthode getProprietairesByParcelles dans l'API ([#373](https://github.com/georchestra/cadastrapp/issues/373))
* Pour la couche applicative des unités foncières : dans GeoServer, ne pas oublier de forcer la reprojection depuis le système de projection de stockage des données vers le système de projection utilisé dans Mapfishapp. Exemple : EPSG:3948 vers EPSG:3857. Ce réglage vaut également pour la couche applicative des parcelles.



## v 1.5 Novembre 2017

https://github.com/georchestra/cadastrapp/tree/Cadastrapp-v1.5

### Prise en compte des évolutions de Majic 2017 sur la révision des locaux professionnels

La version 2017 des fichiers Majic III livrés par la DGFiP incorpore les changements inhérents à la révision de l'évaluation des locaux professionnels. Lire [cet article](https://georezo.net/blog/parcellair/2017/05/18/majic-nouveautes-2017/) et [cet article](https://georezo.net/blog/parcellair/2017/03/24/majic3-reforme-des-valeurs-locatives/).

Ces évolutions concernent la base de données (suppression d'attributs, nouveaux attributs), l'affichage des informations sur les locaux commerciaux dans l'add-on et le relevé de propriété.

**Le relevé de propriété évolue.** Le terme "revenu cadastral" est remplacé par le terme "base d'imposition" en anticipation de la révision future des locaux d'habitation.

### Autres évolutions ou corrections

* Correction d'un bogue : il n'est plus nécessaire de disposer d'un accès CNIL pour pouvoir exporter une liste de parcelles ([#343](https://github.com/georchestra/cadastrapp/issues/343))
* Divers corrections sur le relevé de propriété ([#271](https://github.com/georchestra/cadastrapp/issues/271))
* Harmonisation des noms des colonnes des exports en CSV (liste de parcelle, liste des propriétaires) ([#356](https://github.com/georchestra/cadastrapp/issues/271))
* Correction d'un bogue affectant la recherche sur les sections et parcelles de communes fusionnées ([#357](https://github.com/georchestra/cadastrapp/issues/271))

### Pour les administrateurs

* suite à des retours, musclage de la doc du script de création de la base de données ([commit](https://github.com/georchestra/cadastrapp/commit/6b5e1efa43ecd0029ad9b060912b38f41fdd31f5))
* ajout du port d'écoute des bases de données source et cible dans le script de création de la base de données ([#346](https://github.com/georchestra/cadastrapp/issues/346))
* changement de la version de jstools pour le build ([commit](https://github.com/georchestra/cadastrapp/commit/86c6e9f84e10502fa5d49681b771e9fa2ce187c4))

See milestone as well for more information : https://github.com/georchestra/cadastrapp/milestone/3

## v 1.4 Mai 2017

https://github.com/georchestra/cadastrapp/tree/Cadastrapp-v1.4

### Amélioration de l'expérience utilisateur, évolutions, améliorations

* Le positionnement par défaut des fenêtres a été optimisé ([#302](https://github.com/georchestra/cadastrapp/issues/302)) et il est maintenant possible de minimiser toutes les fenêtres de cadastrapp afin de retrouver la carte masquée en dessous ou de naviguer entre les différentes fenêtres [#322](https://github.com/georchestra/cadastrapp/issues/322))
* Ergonomie : il faut maintenant sélectionner une parcelle dans la fenêtre de sélection de parcelles afin de pouvoir réaliser des actions ([#310](https://github.com/georchestra/cadastrapp/issues/310))
* Si plusieurs fenêtres d'information parcelles étaient ouvertes, la fermeture de la fenêtre de sélection des parcelles laissait toujours une fenêtre ouverte ([#182](https://github.com/georchestra/cadastrapp/issues/182)).
* Si un contexte / une carte modèle était ajoutée à la carte ou rechargée complètement, la couche applicative des parcelles (qui peut être visible ou masquée selon la configuration) devenait inactive. Ce bogue est résolu avec [#321](https://github.com/georchestra/cadastrapp/issues/321).
* La liste des copropriétaires sur la fenêtre de recherche des copropriétés ne se réduisait pas après avoir sélectionné un propriétaire ([#152](https://github.com/georchestra/cadastrapp/issues/152)).
* Un niveau de zoom maximum permet maintenant d'éviter de produire des cartes illisibles ou blanches (selon les réglages des services) dans le visualiseur ([#320](https://github.com/georchestra/cadastrapp/issues/320)). Cette amélioration pour la carte dynamique reste à être transposée sur le bordereau parcellaire.
* Pour les communes fusionnées et dont le code de commune est maintenu dans les données par la présence d'un préfixe de section, ce dernier est bien pris en compte dans les différentes listes de recherche. Les résultats de recherche sont maintenant cohérents ([#308](https://github.com/georchestra/cadastrapp/issues/308)).
* **Export de la liste des propriétaires depuis la sélection de parcelles courante** ([#200](https://github.com/georchestra/cadastrapp/issues/200) et [#292](https://github.com/georchestra/cadastrapp/issues/292)).
* **Possibilité d'imprimer un relevé de propriété pour la parcelle consultée ou pour la totalité des parcelles du propriétaire**
* Résolution d'un bogue empêchant la recherche de commune avec un nom comportant des accents ([#296](https://github.com/georchestra/cadastrapp/issues/296)).

### Bordereau parcellaire

* Correction d'un bogue qui plaçait dans certains cas la surcouche graphique de sélection de la parcelle en-dessous du fond cadastral ([#173](https://github.com/georchestra/cadastrapp/issues/173))

### Relevé de propriété

* Suppression d'une information 'ref lot' dans les propriétés bâties qui n'est pas exploitée ([#288](https://github.com/georchestra/cadastrapp/issues/288)).
* Rajout d'une information 'FP / DP' ([#282](https://github.com/georchestra/cadastrapp/issues/282)) :
  *  0 = FP = domaine privé qui figure au plan
  *  1 = DP = domaine privé ou public qui ne figure pas au plan
* Rajout d'une information sur le taux appliqué pour le ramassage des ordures ménagères ([#281](https://github.com/georchestra/cadastrapp/issues/281)). Les valeurs possibles sont « P » (taux plein) et taux réduits « RA » à « RD ».
* Rajout de l'information sur l'année de rattachement fiscal. Cette valeur correspond parfois à l'année de mutation de la parcelle ([#311](https://github.com/georchestra/cadastrapp/issues/311)).
* Mise en forme ([#284](https://github.com/georchestra/cadastrapp/issues/284)).

### Unité foncière

* Si la coche "Unité Foncière" est active dans la barre d'outils, l'affichage d'une fenêtre d'information sur une parcelle ouvre également la fenêtre d'information sur l'unité foncière. Le bouton "Sélectionner toutes les parcelles" produit dorénavant une nouvelle sélection spécifique dans la fenêtre de sélection des parcelles en la création d'un nouvel onglet nommé "UF Sélection" ([#245](https://github.com/georchestra/cadastrapp/issues/245)).


### Pour les administrateurs

* Il vous faut relancer le script de création des vues matérialisées car il y a des modifications.
* Création d'un job Quartz de suppression de tous les fichiers temporaires (donc essentiellement les fichiers des bordereaux et des relevés de propriété) par [#294](https://github.com/georchestra/cadastrapp/issues/294). Veiller à supprimer les tâches cron système que vous auriez mis en place.
* Correction des url pour le dépôt Maven ([PR 334](https://github.com/georchestra/cadastrapp/pull/334))



## v 1.3 Novembre 2016

https://github.com/georchestra/cadastrapp/tree/Cadastrapp-v1.3

### Corrections / Améliorations

* sur le relevé de propriété :
  * correction des informations concernant le revenu cadastral et les revenus imposables pour les propriétés bâties et non bâties
  * correction d'un bogue empêchant l'affichage des propriétés non bâties
  * homogénéisation des valeurs en euros affichées pour les exonérations fiscales des propriétés non bâties
  * traitement des valeurs vides pour les exonérations fiscales
  * affichage des noms des groupes et sous-groupes de culture à la place des codes
  * correction d'un bogue affectant le total du revenu cadastral des propriétés bâties en cas d'existence d'une exonération fiscale sur la parcelle

* sur la fiche d'information d'une parcelle :
  * pagination de la liste des copropriétaires : toutes les pages sont accessibles
  * mauvais formatage des dates de l'historique d'une parcelle

* infobulle : mauvais formatage des informations

### Nouvelles fonctionnalités

* Prise en compte du nom d'usage et du nom de naissance à la place du nom marital
* Dans le relevé de propriété : affichage du détail des lots d'un propriétaire dans le cas d'une copropriété

## v 1.2 Mars 2016
https://github.com/georchestra/cadastrapp/tree/cadastrapp-parent-1.2

* Amélioration générale du code
* ajout des tests unitaires
* corrections de bogues mineurs
* déplacement dans le dépôt geOrchestra https://github.com/georchestra/

## v 1.1 Janvier 2016
https://github.com/georchestra/cadastrapp/tree/Cadastrapp-v1.1

Corrections apportées suite au passage en phase de validation de service régulier.

## v 1.0 Novembre 2015
https://github.com/georchestra/cadastrapp/tree/Cadastrapp-v1

Première version du module cadastrapp.


