# Réponse au message Slack de Sylvain sur l'Annexe B (draft_24)

**Date :** 8 décembre 2026
**Auteur :** AOUADI Karim
**Objet :** réponse aux neuf questions de Sylvain sur l'Annexe B draft_24, et arbitrages pris en la préparant
**Documents liés :** Annexe B draft_25 (planning de régularisation) · Note « Frais de service Uber » du 21 août 2026 · Réponse à Sylvain du 12 novembre 2026

## 1. Message de Sylvain

```
@The Accountant merci pour le draft_24. Les nouveaux comptes de TVA collectée (445710, 445720, 445730) sont codés. Il me reste neuf questions avant de coder la suite :

1. Facture arrivée en retard. L'annexe l'enregistre le jour de son arrivée (course C, le 8 janvier). Nous la passons dans une pièce de régularisation mensuelle, datée du dernier jour du mois de la course. Exemple : course du 6 janvier, facture reçue le 20 → pièce REGUL-2026-01-UBER au 31 janvier. Tu valides ?

2. Écart qui reste au 47190. Chez Uber, le relevé dépasse la commission provisoire de l'ordre de 100 à 150 k€ par mois, et aucune pièce manquante ne l'explique (supplément facturé par Uber, barème demandé à Théo). Par quelle écriture ce solde sort-il du 47190, et sur quel compte ?

3. Compte 47170. Deux points :
• Nos documents de commission ne portent que la commission, pas le chiffre d'affaires. Quel document donne le chiffre d'affaires du relevé ?
• Quels délais retiens-tu pour réclamer la pièce et pour analyser un écart (ton point 5) ?

4. Plateformes établies en France (ton point 12).
• FreeNow facture 20 % de TVA (novembre : 3 721,77 = 3 101,48 + 620,29). On la traite comme française ? Depuis quelle date, et corrige-t-on les mois passés ?
• Tu confirmes la TVA au 445860 chaque jour, et la déduction à la réception du relevé ?

5. LeCab et Allocab sans facture de commission. Leurs documents sont calculés (brut − net), sans TVA. Quelle pièce justifie la commission, et avec quelle TVA ?

6. Codes plateforme. L'annexe s'arrête à 5, puis « X ». Nous utilisons 6 pour LeCab et 8 pour Allocab (70661…, 70681…). Tu confirmes ?

7. Changement d'objet du 445710. Il portait la TVA de la commission coopérative et devient la TVA collectée à 10 %. On applique les nouveaux comptes à tout 2026 (toutes les pièces sont encore au brouillon) ?

8. Natures sans compte nommé dans l'annexe. Voici ce que nous passons aujourd'hui, à confirmer ou corriger :
• Ajustement de prix : 706{P}1 + TVA 10 %
• Frais d'annulation : 706{P}1 + TVA 10 %
• Remboursement (péage, frais) : 4671{P}0, sans TVA
• Péage à taux inconnu : TVA extraite à 20 %

9. Fleet Partners (relance). Stairling Union facture une prestation à Fleet Partners. Quelle nature, quel taux de TVA, quelle base et quel rythme pour cette facture ?
```

## 2. Réponse

```
Bonjour Sylvain,

Merci pour ces questions. Mes réponses, point par point.

*1. Facture arrivée en retard*
Non, pas de pièce datée du dernier jour du mois. La règle :
• une facture disponible à J+1 entre dans la pièce du jour ;
• une facture en retard est reprise par un service de régularisation, qui tourne chaque fin de semaine pour les courses du mois en cours, et le 10 du mois suivant pour ce qui reste du mois terminé ;
• dans tous les cas, l'écriture est datée du jour d'exécution de la prestation, jamais du jour de la régularisation ni de la fin du mois.
Ton exemple : course du 6 janvier, facture reçue le 20 → reprise le dimanche 25 janvier, écriture datée du 6 janvier. Une facture de janvier reçue le 5 février → reprise le 10 février, écriture datée du jour de la course.
Par « jour d'exécution », j'entends le jour où le chauffeur a réalisé la course (delivery_date), pas la date d'émission de la facture (issue_date) ni sa date de réception (recorded_at).
Conséquences pour le moteur : la régularisation est un marquage de l'écriture, pas une date ; il passe une écriture par jour d'exécution ; il doit pouvoir écrire dans un mois déjà déclaré. Chaque écriture tardive garde sa date d'enregistrement, pour que l'expert-comptable régularise la CA3 suivante. L'annexe est alignée dans le draft_25 (planning au § 8.2, exemple de la course C).

*2. Écart qui reste au 47190*
Mon hypothèse : ce n'est pas un écart inexpliqué, mais un forfait par course qu'Uber facture en plus des 25 %. Sur la semaine que j'ai analysée en août, l'excédent faisait 27,6 k€ pour 28 929 courses, soit environ 0,95 € par course. C'est un chiffre que j'ai calculé, pas un tarif d'Uber : le barème demandé à Théo doit le confirmer.
Avant de fixer l'écriture, j'ai une question pour toi. Aujourd'hui, la commission provisoire est la différence entre le chiffre d'affaires et le revenu d'activité du chauffeur, et elle ne contient pas ce forfait. Deux options :
• *Option A — dans le provisoire* : on ajoute le forfait à la commission provisoire de chaque course, dès l'écriture journalière (commission provisoire = CA − revenu d'activité + forfait). La charge du chauffeur et la commission coopérative sont justes dès le premier jour, et le 47190 ne porte plus que les vraies anomalies. Il faut pour cela un barème fiable, course par course.
• *Option B — au relevé* : le provisoire reste tel quel, et le forfait est enregistré à l'enregistrement du relevé de compte, puis réparti par chauffeur selon son nombre de courses (écriture E4-b : débit 62261{NOM}, crédit 47190UBER, régularisation de la commission coopérative, sans TVA). C'est plus simple à coder, mais la charge du chauffeur est corrigée chaque semaine après coup.
Laquelle est faisable de ton côté, et sous quel délai ? Ma préférence va à l'option A si le barème est fiable.
Deuxième question : le 40100UBER est-il soldé après chaque virement, ou garde-t-il un solde créditeur qui grossit ? J'en ai besoin pour savoir si Uber retient ce forfait sur ses virements. D'ici là, le solde reste au 47190 et rien n'est imputé aux chauffeurs.

*3. Compte 47170*
• Le document de commission ne suffit pas. Le chiffre d'affaires du relevé vient du relevé de paiement de la plateforme (chez Uber, l'export hebdomadaire des gains et des factures, qui se rapproche du virement). Tant qu'une plateforme ne fournit pas ce total, on ne passe pas d'écriture au 47170 : l'écart de chiffre d'affaires se contrôle par le solde du 41100 après le virement.
• Délais proposés : pièce manquante réclamée à la plateforme à la régularisation du 10 de M+1 ; écart analysé dans les 30 jours du relevé ; tout solde justifié ligne à ligne à la clôture.

*4. Plateformes établies en France*
• Oui, FreeNow se traite comme française : c'est la facture qui décide, et elle porte 20 % de TVA. On l'applique mois par mois, selon la facture de chaque mois. Peux-tu vérifier les factures FreeNow depuis janvier (entité émettrice et TVA) ? Tout 2026 étant au brouillon, on corrige les mois où la facture porte la TVA.
• Je confirme : TVA au 445860 chaque jour, hors CA3, puis déduction au 445660 à la réception de la facture, pour le montant facturé. Je fais valider la date de déduction par l'expert-comptable.

*5. LeCab et Allocab sans facture*
Un document calculé (brut − net) ne justifie ni la charge définitive, ni une déduction de TVA. La pièce attendue est une facture ou un relevé de commission émis par la plateforme : il faut les leur demander. En attendant :
• la commission calculée reste provisoire, au 40810 ;
• si la plateforme est établie en France (c'est le cas d'Allocab, à vérifier pour LeCab), le montant retenu est TTC : TVA calculée en dedans, portée au 445860, sans aucune déduction avant la facture.

*6. Codes plateforme*
Je confirme 6 pour LeCab et 8 pour Allocab, avec les journaux VT-LECAB / HA-LECAB et VT-ALLOCAB / HA-ALLOCAB. Je les ajouterai à l'annexe. À quoi sert le 7 chez vous ? Il ne reste que neuf codes possibles.

*7. Changement d'objet du 445710*
Oui, les nouveaux comptes s'appliquent à tout 2026. Il faut régénérer les pièces plutôt que renommer les comptes en place : les trois numéros permutent (ancien 445720 → 445710, ancien 445730 → 445720, ancien 445710 → 445730). Contrôle après reprise : chaque mois, le solde du 445730 est égal à celui du 44566CAE.

*8. Natures sans compte nommé*
• Ajustement de prix : 706{P}1 + TVA 10 %, confirmé, dans les deux sens. Le 7096 reste réservé aux gestes commerciaux et aux litiges.
• Frais d'annulation : 706{P}1 + TVA 10 %, confirmé, selon ce que porte la facture au client.
• Remboursement (péage, frais) : à corriger. Un péage ou un supplément refacturé au client est un accessoire de la course : 706{P}1 + TVA 10 %, comme sur la facture. Le 4671{P}0 sans TVA ne vaut que pour une somme absente de la facture client. Envoie-moi la liste de ces cas, je les qualifie un par un.
• Péage à taux inconnu : on n'extrait pas de TVA par présomption. En vente, le taux est celui de la facture client (10 %) ; s'il est illisible, la pièce part en revue humaine.

*9. Fleet Partners*
Je n'ai pas encore la réponse. J'ai besoin du contrat entre Stairling Union et Fleet Partners pour fixer la nature, le taux, la base et le rythme. Je reviens vers toi dès que je l'ai.

Bonne journée,
Karim
```

## 3. Arbitrages pris en préparant la réponse

### 3.1 Planning de régularisation (question 1)

La proposition de Sylvain (pièce mensuelle datée du dernier jour du mois) est écartée. Trois règles la remplacent :

- La pièce du jour, passée à J+1, ne contient que les courses de la veille.
- Une facture en retard est reprise par un service de régularisation : chaque fin de semaine pour les courses du mois en cours, puis le 10 du mois suivant pour ce qui reste du mois terminé.
- L'écriture est toujours datée du jour d'exécution de la prestation, c'est-à-dire le jour où le chauffeur a réalisé la course.

Calendrier des courses de janvier 2026 (Uber, semaine du lundi au dimanche) :

| Date | Régularisation | Courses reprises |
|---|---|---|
| Dimanche 4 janvier | Hebdomadaire | Courses du 1er au 4 janvier dont la pièce est arrivée en retard |
| Dimanche 11 janvier | Hebdomadaire | Courses de janvier dont la pièce est arrivée depuis le 4 |
| Dimanche 18 janvier | Hebdomadaire | Idem, depuis le 11 |
| Dimanche 25 janvier | Hebdomadaire | Idem, depuis le 18. Dernière régularisation hebdomadaire de janvier |
| Dimanche 1er février | Hebdomadaire | Courses de février seulement |
| Dimanche 8 février | Hebdomadaire | Courses de février seulement |
| Mardi 10 février | Mensuelle | Toutes les courses de janvier dont la pièce est arrivée depuis le 25 janvier. Arrêté de janvier avant la CA3 |
| Mardi 10 mars | Mensuelle | Courses de janvier dont la pièce est arrivée après le 10 février, marquées « tardives » |

Exemples :

| Course du | Facture reçue le | Reprise par |
|---|---|---|
| 6 janvier | 6 janvier | Pièce du jour du 7 janvier |
| 6 janvier | 8 janvier | Régularisation hebdomadaire du 11 janvier |
| 6 janvier | 20 janvier | Régularisation hebdomadaire du 25 janvier |
| 27 janvier | 29 janvier | Régularisation mensuelle du 10 février |
| 30 janvier | 5 février | Régularisation mensuelle du 10 février |
| 15 janvier | 2 mars | Régularisation mensuelle du 10 mars, marquée « tardive » |

Conséquences :

- La régularisation est un marquage de l'écriture, pas une date : le service passe une écriture par jour d'exécution.
- Aucun mois n'est verrouillé : le service écrit dans un mois déjà déclaré, et l'écriture garde sa date d'enregistrement.
- Le Processus d'intégration des pièces comptables (draft_4) date la régularisation du dernier jour du mois : il est à aligner.

### 3.2 Forfait Uber (question 2)

- Le montant de 0,95 € par course n'est pas un tarif communiqué par Uber. Il vient de la note du 21 août 2026 : (178 360,18 − 150 768,57) ÷ 28 929 courses = 0,954 €, sur la seule semaine du 27 juillet au 2 août.
- Sur cette même semaine, Uber a conservé environ 141 000 € sur ses encaissements, pour une facture de 178 360 €. Il n'est donc pas établi que le forfait soit retenu sur les virements, ni que la recette correspondante figure dans le chiffre d'affaires facturé.
- Décision : rien n'est imputé aux chauffeurs tant que le barème et le solde du 40100UBER après virement ne sont pas connus. Le solde reste au 47190.
- Question posée à Sylvain : intégrer le forfait à la commission provisoire (option A) ou l'enregistrer au relevé de compte (option B).

### 3.3 Annexe B draft_25

Le draft_25 intègre le planning de régularisation :

- § 8.1 : deux lignes ajoutées au tableau des temps (régularisation hebdomadaire, régularisation du 10) ;
- § 8.2 : paragraphe « Planning de régularisation », calendrier de janvier 2026, exemples, définition de la date d'exécution ;
- § 8.4 : la course C (écritures R2 et F2) est enregistrée le 11 janvier au lieu du 8 ; la course D (R5 et F5) le 18 au lieu du 15 ; l'analyse du résidu (R6 et F6) passe du 16 au 19, puisqu'elle suit l'enregistrement de la course D ;
- § 4.5 et § 8.6 : grands livres et tableaux de bouclage alignés sur ces dates ;
- § 8.15 : point 16 ajouté, « Planning de régularisation ».

Le draft_24 est archivé.

## 4. Points encore ouverts

| Point | Ce qui reste à faire |
|---|---|
| Question 2 | Barème du forfait Uber (Théo) ; solde du 40100UBER après virement ; choix entre option A et option B ; numéro du sous-compte dédié |
| Question 3 | Délais proposés (10 de M+1, 30 jours) à valider |
| Question 4 | Factures FreeNow depuis janvier ; date de déduction de la TVA à valider par l'expert-comptable |
| Question 5 | Lieu d'établissement de LeCab ; factures ou relevés de commission à demander à LeCab et à Allocab |
| Question 6 | Codes 6 (LeCab) et 8 (Allocab) à porter dans l'annexe ; usage du code 7 |
| Question 8 | Taux de 10 % sur les frais d'annulation et sur les péages refacturés à confirmer par l'expert-comptable |
| Question 9 | Contrat Fleet Partners à obtenir |
| Planning | Jour de la régularisation mensuelle ; plateformes sans relevé hebdomadaire ; course à cheval sur deux jours |
