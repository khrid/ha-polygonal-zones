# Changelog

## 2.0.0 — 2026-12-11
Premier version du fork maintenu (base : 1.1.0 de MichelGerding).

### Changement majeur / Breaking
- Les entités sont des **capteurs** (`sensor`, état = nom de la zone, ou rien hors zone) au lieu de traceurs (`device_tracker`) : le nom de zone d'un traceur (`location_name`) n'est plus pris en charge à partir de HA 2027.7. Entities are now `sensor` instead of `device_tracker`.

### Corrections / Fixed
- Une précision GPS de 0 (ex. Volvo) donnait un tampon vide : l'appareil n'était jamais dans une zone. Minimum 1 m. GPS accuracy 0 never matched any zone.
- La priorité d'une zone est lue dans `properties.priority` de chaque zone GeoJSON (elle était lue au mauvais endroit et ignorée). Zone priority read from each feature's properties.
- Lecture et écriture du fichier de zones entièrement hors de la boucle d'événements (avertissements de HA sur les E/S bloquantes). File I/O fully off the event loop.
- Écoute ciblée des seules entités suivies. Only the tracked entities are listened to.

### Dépôt / Repository
- `manifest.json` : documentation, suivi des problèmes et responsable pointent vers ce fork.
- `hacs.json` : nom corrigé, branche de développement retirée.
