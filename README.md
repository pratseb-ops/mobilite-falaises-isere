# Mobilité via Transitous

Widget web pour rejoindre les falaises d'escalade de l'Isère **sans voiture** : transports en commun et marche, transports en commun et vélo, vélo seul, ou à pied uniquement.

## Fonctions

- Choix de la falaise dans une liste, avec recherche tolérante aux fautes de frappe, ou adresse ou lieu libre (hameau, sommet, refuge, gare, commerce, etc.)
- Trajet aller et retour, « Partir à » ou « Arriver avant »
- Durées à pied et à vélo corrigées selon le dénivelé
- Tracé du trajet sur une carte, avec affichage en plein écran
- Signalement des sites interdits et des informations réglementaires
- Affichage adapté au téléphone et à l'ordinateur

## Installation

Tout tient dans un seul fichier, `widget.html` (HTML, CSS et JavaScript), sans clé d'accès ni serveur à installer. Copiez son contenu dans une page web, par exemple dans un bloc « HTML personnalisé » de WordPress.

La liste des falaises vient de ffmect38.fr. Pour un autre territoire, modifiez `FLUX_JSON_FALAISES` et le point de départ par défaut (`coordsFrom`) dans le fichier. Le widget transmet à Valhalla le nom de domaine de votre site (en-tête `X-Client-Id`), comme ce serveur le demande.

## Services utilisés

| Service | Rôle |
|---|---|
| [Transitous](https://transitous.org) (moteur MOTIS) | Itinéraires et horaires ([sources des données](https://transitous.org/sources/)) |
| [Valhalla](https://valhalla.github.io/valhalla/) et [OSRM](https://project-osrm.org) (serveurs FOSSGIS), [BRouter](https://brouter.de) | Tracés à vélo ; trajets à pied uniquement (Valhalla et OSRM) ; contrôle de la difficulté des sentiers (Valhalla) |
| [Open-Meteo](https://open-meteo.com) (CC BY 4.0, données Copernicus), IGN, Valhalla | Altitudes |
| [OpenStreetMap](https://www.openstreetmap.org/copyright), Plan IGN, [OpenTopoMap](https://opentopomap.org) | Fonds de carte |
| [IGN Géoplateforme](https://geoservices.ign.fr) (Base Adresse Nationale), [Photon](https://photon.komoot.io) (OpenStreetMap) | Recherche d'adresses et de lieux |
| [FFME Isère](https://ffmect38.fr) | Liste des falaises et réglementation |
| [Leaflet](https://leafletjs.com) | Affichage de la carte |
| [Tabler Icons](https://tabler.io/icons) (licence MIT) | Symboles |

Ces services ont leurs propres conditions d'utilisation. Avant de réutiliser ce widget, lisez en particulier la [politique d'usage de Transitous](https://transitous.org/api/), qui exclut les usages commerciaux.

## Limites

Les horaires dépendent des données transmises par les transporteurs : vérifiez-les avant de partir. La marche d'approche jusqu'au pied des voies n'est pas toujours comptée. Les trajets à pied peuvent emprunter des sentiers de montagne exigeants (T3, voire plus) : vérifiez leur état et leur difficulté.

## Développement

Code développé avec l'aide de [Claude](https://claude.com) (Anthropic).

## Licence

© 2026 Sébastien Prat. Code sous licence [EUPL 1.2](LICENSE) (Licence publique de l'Union européenne).
