# earthworm_detector

Projet de détection de l'activité des vers de terre dans le sol par écoute acoustique.

## Équipe

- [FERLY Alvaro] – [conception du PCB mère, affichage sonar]
- [HAJJI LAMOURI Abdelmoughit] – [étude physique d'un capteur piézoélectrique]
- [OUSSADI Mebarek] – [choix des capteurs piézoélectriques, conception de la chaîne d'acquisition]

## Contexte et objectif

Les vers de terre jouent un rôle clé dans la santé des sols, en effet, c'est un bon indicateur de la cultivabilité d'une terre, utile pour les agriculteurs par exemple. Mais ils sont difficiles à observer sans perturber leur milieu. Certaines études montrent qu'il est possible de les détecter en écoutant les vibrations produites par leurs déplacements dans le sol à haute fréquence (10 kHz à 100 kHz).

L'objectif de ce projet est de concevoir un dispositif, non invasif, capable de détecter ces vibrations et, à terme, d'indiquer la présence ou l'activité de vers de terre dans le sol.

Le projet ce divise en 3 grandes parties, la chaîne d'acquisition, qui capte et traite le signal, le microcontrôleur qui analyse le signal et un affichage de type sonar.

## Sources scientifiques

Ce projet s'appuie sur les travaux suivants :

1. *Listening to earthworms burrowing and roots growing*, Scientific Reports (Nature)
   https://www.nature.com/articles/s41598-018-28582-9
2. *The use of Ecoacoustics to monitor soil ecology: a critical review with reference to earthworm*
   https://bsssjournals.onlinelibrary.wiley.com/doi/10.1111/ejss.70229

## Matériel

### Capteurs piézoélectriques

| Référence | Type | Caractéristiques | Dimensions |
|---|---|---|---|
| **B59070Z0285D121** | Disque de capteur à ultrasons | 285 kHz | Ø 7 mm × 0,195 mm |
| **MPABT-486-RC** | Élément piézoélectrique avec fils | 9 kHz | Ø 12 mm × 0,21 mm |

Les deux capteurs ont des fréquences de résonance très différentes (ultrasons vs audible), ce qui permet de comparer leur sensibilité aux vibrations produites par les vers.

### Électronique

- Carte électronique (PCB) avec microcontrôleur
- Chaîne d'acquisition

## Principe de fonctionnement

1. Le capteur piézoélectrique est placé au contact du sol (ou d'un support en contact avec le sol).
2. Les vibrations générées par les déplacements des vers déforment le capteur, qui produit une faible tension.
3. Le signal est amplifié et filtré par la carte électronique.
4. Le microcontrôleur numérise le signal (ADC) et l'analyse.
5. L'écran affiche le résultat sous la forme d'un sonar.

## Avancement

- [x] Recherche bibliographique
- [x] Choix des capteurs piézoélectriques
- [x] Conception du PCB avec microcontrôleur
- [ ] Étage d'amplification et filtrage
- [ ] Acquisition et traitement du signal
- [ ] Tests en laboratoire
- [ ] Analyse des résultats

## Pistes d'amélioration

- Comparer les deux capteurs et choisir le plus adapté
- Améliorer l'isolation contre le bruit ambiant
- Détecter automatiquement le signal des vers (classification)
