[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

# Analyse exergétique des unités de récupération de chaleur (WHRU) des turbines à gaz G05-GW-23-01 et 02 des compresseurs de gaz booster (Excel), Rhourde-Nouss

**Centre de traitement du gaz naturel de Rhourde-Nouss, sud-est de l'Algérie**

<p align="center">
  <img src="Images/figure1_whru_schematic.png" alt="Vue schématique des unités de récupération de chaleur G05-GW-23-01 et 02" width="900">
  <br>
  <em>Figure 1 : Unités de récupération de chaleur G05-GW-23-01 et 02 des compresseurs de gaz booster, vue schématique (hors échelle).</em>
</p>

## Table des matières

- [Aperçu](#aperçu)
- [Méthode](#méthode)
- [Résultats clés](#résultats-clés)
- [Pourquoi la répartition de UA est importante](#pourquoi-la-répartition-de-ua-est-importante)
- [Figures](#figures)
- [Outils](#outils)
- [Compétences](#compétences)
- [Remarques](#remarques)

## Aperçu
Analyse exergétique d'une installation composée de deux unités de récupération de chaleur (WHRU) qui récupèrent la chaleur des gaz d'échappement des turbines des compresseurs de gaz booster dans une installation centrale de traitement (CPF) du gaz naturel.

Le rendement exergétique d'une WHRU de turbine à gaz est calculé à partir des exergies du gaz et de l'huile évaluées rangée par rangée sur les 15 rangées du modèle. Deux configurations de profil de température sont comparées pour montrer comment l'hypothèse de modélisation modifie l'emplacement et l'ampleur de la destruction d'exergie.

## Méthode
- Exergies du gaz et de l'huile calculées pour chacune des **15 rangées** du modèle.
- Deux configurations comparées :
  - **Profil de température linéaire :** augmentation linéaire de la température de l'huile et diminution linéaire de celle des gaz d'échappement entre les entrées et les sorties de l'unité.
  - **Répartition de UA :** UA, températures et pressions propres à chaque rangée.
- Destruction d'exergie (ΔĖ<sub>destruction</sub>) et rendement exergétique (η<sub>ex</sub>) évalués pour chaque rangée, avec la part cumulée de la destruction d'exergie totale.

## Résultats clés
- **Rendement exergétique :** η<sub>ex</sub> = **56,899 %**, avec **2,825 MW** d'exergie détruite (identique pour les deux configurations, qui partagent les mêmes états d'entrée et de sortie).
- **Distribution de la destruction d'exergie :**

| Configuration | Part de la destruction dans les 3 premières rangées | Part cumulée atteinte |
|---|---|---|
| Répartition de UA (UA propre à chaque rangée) | 50,31 % | 92,05 % à la rangée 9 |
| Profil de température linéaire | 27,80 % | 90,38 % à la rangée 12 |

## Pourquoi la répartition de UA est importante
Un profil de température linéaire entre les entrées et les sorties des deux courants impose la même charge thermique à chaque rangée (12436 kW / 15 = **829 kW**). L'écart de température entre le gaz et l'huile diminue d'environ 403 K à l'extrémité chaude à environ 35 K à l'extrémité froide ; pour transférer une charge constante, UA devrait donc passer d'environ **2,1 kW/K** à la première rangée à environ **17,9 kW/K** à la dernière, soit un facteur d'environ 8, alors que les rangées installées ont un UA presque uniforme, d'environ 4 à 6 kW/K. Cela n'est pas physiquement possible, car UA est fixé par la géométrie et les coefficients de film de chaque rangée, et non par le profil de température imposé à l'unité. La répartition de UA utilise le UA propre à chaque rangée ; la charge thermique par rangée décroît ainsi d'environ 1,7 MW à la première rangée à environ 0,2 MW à la dernière, et elle montre que la destruction d'exergie se concentre dans les premières rangées de l'unité (18,8 % dans la première rangée contre 9,5 % avec le profil linéaire), alors que le profil linéaire la répartit sur beaucoup plus de rangées.

## Figures

<p align="center">
  <img src="Images/figure2_row_by_row_comparison.png" alt="Comparaison rangée par rangée des profils de température linéaire et de répartition de UA, du rendement exergétique et de la destruction d'exergie" width="900">
  <br>
  <em>Figure 2 : Comparaison rangée par rangée des profils de température linéaire et de répartition de UA, du rendement exergétique (η<sub>ex</sub>) et de la destruction d'exergie (ΔĖ<sub>destruction</sub>).</em>
</p>

<p align="center">
  <img src="Images/figure3_combined_comparison.png" alt="Comparaison combinée rangée par rangée des profils de température linéaire et de répartition de UA, du rendement exergétique et de la destruction d'exergie" width="900">
  <br>
  <em>Figure 3 : Comparaison combinée rangée par rangée des profils de température linéaire et de répartition de UA, du rendement exergétique (η<sub>ex</sub>) et de la destruction d'exergie (ΔĖ<sub>destruction</sub>).</em>
</p>

Les graphiques OriginLab combinés montrent l'importance d'utiliser un UA propre à chaque rangée (répartition de UA) plutôt qu'un profil de température linéaire entre les entrées et les sorties des deux courants. Le profil linéaire impose une charge thermique constante de 829 kW à chaque rangée, ce qui exigerait que UA varie d'un facteur d'environ 8 le long de l'unité, ce qui n'est pas physiquement possible pour la géométrie installée.

## Outils
Microsoft Excel: Calculs

Veusz: Graphiques Scientifiques

## Compétences
Analyse exergétique - Rendement exergétique - Destruction d'exergie - Modélisation et analyse d'une unité de récupération de chaleur

## Remarques

Les données d'entrée sont anonymisées ; aucune donnée confidentielle de l'installation ou du fournisseur n'est incluse.

*Ce dépôt n'est qu'un aperçu de quelques résultats du modèle développé sous Excel (aucun classeur n'est joint).*
