# Projet d’Adaptation et d’Optimisation de Firmware UEFI pour MPC1445 Atom

## Contexte
Ce projet a pour but d’explorer, comprendre et adapter un firmware UEFI open source (notamment Tianocore EDK II) afin de le personnaliser au maximum pour le PC portable Polaroid MPC1445 Atom. L’objectif est d’alléger le firmware en ne conservant que les modules nécessaires, d’améliorer les performances au démarrage, et de maîtriser le processus d’amorçage du système (notamment Debian).

Ce travail s’inscrit dans un cadre pédagogique et pratique, en phase avec une formation universitaire en mathématiques et informatique, et en parallèle d’un autre projet multi-boot pour machine HP ProDesk.

## Objectifs

- Étudier le code source complet d’un firmware UEFI open source.
- Configurer et compiler un firmware adapté pour l’architecture spécifique MPC1445 Atom.
- Réduire la taille et la complexité du firmware en supprimant les modules inutiles.
- Améliorer la vitesse et la stabilité du démarrage du système.
- Acquérir une expertise avancée en langage C et développement bas niveau.
- Documenter les étapes, obstacles et solutions pour un partage open source.

## Organisation du projet

- **Code source firmware** : Clone du dépôt Tianocore EDK II sur GitHub.
- **Scripts de build** : Fichiers et scripts pour configurer, compiler et tester le firmware.
- **Documentation** : Guides d’installation des outils, explications techniques, notes d’analyse.
- **Tests** : Utilisation d’émulateurs (QEMU) puis tests sur matériel réel.
- **Versionning** : Gestion Git pour suivre toutes les modifications et expérimentations.

## Étapes principales

1. Préparation de l’environnement de développement (outils, dépendances).
2. Clonage et exploration du dépôt EDK II.
3. Compilation du firmware pour architecture x86_64.
4. Étude et adaptation des modules/fonctionnalités (désactivation, ajout).
5. Tests en environnement émulé puis matériel.
6. Documentation continue des découvertes et ajustements.
7. Interaction et inspiration du projet multi-boot HP ProDesk.

## Prérequis

- Connaissances de base en Linux, Git et langage C.
- Matériel compatible MPC1445 Atom pour tests réels.
- Environnement Debian ou similaire pour développement.

---

