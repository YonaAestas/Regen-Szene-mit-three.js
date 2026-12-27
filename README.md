# Regen-Szene mit three.js

Ein Regenwald im Regen, gebaut mit [three.js](https://threejs.org) (r147). Im moosigen Hang steckt ein Ring aus Metall,
dessen Öffnung mit flüssigem Metall gefüllt ist. Davor fließt ein Bach durchs Unterholz.

![Vorschau](vorschau.jpg)

## Was drin steckt

- **Regen:** Tropfen auf einem festen Raster (Idee von [mesq.me/rainforest](https://mesq.me/rainforest)), Spritzer genau dort, wo ein Tropfen landet, Tropfen werden vom Blätterdach abgefangen
- **Pflanzen reagieren auf Regen:** Blätter wippen, wenn sie getroffen werden, Tropfen laufen Blätter hinab, Spritzer von den Blättern
- **Wind:** feste Windrichtung, Böenfronten laufen durch den Wald, Regen kippt mit, fliegende Blätter
- **Wasser:** Bach mit Fließrichtung, Regenringe, Spiegelung des Portals
- **Licht und Luft:** volumetrischer Nebel mit Lichtstrahlen, Dunst im Blätterdach, SSAO, Tiefenschärfe, Bloom
- **Oberflächen:** nasse Rinde, Waldboden mit Höhenkarte (Parallax), Moos, Bromelien und Kletterlianen an den Stämmen
- **Portal:** flüssiges Metall mit trägen Wellen, spiegelt den Wald
- **Wetter:** klar, Regen oder Sturm (mit Blitzen); Wind normal, stark oder still; Ton (Regen, Donner, Brummen) per Web Audio

## Starten

Der Browser lädt Modelle und Texturen nicht direkt von der Festplatte, deshalb einen lokalen Server starten:

```
python3 -m http.server 8000
```

Dann `http://localhost:8000` öffnen. three.js wird von cdn.jsdelivr.net geladen.
Über GitHub Pages läuft die Szene ohne Änderungen.

## Aufbau

- `index.html`: die komplette Szene (Geometrie, Shader, Nachbearbeitung, Ton)
- `assets/`: 3D-Modelle als GLB (mit gltf-transform/meshopt komprimiert)
- `tex/`: Texturen, kachelbar gemacht; Normal-Maps und Höhenkarten daraus berechnet

## Quellen

**3D-Modelle** (Sketchfab, Lizenzen auf der jeweiligen Seite, meist CC BY 4.0; der Rock Photogrammetry Scan ist CC BY-NC 4.0):

- [Realistic Jungle Tree](https://sketchfab.com/3d-models/realistic-jungle-tree-78dc7da4047b4fff8cb83c7159f52699) von Garecra
- [Tropical Plant](https://sketchfab.com/3d-models/tropical-plant-3ee280726f1f496e9b2377d43b4cbb2d) von alint
- [Tropical Plant](https://sketchfab.com/3d-models/tropical-plant-b708719dc8f6426ab14bb2228cf63e94) von Asylum Nox
- [3D Fern - 01](https://sketchfab.com/3d-models/3d-fern-01-165f3870237f488885faf406d9deddc0) von Grand Dog Studio
- [Projet Aaron - Light Plant](https://sketchfab.com/3d-models/projet-aaron-light-plant-2321ff4d252b4fad937576846f576fa5) von artikora
- [a moss-covered rock or mossy boulder 3d model](https://sketchfab.com/3d-models/a-moss-covered-rock-or-mossy-boulder-3d-model-8f6f125fa9f646259cd621fdd92c69c8) von iGauravRajput
- [Rock](https://sketchfab.com/3d-models/rock-9365f82e332a4583901cf5bc614b9c84) von Albn
- [Mushrooms - Blue Oyster](https://sketchfab.com/3d-models/mushrooms-blue-oyster-0de8bc6c368f4870a8ece254783feeec) von Hialda Alpizar
- [Realistic Vine plants 3d model free](https://sketchfab.com/3d-models/realistic-vine-plants-3d-model-free-d7a591201b904a66a114ebb9347bc6b8) von iGauravRajput
- [Vine branch plants 3d model free](https://sketchfab.com/3d-models/vine-branch-plants-3d-model-free-80957507d8274fa7a826a0aad0355590) von iGauravRajput
- [liana](https://sketchfab.com/3d-models/liana-ee823c4c334049f9869cf95725b7cbb2) von nlyCGI
- [Hanging Pothos](https://sketchfab.com/3d-models/hanging-pothos-9b961b9aab1443a2a14b81de726e6d5f) von kemowolfpaw
- [tree broken mossy branch PBR photogrammetry Free](https://sketchfab.com/3d-models/tree-broken-mossy-branch-pbr-photogrammetry-free-d49fb529bcef4e2fbc03c4f5dd96b08f) von ScanForgeFAB
- [Rock Photogrammetry Scan (CC BY-NC 4.0)](https://sketchfab.com/3d-models/rock-photogrammetry-scan-872fa4d23b04436ba476041bae68b46d) von GSXNet
- [Mossy old tree log](https://sketchfab.com/3d-models/mossy-old-tree-log-c65a00ca4a174653beb4c59cb42b9143) von Julian Malik
- [Realistic Palm Tree Free](https://sketchfab.com/3d-models/realistic-palm-tree-free-39052ea764c945858449e699318efa53) von Next Spring
- [Xishuangbanna- Colocasia_gigantea_01](https://sketchfab.com/3d-models/xishuangbanna-colocasia-gigantea-01-8b3f41326dc34fad984cafad72f94d2c) von maxtree
- [Lake Lily Med](https://sketchfab.com/3d-models/lake-lily-med-e0a4bb88649d458793ec83aafcfe9915) von Valery.Li
- [Pond Weed](https://sketchfab.com/3d-models/pond-weed-b34ed521c5bb45ca9191b6213e1830d6) von Valery.Li
- [Banana Tree](https://sketchfab.com/3d-models/banana-tree-5cb46e64d7fc40978c3d6798017eced1) von Garecra
- [Realistic Palm Tree 4 Free](https://sketchfab.com/3d-models/realistic-palm-tree-4-free-917c18d6b2d04d33950dea6e20bc074f) von Next Spring
- [Realistic Tree 2 Free](https://sketchfab.com/3d-models/realistic-tree-2-free-2cd58e603ae542c78dd9cada46496921) von Next Spring
- [Cyatheaceae_ Ferns_a_obj](https://sketchfab.com/3d-models/cyatheaceae-ferns-a-obj-88b954b8a9ee4bed8b30545de4978c4f) von aaronamoncul212

**Texturen** (Freepik, kostenlose Lizenz mit Namensnennung):

- [Waldboden](https://www.magnific.com/free-photo/top-view-moss-ground_5272836.htm) von Freepik
- [Schlamm](https://www.magnific.com/free-photo/photo-ground-texture-pattern_199973943.htm) von Mateus Andre
- [Rinde](https://www.magnific.com/free-photo/relief-texture-brown-bark-tree-close-up_9859698.htm) von ArthurHidden
- [Moos](https://www.magnific.com/free-photo/vibrant-green-moss-textured-rock-surface_426434143.htm) von muhammad.abdullah
- [Beton](https://www.magnific.com/free-photo/texture-old-concrete-wall-background_5458593.htm) von Freepik
- [Blatt](https://www.magnific.com/free-photo/closeup-green-leaf_3469450.htm) von rawpixel.com
- Metall: „Grunge metal texture“ von Freepik (ID 950984)

Alles andere (Blätterdach, Lianen, Helikonien, Beeren, Regen, Wasser, Portal) ist prozedural im Code gebaut.
