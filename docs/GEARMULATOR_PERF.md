# Reprise des mesures Gearmulator 2.2.28

## Comparaisons

| Comparaison | Builds Release ARM64 |
|---|---|
| Mise à jour du moteur | Gearmulator 2.2.20 (référence `04f49fd`), puis 2.2.28 (`22c5429`), avec 4 096 trames et SDK MPC 1.1 |
| Capacité des files DSP | 2.2.28 à 4 096, 2 048 et 32 768 trames, avec les mêmes correctifs Linux et la même skin |
| Affinité des DSP | Même binaire 2.2.28 à 4 096 trames, avec l'affinité actuelle puis `NR_NOSPREAD=1` |

Le défaut à 4 096 trames sert de référence pour le candidat à 2 048. La variante à 32 768 isole l'économie déjà introduite par la réduction des files. `NR_NOSPREAD` évalue la concurrence entre instances, car le réglage actuel place les DSP et le MC68331 de chaque instance sur les mêmes trois cœurs rapides.

## Vérifications locales

La sonde Windows x64 instancie deux DSP simulés par instrument. Elle transfère 100 000 trames par file exercée et répète quatre fois la création et la destruction d'une paire d'instances. Les valeurs ci-dessous proviennent du dernier cycle.

| Trames par file | Mémoire privée vide | Une instance | Deux instances | Après retrait | Pic du working set |
|---|---:|---:|---:|---:|---:|
| 32 768 | 892 Kio | 83 508 Kio | 166 116 Kio | 896 Kio | 169 224 Kio |
| 4 096 | 848 Kio | 11 192 Kio | 21 536 Kio | 852 Kio | 24 940 Kio |
| 2 048 | 892 Kio | 6 076 Kio | 11 252 Kio | 896 Kio | 14 760 Kio |

Le coût marginal de la seconde instance baisse de 70,57 Mio de 32 768 à 4 096 trames, puis de 5,05 Mio à 2 048. Les trois tailles passent les vérifications d'ordre et de destruction. Les tests Windows de `RingBuffer`, du sémaphore et de `SharedAudioReducer` passent également. Les chiffres de mémoire portent sur la sonde de files.

Le sémaphore SPSC de Gearmulator 2.2.28 notifie le consommateur en attente une fois le bloc entier disponible. La référence le notifiait à chaque crédit manquant. Dans le microbanc Windows, l'attente se termine après réception des 64 crédits pour chacun des 4 000 blocs et chacun des quatre passages par version. La variation du temps CPU entre passages empêche de conclure sur le gain. Voir `build/gearmulator-perf/semaphore-ab.log`.

Le banc `test/bench.cpp` donne le nombre de trames et l'empreinte du signal stéréo flottant. Il permet de comparer trois rendus hors ligne de même durée pour chaque capacité avec le ROM en place. Les trois tailles compilent avec ce banc.

Les quatre paquets Release ARM64 passent la validation stricte du SDK 1.1. Les scripts, binaires et journaux locaux sont dans `build/gearmulator-perf/`. Le mode local `run-device.py verify-local` vérifie les ELF et les paquets, puis écrit les empreintes dans `build/gearmulator-perf/artifacts.sha256`. Les ZIP de référence Gearmulator sont dans `build/gearmulator-update/`.

## Essais MPC à lancer après accord

Le dispositif repéré est un MPC One Gen 2, ARM64, noyau `6.18.44-imb-2026-08-10-rt6`, build système `20261106132031`. Relever la version du logiciel MPC, la charge de fond, la température et les fréquences avant la comparaison. Garder le même ROM, les mêmes banques, le même projet et la même skin pour les comparaisons moteur et files.

| Cas | Essai et critères |
|---|---|
| `PERF-01`, `PERF-02` | Banc autonome Release à 44,1 kHz et 128 trames. Échauffement de 2 s. Comparer repos avec et sans callbacks, accord tenu et changements de presets sur une et deux instances. Alterner l'ordre des builds. Répéter à deux instances avec et sans affinité DSP, puis prolonger la charge à 30 s. Relever CPU en pourcentage d'un cœur, CPU par groupe de threads, p99 et maximum du temps MIDI et rendu dans le pilote, échéance de 2,90 ms, nombre de dropouts par instance, attaque et RMS. Un CPU plus bas avec des trames manquantes ne constitue pas un gain. |
| `LIF-01`, `LIF-02`, `CNT-01` | En hôte SDK sur l'appareil, mesurer le pic de chargement, l'état avec une puis deux instances après audio audible, la survie d'une instance quand l'autre ferme, le retrait final à chaud et le relevé après 60 s. Relever RSS, PSS, pages verrouillées et hugetlb, threads, descripteurs et mappings du binaire. Vérifier la libération après un chargement sans ROM. Dans l'application, refaire après des démarrages comparables, skin fermée puis ouverte, avec relevé séparé du cache de la skin. |
| `AUD-01`, `AUD-03`, `AUD-04` | En hôte SDK, jouer la même note avant et après pause et après passage à 48 kHz, vérifier le RMS et les dropouts, puis restaurer l'état. Comparer trois empreintes par capacité sur le rendu direct du moteur à 48 kHz. En cas d'écart, regarder la variation entre deux répétitions du même build puis comparer les formes d'onde et les attaques. |
| `AUD-05` | Dans l'Arrangeur de l'application MPC, rendre la piste vers une nouvelle piste audio. Avec la source coupée, vérifier le placement, les notes, le niveau stéréo, la durée et la fin du clip. Sauvegarder, rouvrir le projet et vérifier à nouveau la lecture de la piste rendue. |
| État et compatibilité | Relire un état sauvegardé pendant le test et un projet d'une version antérieure si un exemplaire est disponible. Vérifier le preset, les valeurs éditées, le rappel du son, les Q-Links et la lecture après suppression de l'autre instance. |

Après accord, le banc `run-device.py` peut transférer ses fichiers dans un dossier dédié sous `/tmp` et réutiliser le ROM référencé par l'installation. Les phases `setup`, `cpu`, `affinity`, `regression`, `memory` et `ring` enregistrent leurs journaux localement. Les manipulations dans l'application nécessitent un projet de test et un mode de chargement identifié avant d'essayer les variantes.

## Couverture des changements en cours

Les paquets de la comparaison des files, produits avant les changements d’éditeur et d’affinité par défaut, sont identifiés par le SHA-256 de leur module ARM64. Le module 2.2.28 à 4 096 trames est `8baea13d08d93ecc385a8a670cecbf10f7f7629d48a9c079b2f6135d59d6e25e`, celui à 2 048 trames `0bf503391eb3e1f85cc1cd284728370d8a4f55dc37e3987602429087edaddc2a` et celui à 32 768 trames `1e4b74847374d236904c5edc7db9fb7d1c7d6e6a0a28771450b959fda51aec2f`.

| Cas | Statut | Vérification |
| --- | --- | --- |
| AUD-01 / PAR-02 | Non exécuté sur le candidat | Dans l’hôte, envoyer des notes sur plusieurs canaux, éditer un CC depuis la MPC et vérifier le son et la valeur de la partie A. Les journaux de comparaison de files ne couvrent pas ce correctif. |
| PERF-01 | Non exécuté sur le candidat | Comparer le masque hérité et `NR_SPREAD=1` avec une et deux instances, mêmes blocs, charge et firmware. Vérifier les décrochages avant de comparer le CPU. |
| AUD-05 | Non exécuté sur le candidat | Relancer le rendu dans l’Arrangeur et vérifier la piste audio, source coupée, après réouverture. |
