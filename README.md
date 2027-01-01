# Trouver de l'E85

Page web gratuite pour trouver une station de superéthanol E85 en France : autour de soi, dans une zone de la carte ou le long d'un trajet.

**Ouvrir l'outil :** https://bolinette67.github.io/trouver-e85/

La page est dans `index.html` et les enseignes dans `enseignes.json`. Aucune installation ni clé.

## Services utilisés

- Stations et prix : [data.economie.gouv.fr](https://data.economie.gouv.fr)
- Enseignes : fichier `stations_name.json` de [hass-prixcarburant](https://github.com/Aohzan/hass-prixcarburant) (licence Apache 2.0), remis en forme dans `enseignes.json`, complété par OpenStreetMap via Overpass
- Cartes : [OpenFreeMap](https://openfreemap.org) (données OpenStreetMap) et Plan IGN
- Recherche de lieux : Nominatim et IGN
- Itinéraires et détours : [OSRM](https://project-osrm.org)

L'adresse du domicile est gardée uniquement dans le navigateur de l'appareil.

Appli installée sur Android : elle apparaît dans le menu « Partager », pour lancer un trajet vers un lieu partagé depuis Google Maps.

La position et les lieux saisis sont envoyés à ces services pour faire la recherche. Les réglages restent sur l'appareil.
