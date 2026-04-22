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

L'injection sur le réseau électrique est donc indirectement visible par l'image de la valeur PAPP.

| Column 1 | Column 2 | Column 3 |
|:-------- |:--------:| --------:|
| Left     | Center   | Right    |



