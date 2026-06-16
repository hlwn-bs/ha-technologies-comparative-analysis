# Analyse comparative — Technologies de haute disponibilité réseau

## Contexte

Durant mon stage technicien réseau (BUT R&T), j'ai été chargé d'étudier et de comparer quatre technologies de redondance réseau (vPC, LACP, VSF, VSX) afin d'aider l'équipe à formaliser des recommandations de déploiement selon le contexte. Ce document restitue cette analyse.

## Objectif

Donner une grille de décision claire : quelle technologie utiliser, dans quel contexte, avec quels compromis.

## Tableau comparatif

| Technologie | Couche / Constructeur | Mécanisme | Avantage clé | Point de vigilance |
|---|---|---|---|---|
| **vPC** | Cœur de réseau, Cisco Nexus | Deux switches physiques apparaissent comme un seul switch logique vis-à-vis d'un hôte tiers | Élimine le blocage de port lié au STP, double la bande passante utile | Sensible à la synchronisation peer-link/keepalive ; une désynchronisation peut couper la connectivité |
| **LACP** | Couche accès, multi-constructeur (norme 802.3ad) | Agrégation de plusieurs liens physiques en un canal logique | Redondance + équilibrage de charge, simple à mettre en œuvre | Nécessite une configuration cohérente des deux côtés (mode actif/passif) |
| **VSF** | Couche accès, Aruba | Stacking physique de switches via liens DAC, un maître pilote l'ensemble | Administration simplifiée, vue unique | Dépendance forte aux versions de firmware ; bascule moins fine qu'avec un plan de contrôle indépendant |
| **VSX** | Couche accès/distribution, Aruba | Deux switches indépendants avec synchronisation partielle du plan de contrôle | Rolling upgrade sans coupure, pas de fusion totale des configurations | Demande une compréhension fine de la gestion distribuée des VLANs et du risque de split-brain |

## Grille de décision

**Pour le cœur de réseau, entre deux châssis Cisco** : vPC s'impose — c'est le standard du marché pour ce cas d'usage, avec un écosystème de documentation et de support mature.

**Pour relier des switches d'accès, indépendamment du constructeur** : LACP est le choix par défaut, normé et simple à auditer.

**Pour simplifier l'administration d'un parc Aruba homogène, sans besoin de mise à jour sans coupure** : VSF est suffisant et plus simple à opérer qu'une solution à plan de contrôle distribué.

**Pour un environnement Aruba nécessitant des mises à jour de firmware sans interruption de service** : VSX devient nécessaire malgré sa complexité de gestion supérieure — c'est le compromis architecture/disponibilité qui justifie cette complexité.

## Méthodologie de l'analyse

Chaque technologie a été testée dans un environnement de simulation (EVE-NG) puis, pour le VSF, dans un déploiement réel sur deux switches physiques. Les tests ont inclus des scénarios de panne volontaire (coupure de lien, redémarrage d'un membre) pour observer le comportement réel de bascule et le temps de convergence, plutôt que de se fier uniquement à la documentation constructeur.

## Ce que j'ai appris

Une grille de décision technique n'a de valeur que si elle est construite à partir de tests réels et pas seulement de fiches techniques constructeur — la documentation officielle ne reflète pas toujours fidèlement le comportement réel en cas de défaillance partielle ou de désynchronisation.

## Stack

`Cisco Nexus` `Aruba CX` `vPC` `LACP` `VSF` `VSX` `EVE-NG`
