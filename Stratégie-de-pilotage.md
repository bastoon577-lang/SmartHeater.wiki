## Extrapolation des données

Bien que le concept soit simple, il réside néanmoins une énorme problématique; en effet, le SmartHeater ne peut se fier qu'aux données TIC issues du module TIC, et extrapoler celles-ci.

Donnant accès à la consommation de l'habitat vis à vis du fournisseur, les données TIC exploitables sont:
 * PAPP, la puissance apparente soutirée sur le réseau,
 * IINST, l'intensité instantanée soutirée sur le réseau.

`Ces données renseignent de l'énergie prélevée sur le réseau pour l'habitat, mais ne renseignent pas de l'énergie injectée sur le réseau`

Pour faire simple:

> Si la consommation de l'habitat (tout équipements confondus) consomme 1500 VA,
>
> Si les panneaux solaires fournissent une puissance de 1000 VA,
>
> Alors le compteur Linky va fournir le reste et la valeur PAPP prendra 500 VA $(1500-1000)$.

En revanche:

> Si la consommation de l'habitat (tout équipements confondus) consomme 1500 VA,
>
> Si les panneaux solaires fournissent une puissance de 3000 VA,
>
> Alors une injection sur le réseau aura lieue et la valeur PAPP prendra 0 VA.

Rappelons ici que seules les valeurs du bornier TIC Linky sont utilisables dans ce concept, et impose que :
 * La puissance fournie par les panneaux solaires est inexploitable,
 * Seule la valeur de PAPP est exploitable,
 * L'injection sur le réseau électrique n'est visible que par l'image de la valeur PAPP, lorsque celui-ci est à 0.

Extrapolons des données issues du TIC Linky :

| IINST | PAPP | Remarques |
|:--------:|:--------:|:-------- |
| 0 | 100    | Consommation des équipements électrique de l'habitat |
| 0 | 50     | Des équipements se sont mis à l'arrêt ou la puissance solaire a augmentée |
| 1 | 240    | Des équipements se sont mis en marche ou la puissance solaire a diminuée |
| 2 | 480    | Des équipements se sont mis en marche ou la puissance solaire a diminuée |
| 0 | 0    | Des équipements se sont mis à l'arrêt ou la puissance solaire a augmentée |
| 0 | 0    | Des équipements se sont mis à l'arrêt ou la puissance solaire a augmentée |
| ... | ...    | ... |
| 0 | 0    | L'installation solaire à pris le relais, une consommation nulle dans l'habitat est peu probable autant de temps |

## Stratégie de pilotage

La stratégie consiste à extrapoler la donnée PAPP issue du bornier TIC Linky puis d'effectuer le pilotage de l'alimentation du ballon d'eau chaude.
Pour se faire, le SmartHeater à besoin des données suivantes:
 * Puissance en W (équivalent en VA) du ballon d'eau chaude,
 * Seuil acceptable d'absorption solaire (en %).

L'algorithme est construit autour du pseudo-code suivant:
```
    papp[] -> Tableau de 60 éléments initialisés
    x -> Index courant dans la table papp

    Une fois par seconde:
        papp[x] <- PAPP (issue du Linky)
        x <- x+1
        papp_moy <- Moyenne_Glissante(papp[])
        Si papp_moy = 0 :
            Commuter le ballon (ON)
        Si papp_moyen > SEUIL :
            Décommunisation du ballon (OFF)
```

Une profondeur de 60 éléments sur la table papp[] permet l'établissement d'une moyenne glissante sur 1 minute (1 élément/seconde).


#### Auteur : *Sébastien DALIGAULT*. 