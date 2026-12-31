# Ventes d'un commerce de détail

Tableaux de bord Power BI sur 9 mois de ventes simulées, inspirées d'un magasin au Sénégal

> Projet réalisé sur un jeu de données simulé, inspiré d'un commerce de détail au Sénégal.

![Vue d'ensemble](images/vue-densemble.png)

## En bref

- **L'épicerie vend le plus, mais les boissons rapportent le plus** : 20 % du CA et 26 % de la marge.
- **Mai est le meilleur mois**, avec une hausse des ventes avant la Tabaski.
- **Le samedi est le jour le plus fort**, avec un pic de fréquentation entre 18 h et 20 h.

| Indicateur | Valeur |
|---|---|
| Chiffre d'affaires (CA) | 23 988 825 FCFA |
| Marge | 4 636 055 FCFA |
| Taux de marge | 19,3 % |
| Panier moyen | 2 999 FCFA |

## Questions

1. Comment évoluent les ventes d'un mois à l'autre ?
2. Quels produits et catégories se vendent le mieux ?
3. Quels jours et quelles heures sont les plus forts ?
4. Quels produits sont les plus rentables ?
5. Quelles actions recommander au magasin ?

## Démarche

1. **Nettoyage dans Power Query**
   - 40 prix écrits « 500 FCFA » convertis en nombres
   - 25 quantités négatives corrigées (erreurs de signe)
   - 45 lignes de ventes en double et 1 produit en double supprimés
   - modes de paiement et catégories uniformisés, 154 paiements vides classés « Non renseigné »
2. **Modèle en étoile** : une table de ventes reliée aux tables produits et calendrier
3. **Mesures DAX** : CA, marge, taux de marge, panier moyen, nombre de tickets, évolution mensuelle
4. **Contrôle des résultats** : une page du rapport sert à vérifier les totaux
5. **Rapport** : vue d'ensemble, produits, périodes, zoom sur mai

Exemples de mesures :

```dax
Marge = SUMX(ventes, ventes[quantite] * (ventes[prix_unitaire] - RELATED(produits[cout_achat])))

CA mois précédent = CALCULATE([CA], PREVIOUSMONTH(calendrier[Date]))

Évolution CA = DIVIDE([CA] - [CA mois précédent], [CA mois précédent])
```

## Résultats

### Produits

Le jus de bissap est le produit qui rapporte le plus de marge. L'huile végétale 1 L a le plus gros CA, mais un taux de marge de 10,8 % seulement.

![Produits](images/produits.png)

### Périodes

Le samedi est le jour le plus fort. Les tickets sont les plus nombreux entre 18 h et 20 h.

![Périodes](images/periodes.png)

### Zoom sur mai

Les ventes montent avant la Tabaski, ce qui soutient l'hypothèse d'un effet de la fête sans la prouver.

![Zoom sur mai](images/zoom-mai.png)

## Recommandations

- **Mettre les boissons en avant** à l'entrée et près de la caisse, car leur taux de marge (24,8 %) est presque le double de celui de l'épicerie (13,1 %).
- **Préparer la Tabaski** : commander l'huile et la moutarde 2 à 3 semaines avant, puis prévoir des livraisons rapprochées d'oignons et de pommes de terre.
- **Garder l'huile, le riz et le sucre** malgré leur faible marge : 86 % des tickets qui en contiennent comprennent aussi un autre produit.
- **Renforcer l'équipe** le samedi et entre 18 h et 20 h.

## Limites

- Données simulées : les conclusions ne s'appliquent pas à un vrai magasin.
- Certains effets, comme la hausse avant la Tabaski, ont été intégrés à la simulation.
- 9 mois seulement : pas de comparaison annuelle possible.
- La marge ne tient pas compte du loyer, des salaires ni des autres charges.

## Données

Période : du 1er janvier au 30 septembre 2026. Montants en francs CFA (FCFA).

**ventes.csv** : une ligne par produit vendu

| Colonne | Description |
|---|---|
| id_ligne | Numéro de la ligne de vente |
| id_ticket | Numéro du ticket (un ticket peut avoir plusieurs lignes) |
| date | Date de la vente (année-mois-jour) |
| heure | Heure de la vente |
| id_produit | Code du produit, lien avec produits.csv |
| quantite | Nombre d'unités vendues |
| prix_unitaire | Prix de vente appliqué ce jour-là |
| mode_paiement | Espèces, Wave, Orange Money ou Crédit client |

**produits.csv** : une ligne par produit

| Colonne | Description |
|---|---|
| id_produit | Code du produit |
| nom_produit | Nom du produit |
| categorie | Catégorie |
| prix_vente | Prix de vente de référence |
| cout_achat | Coût d'achat unitaire, supposé constant |

Les fichiers CSV sont fournis **avant nettoyage**, avec leurs erreurs.

## Ouvrir le rapport

1. Télécharger `rapport/ventes.pbix`.
2. L'ouvrir avec Power BI Desktop (gratuit, sous Windows).
3. Pour actualiser les données, modifier le chemin des fichiers CSV dans **Transformer les données > Paramètres de la source de données**.

## Outils

Power BI Desktop, Power Query, DAX, Git, GitHub

## Auteur

[Mamadou Senghor](https://github.com/MamadouSenghor)
