# Comptabilité analytique et auxiliaire dans une coopérative d’activité et d’emploi

Synthèse structurée de notre échange — 16 décembre 2026.

## 1. Principe de la comptabilité analytique

La comptabilité générale identifie la nature des opérations ; la comptabilité analytique permet de les rattacher à un entrepreneur, une activité, un véhicule, un secteur ou un régime de commission. Un seul plan comptable général peut servir à tous les entrepreneurs salariés.

| Compte général | Entrepreneur | Crédit HT |
|---|---|---:|
| 706100 | Pierre | 1 000 € |
| 706100 | David | 2 000 € |
| 706100 | Sylvain | 3 000 € |
| **Total** | | **6 000 €** |

Le journal conserve les trois lignes ; la balance générale présente un solde de 6 000 € pour le compte 706100. La balance analytique restitue le détail individuel.

Dans une CAE, le suivi doit également couvrir le bilan individuel et le résultat de chaque activité économique autonome (notamment article R7331-5 du Code du travail). Le résultat, la trésorerie attribuée et la trésorerie disponible sont des notions distinctes.

## 2. Auxiliarisation et analytique

L’auxiliarisation peut servir au suivi individuel des entrepreneurs. Elle est techniquement distincte de l’analytique. Trois architectures ont été évoquées : subdivisions de comptes généraux, champ auxiliaire transversal si le logiciel le permet, ou compte de liaison individualisé. Un compte de tiers ne doit constater une dette ou une créance que si celle-ci existe réellement.

| Mécanisme | Fonction |
|---|---|
| Comptabilité générale | Nature comptable |
| Comptabilité auxiliaire | Suivi individuel et lettrage selon les comptes |
| Analytique multiaxe | Qualification des lignes |
| Moteur de gestion | Commissions et régularisations |

Sur le compte 411, l’auxiliaire client doit identifier le client facturé ; le chauffeur doit être identifié séparément si nécessaire.

## 3. Exemple : cinq ventes d’un chauffeur

Hypothèses : Pierre, compte 706100, cinq factures distinctes, montants HT, TVA de 10 %. Les comptes sont illustratifs ; l’exigibilité de la TVA dépend du régime applicable.

| Facture | HT | TVA | TTC |
|---|---:|---:|---:|
| F001 | 1 000 | 100 | 1 100 |
| F002 | 2 000 | 200 | 2 200 |
| F003 | 3 000 | 300 | 3 300 |
| F004 | 4 000 | 400 | 4 400 |
| F005 | 5 000 | 500 | 5 500 |
| Total | 15 000 | 1 500 | 16 500 |

### Journal des ventes (en euros)

| Pièce | Compte | Analytique | Débit | Crédit |
|---|---|---|---:|---:|
| F001 | 411000 | PIERRE | 1100 | |
| F001 | 706100 | PIERRE | | 1000 |
| F001 | 445710 | PIERRE | | 100 |
| F002 | 411000 | PIERRE | 2200 | |
| F002 | 706100 | PIERRE | | 2000 |
| F002 | 445710 | PIERRE | | 200 |
| F003 | 411000 | PIERRE | 3300 | |
| F003 | 706100 | PIERRE | | 3000 |
| F003 | 445710 | PIERRE | | 300 |
| F004 | 411000 | PIERRE | 4400 | |
| F004 | 706100 | PIERRE | | 4000 |
| F004 | 445710 | PIERRE | | 400 |
| F005 | 411000 | PIERRE | 5500 | |
| F005 | 706100 | PIERRE | | 5000 |
| F005 | 445710 | PIERRE | | 500 |
| Total | | | 16 500 | 16 500 |

### Balance générale

| Compte | Débit | Crédit |
|---|---:|---:|
| 411000 | 16 500 | |
| 706100 | | 15 000 |
| 445710 | | 1 500 |

## 4. TVA et relevé individuel

Si le logiciel accepte l’analytique sur les comptes de bilan, la TVA peut être individualisée. Exemple : vente de 1 000 € HT à 20 %, achat de 300 € HT à 20 % : TVA facturée 200 €, TVA déductible 60 €, quote-part nette 140 €, sous réserve d’exigibilité et de déductibilité. Après encaissement de 1 200 €, paiement fournisseur de 360 € et règlement de la quote-part de TVA de 140 €, la trésorerie attribuée est de 700 €.

La déclaration de TVA reste celle de la coopérative. Les écritures de liquidation et de paiement doivent être ventilées ou rapprochées pour éviter les doubles comptes.

### Exemple de relevé de résultat mensuel

| Désignation | Montant |
|---|---:|
| Ventes HT | 5 000 € |
| Fournitures | -800 € |
| Contribution interne | -500 € |
| Salaire brut | -2 000 € |
| Charges patronales | -800 € |
| Résultat analytique | 900 € |
| Report antérieur | 3 200 € |
| Solde cumulé | 4 100 € |

Ce solde ne constitue pas automatiquement une dette exigible envers l’entrepreneur. La contribution interne doit être neutralisée au niveau global de la coopérative.

## 5. Commissions à taux flottants

L’analytique seule ne calcule pas les commissions. Il faut conserver l’assiette, le taux provisoire, le taux définitif, la référence de vente et les régularisations.

| Facture | HT | Taux définitif | Provisoire (10 %) | Définitif | Régularisation |
|---|---:|---:|---:|---:|---:|
| F001 | 1 000 | 10 % | 100 | 100 | 0 |
| F002 | 2 000 | 8 % | 200 | 160 | -40 |
| F003 | 3 000 | 12 % | 300 | 360 | +60 |
| Total | 6 000 | 10,33 % effectif | 600 | 620 | +20 |

Un registre auxiliaire provisoire permet de suivre les montants en attente et les régularisations par facture. Les taux peuvent dépendre du contrat, de la nature de la vente, des tranches cumulées, des encaissements ou d’une régularisation périodique. Les comptes provisoires de gestion ne doivent pas créer artificiellement des charges, produits ou dettes dans les comptes sociaux.

## 6. Analytique multidimensionnelle

Une même ligne de 1 000 € peut être affectée à 100 % à Pierre, à Transport, à Nantes et à un régime de commission. Ce sont quatre lectures de la même opération, pas 4 000 € de chiffre d’affaires.

Dans un même axe, une ventilation entre Pierre (60 %) et David (40 %) représente respectivement 600 € et 400 €.

## 7. Modèle de données : où se trouve l’affectation ?

**Le compte général et le compte auxiliaire portent éventuellement des règles par défaut ; la ligne d’écriture porte l’affectation effective.**

```text
AXE_ANALYTIQUE 1 ─── N COMPTE_ANALYTIQUE
                            │ 1
                            │ N
                     AFFECTATION_ANALYTIQUE
                            │ N
                            │ 1
                     LIGNE_ECRITURE
                       │         │
                       N         N
                       │         │
                       1         1
                COMPTE_GENERAL  COMPTE_AUXILIAIRE
```

Une écriture possède plusieurs lignes. Une ligne peut posséder plusieurs affectations analytiques, et un compte analytique peut être utilisé sur plusieurs lignes (relation N:N via la table de liaison).

## 8. Création d’un compte analytique étape par étape

### Étape 1 — Créer les axes

Table `AXE_ANALYTIQUE` : identifiant, code, libellé.

| ID | Code | Libellé |
|---|---|---|
| 01 | ENT | Entrepreneurs |
| 02 | ACT | Activités |
| 03 | COM | Régimes de commission |
| 04 | GEO | Secteurs |
| 05 | VEH | Véhicules |

### Étape 2 — Créer les comptes analytiques

Table `COMPTE_ANALYTIQUE` : identifiant unique, identifiant axe, code, libellé, statut actif.

| ID | Axe | Code | Libellé |
|---|---|---|---|
| 1001 | ENT | ES001 | Pierre |
| 1002 | ENT | ES002 | David |
| 1003 | ENT | ES003 | Sylvain |
| 2001 | ACT | ACT001 | Transport |
| 2002 | ACT | ACT002 | Livraison |
| 3001 | COM | COM001 | Commission fixe |
| 3002 | COM | COM002 | Commission flottante |
| 4001 | GEO | GEO001 | Nantes |
| 4002 | GEO | GEO002 | Rennes |
| 5001 | VEH | VEH001 | Véhicule 1 |
| 5002 | VEH | VEH002 | Véhicule 2 |

### Étape 3 — Conserver le plan comptable général indépendant

Table `COMPTE_GENERAL` : identifiant, numéro, libellé. Exemples : 706100 Transport, 706200 Livraison, 606100 Carburant (subdivision illustrative), 615000 Entretien, 445710 TVA collectée, 445660 TVA déductible, 411000 Clients, 512000 Banque.

### Étape 4 — Paramétrer les axes autorisés ou obligatoires

Table `PARAMETRAGE_AXE_COMPTE_GENERAL`.

| Compte | Entrepreneur | Activité | Commission | Secteur | Véhicule |
|---|---|---|---|---|---|
| 706100 | Obligatoire | Obligatoire | Obligatoire | Facultatif | Facultatif |
| 706200 | Obligatoire | Obligatoire | Obligatoire | Facultatif | Facultatif |
| 606100 | Obligatoire | Facultatif | Non | Non | Obligatoire |
| 615000 | Obligatoire | Facultatif | Non | Non | Obligatoire |
| 445710 | Obligatoire | Facultatif | Non | Non | Non |
| 512000 | Selon opération | Non | Non | Non | Non |

### Étape 5 — Paramétrer les valeurs par défaut

Table `PARAMETRAGE_ANALYTIQUE_AUXILIAIRE`.

| Auxiliaire | Axe | Valeur |
|---|---|---|
| PIERRE | ENT | ES001 |
| PIERRE | GEO | GEO001 |
| PIERRE | VEH | VEH001 |
| PIERRE | COM | COM002 |
| DAVID | ENT | ES002 |
| DAVID | GEO | GEO002 |
| DAVID | VEH | VEH002 |
| DAVID | COM | COM001 |

Table `PARAMETRAGE_ANALYTIQUE_GENERAL` : 706100 → ACT001 ; 706200 → ACT002.

### Étape 6 — Saisir ou importer une écriture

| ID ligne | Compte | Entrepreneur | Débit | Crédit |
|---|---|---|---:|---:|
| 10001 | 411000 | Pierre | 1 100 | |
| 10002 | 706100 | Pierre | | 1 000 |
| 10003 | 445710 | Pierre | | 100 |

### Étape 7 — Générer les affectations effectives

Table `AFFECTATION_ANALYTIQUE` : identifiant, identifiant ligne, identifiant compte analytique, montant, pourcentage.

| ID | Ligne | Compte analytique | Montant | Ventilation |
|---|---|---|---:|---:|
| 01 | 10002 | 1001 Pierre | 1 000 | 100 % |
| 02 | 10002 | 2001 Transport | 1 000 | 100 % |
| 03 | 10002 | 3002 Flottante | 1 000 | 100 % |
| 04 | 10002 | 4001 Nantes | 1 000 | 100 % |
| 05 | 10002 | 5001 Véhicule 1 | 1 000 | 100 % |

### Étape 8 — Exploiter les axes

Pour les cinq ventes de Pierre, si les factures F001, F002 et F004 concernent VEH001, et F003 et F005 concernent VEH002, le résultat est : Pierre 15 000 €, Transport 15 000 €, commission flottante 15 000 €, VEH001 7 000 €, VEH002 8 000 €. Ne pas additionner les axes entre eux.

## 9. Automatisation : moteur de règles

Une table générique `REGLE_AFFECTATION_ANALYTIQUE` peut remplacer les tables de correspondance séparées.

Champs : id_regle, id_compte_general (facultatif), id_compte_auxiliaire (facultatif), id_axe, id_compte_analytique, pourcentage, priorité, date_debut, date_fin, condition complémentaire, actif.

| Général | Auxiliaire | Axe | Affectation | Priorité |
|---|---|---|---|---:|
| 706100 | Tous | Activité | Transport | 10 |
| Tous | Pierre | Entrepreneur | ES001 | 10 |
| Tous | Pierre | Secteur | Nantes | 10 |
| 706100 | Pierre | Commission | Régime A | 20 |
| 706200 | Pierre | Commission | Régime B | 20 |

Processus :

1. Identifier le compte général, l’entrepreneur et le contexte de la ligne.
2. Rechercher les règles actives à la date de l’opération.
3. Appliquer les règles compatibles, axe par axe.
4. Résoudre les conflits par priorité ; signaler les conflits non résolus.
5. Vérifier les axes obligatoires et les ventilations à 100 % dans chaque axe intégralement ventilé.
6. Enregistrer les affectations effectives avec la référence de la règle appliquée.
7. Conserver l’historique ; une modification de règle ne doit pas reclasser automatiquement les anciennes opérations.
8. Produire les relevés individuels et rapprocher les totaux de la comptabilité générale.

Le taux de commission effectif et ses régularisations doivent être conservés séparément des catégories analytiques. Une règle de taux n’est pas une ventilation analytique.

## 10. Saisie et logiciels comptables

Dans Pennylane, les familles et catégories analytiques correspondent au principe des axes et comptes analytiques. Dans QuadraCompta, la notion de centre analytique est utilisée. Les menus, possibilités d’affectation sur les comptes de bilan, cumul d’axes, import et export doivent être vérifiés selon la version et l’abonnement.

L’interface de saisie peut présenter plusieurs colonnes analytiques ou une fenêtre de ventilation. Le système peut préremplir les valeurs selon le compte général et l’entrepreneur, avec modification contrôlée au niveau de la ligne.

Documentation Pennylane évoquée dans l’échange :

- https://help.pennylane.com/fr/articles/64139-creer-des-familles-de-categories
- https://help.pennylane.com/fr/articles/806819-creer-et-gerer-des-categories-analytiques
- https://help.pennylane.com/fr/articles/18645-analyser-les-comptes-avec-les-categories-analytiques

## 11. Contrôles et limites

- Vérifier les affectations de bilan, TVA, banque, créances et dettes.
- Reprendre les soldes analytiques pertinents à l’ouverture.
- Contrôler les écritures sans affectation et la concordance par axe.
- Préserver le lettrage des véritables tiers et la confidentialité des entrepreneurs.
- Distinguer résultat, trésorerie et sommes exigibles.
- Ne pas sommer plusieurs axes indépendants.
- Conserver les taux historiques et tracer les régularisations.

Le modèle présenté est une proposition conceptuelle pour un système automatisé, pas le schéma interne vérifié de Quadra ou Pennylane. Les règles, numéros de comptes et taux sont illustratifs et doivent être validés selon les pratiques de la coopérative et avec son expert-comptable.

## Conclusion

Créer un compte analytique consiste à créer une valeur dans un référentiel indépendant, à définir éventuellement des règles de préaffectation, puis à rattacher cette valeur aux lignes d’écritures effectives. L’auxiliarisation existante peut être conservée et complétée par plusieurs axes et un moteur de calcul des commissions.
