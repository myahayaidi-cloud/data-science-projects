# Mare de Dan Doutchi (Tahoua, Niger) — Dynamique de l'eau et bassin versant par télédétection

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![GEE](https://img.shields.io/badge/Google%20Earth%20Engine-OK-green)

Suivi 2017–2025 de la mare sahélienne de Dan Doutchi (Bagaroua, Tahoua, Niger)
par Sentinel-2, CHIRPS et trois MNT (Copernicus GLO-30, NASADEM, ALOS AW3D30).

**Auteur** : YAHYA IDI Mahaman Laouali — Hydrogéologue, analyse de données géospatiales.

## Points clés
- ~740–790 ha d'eau quasi permanente ; max mensuel ~975–1 080 ha sauf 2023 (~700 ha).
- Pluie JJAS 2023 = 329 mm (identique à 2021) mais remplissage très différent → la pluie seule n'explique pas.
- Bassin versant COP30 : 306,6 km² ; NASADEM : 69,6 km² ; ALOS : 95,2 km².
  Recouvrement commun : 42 km² seulement → forte dépendance au MNT.
- Occupation du sol (Dynamic World) : arbustes 26,5 → 45,8 % (2021→2025), à confirmer.

## Données
| Donnée | Source | Nature |
|---|---|---|
| Sentinel-2 L2A | Copernicus / GEE | Observation |
| JRC GSW | JRC | Dérivé Landsat |
| CHIRPS | UCSB CHC | Estimation ~5 km |
| MNT 30 m | OpenTopography | Modèles |
| Dynamic World | Google | Classification auto |
| Limites / localités | geoBoundaries, GeoNames, Natural Earth | Référence |

### Carte de localisation (Niger → Tahoua → Bagaroua → mare), fonds Natural Earth + geoBoundaries
![Carte de localisation](figures/fig01_localisation.png)

### Série eau / pluie
![Série eau et pluie](figures/fig02_serie_eau_pluie.png)

### Trois bassins versants selon le MNT
![Bassins 3 MNT](figures/fig03_bassins_3mnt.png)

### Carte HAND du bassin COP30
![Bassins HAND](figures/fig04_hand.png)

### Barres empilées 2021 vs 2025 (arbustes / sol nu / arbres / végétation inondée)
![Occupation du sol](figures/fig05_occupation_sol.png)

### Vue 3D du bassin (matplotlib 3D ou PyVista)
![Vue 3D du bassin](figures/fig06_vue3d.png)

### Planche 3×3 d'images Sentinel-2 (une par année, même emprise)
![Planche 3×3 d'images Sentinel-2](figures/fig07_planche_sentinel2.png)

### GIF animé 2017–2025 de la mare
![GIF animé](figures/fig08_animation.gif)

## Reproduire
```bash
pip install -r requirements.txt
# Colab : ajouter le secret OPENTOPO_KEY, autoriser GEE