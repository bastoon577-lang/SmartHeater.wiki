# SmartHeater

## Résolution d'une problématique technique

L'intégration de panneaux solaires sur l'installation électrique de l'habitat permet une diminution certaine des coûts de factures d'électricité; à condition que l'énergie produite par les panneaux soit utilisée par l'habitat.
Bien qu'intéressant pour l'alimentation des équipements de tous les jours (box internet, VMC, frigo, etc.) ceux ci ne représentent qu'une infime part de la consommation énergétique:

`TOUT SIMPLEMENT : QUELQUES DIZAINES DE WATTS FACE A UNE INSTALLATION SOLAIRE POUVANT FOURNIR DES KILOWATTS !`

Le reste de la production solaire étant distribuée à titre gratuit (par vos soins) sur le réseau de transport d'électricité pour alimenter votre voisin (qui paye cette énergie à son fournisseur d'électricité).

<img width="771" height="656" alt="Modèle 1" src="https://github.com/user-attachments/assets/bef2c28c-98da-4fb1-8e85-9d1c0f9d44d4" />

## Principe de fonctionnement du SmartHeater

Par sa modeste contribution, ce projet permet de gommer ces aspects sur une installation solaire minimale "dépourvue d'intelligence" :
 * En consommant le maximum de l'énergie solaire disponible sur le réseau,
 * Minimisant la consommation énergétique liée au chauffe eau vis à vis du fournisseur d'électricité.

Ce projet est construit autour d'un mécanisme de pilotage ON/OFF du ballon d'eau chaude (minimisant les coûts du projet) et j'insiste sur le fait qu'il n'effectue pas de régulation de puissance de celui-ci !!!

Travaillant de paire avec le [Module TIC](https://github.com/bastoon577-lang/Module_TIC/wiki), le SmartHeater effectue l'analyse des données TIC du compteur Linky et pilote le ballon d'eau chaude dont voici quelques scenarii:

<img width="1055" height="550" alt="Comportement début de journée" src="https://github.com/user-attachments/assets/0f076923-48b3-4680-8ee6-35f9ac22c28e" />

<img width="1055" height="550" alt="Comportement fin de journée" src="https://github.com/user-attachments/assets/1fe99a25-cfd8-4ec1-8bdf-a0d7372c1d22" />

<img width="1055" height="550" alt="Comportement parasite nuage" src="https://github.com/user-attachments/assets/1760d5f3-8a34-4511-9ba5-ce9e8131cb9b" />

<img width="1055" height="550" alt="Comportement parasite habitat" src="https://github.com/user-attachments/assets/86b101d5-ed7f-46a3-9084-31837bebdf50" />

Ce mécanisme fonctionne sans communication avec les équipements de production solaire et extrapole les données issues du compteur Linky afin de minimiser l'absorption d'énergie provenant du réseau du fournisseur, pour plus d'informations consulter le [Wiki de stratégie de pilotage](https://github.com/bastoon577-lang/SmartHeater/wiki/Strat%C3%A9gie-de-pilotage).

#### Auteur : *Sébastien DALIGAULT*. 