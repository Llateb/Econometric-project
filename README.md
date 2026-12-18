# Les déterminants des créations d'entreprises par département

Projet personnel d'économétrie réalisé en Licence 3 Économie-Gestion à l'Université Paris Nanterre (2025-2026).

## La question

En 2024, Paris compte près de 101 000 créations d'entreprises, contre 777 pour la Lozère. Pourquoi de tels écarts ?

**Problématique :** quels facteurs socio-économiques expliquent les disparités du nombre de créations d'entreprises entre les départements français ?

## Les données

Un jeu de données construit à partir de plusieurs sources INSEE, pour 97 départements (2022-2024) :

- créations d'entreprises (variable expliquée)
- marché du travail : chômage, taux d'emploi, tension
- richesse : niveau de vie médian
- démographie : population, densité, croissance
- tissu productif : intensité en PME, établissements
- structure sectorielle et parc de logements

## La méthode

Trois régressions MCO, chacune corrigeant une limite de la précédente :

1. un modèle de base ;
2. une correction de la multicolinéarité (diagnostic VIF) ;
3. une spécification log-log avec erreurs robustes HC1.

Tests utilisés : VIF, Breusch-Pagan (hétéroscédasticité), Durbin-Watson.

Outils : Python pour l'estimation, LaTeX (Overleaf) pour la rédaction.

## Ce qu'on retient

Le modèle final explique **87,4 %** de la variance du logarithme des créations. Quatre déterminants ressortent :

- la densité de population (effet négatif) ;
- la tension sur le marché du travail (effet positif, signe d'un entrepreneuriat de nécessité) ;
- la part des résidences principales (effet positif) ;
- le nombre d'établissements, le déterminant le plus robuste.

Limites : ce sont des corrélations, pas des effets causaux. Une suite logique serait un modèle en données de panel ou par variables instrumentales.

## Fichiers

| Fichier | Contenu |
|---|---|
| `Rapport.pdf` | Le rapport complet (32 pages) |

Autrice : Lilou LATEB
