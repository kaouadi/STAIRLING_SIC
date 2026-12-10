# Réponse au message Slack de Sylvain sur l'Annexe B (draft_24)

**Date :** 9 décembre 2026 (remplace la version du 8 décembre : point 2 aligné sur l'Annexe B draft_26, calcul du chiffre d'affaires du relevé Uber précisé au point 3)
**Auteur :** AOUADI Karim
**Objet :** réponse aux neuf questions de Sylvain sur l'Annexe B draft_24, et arbitrages pris en la préparant
**Documents liés :** Annexe B draft_25 (planning de régularisation) · Annexe B draft_26 (frais supplémentaires d'Uber, règle du virement) · Note « Frais de service Uber » du 21 août 2026 · Réponse à Sylvain du 12 novembre 2026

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
• une facture en retard est reprise par un service de régularisation, qui tourne chaque fin de semaine pour les courses du mois en cours, et le 10 de chaque mois pour les mois terminés de l'année en cours ;
• dans tous les cas, l'écriture est datée du jour d'exécution de la prestation, jamais du jour de la régularisation ni de la fin du mois.
Ton exemple : course du 6 janvier, facture reçue le 20 → reprise le dimanche 25 janvier, écriture datée du 6 janvier. Une facture de janvier reçue le 5 février → reprise le 10 février, écriture datée du jour de la course.
Par « jour d'exécution », j'entends le jour où le chauffeur a réalisé la course (delivery_date), pas la date d'émission de la facture (issue_date) ni sa date de réception (recorded_at).
Conséquences pour le moteur : la régularisation est un marquage de l'écriture, pas une date ; il passe une écriture par jour d'exécution ; il doit pouvoir écrire dans un mois déjà déclaré. Chaque écriture tardive garde sa date d'enregistrement, pour que l'expert-comptable régularise la CA3 suivante. L'annexe est alignée dans le draft_26 (planning au § 8.2, exemple de la course C).
Lien vers l'Annexe B draft_26 : https://docs.google.com/document/d/1oZpoLFLMQ8t858NHGiFkkW4v3So0Zh14/edit?usp=drive_link&ouid=101655933122700222503&rtpof=true&sd=true

*2. Écart qui reste au 47190*
Cet écart correspond à des frais supplémentaires qu'Uber facture en plus des 25 %, et que nous n'avons pas encore identifiés. À titre d'exemple, sur la semaine que j'ai analysée en août, ils faisaient 27,6 k€ pour 28 929 courses, soit environ 0,95 € par course. Ce calcul n'est donné qu'à titre d'exemple : ce n'est pas un tarif d'Uber, et il ne sert pas de base aux écritures. Le barème demandé à Théo doit dire ce que sont ces frais.
Aujourd'hui, la commission provisoire est la différence entre le chiffre d'affaires et le revenu d'activité du chauffeur, et elle ne contient pas ces frais. Le draft_26 de l'annexe (§ 8.3, et exemple des quatre courses au § 8.4) les provisionne à part, dans deux comptes créés pour Uber : le 40820UBER, compte des frais supplémentaires provisoires en attente de relevé (racine 4082), et la charge 62281{NOM}.
• *Chaque jour* : l'écriture journalière ajoute à la commission provisoire les frais supplémentaires de chaque chauffeur, soit son nombre de courses multiplié par un montant par course. Débit 62281{NOM}, crédit 40820UBER, avec la TVA autoliquidée (445200 et 44566UE), au journal HA-UBER (écritures R1-b et R2-b). Ces frais viennent en déduction de la base de la commission coopérative.
• *Au relevé* : le 40810UBER et le 40820UBER sont soldés ensemble contre le 40100UBER. Seul l'écart qui subsiste passe au 47190UBER (écriture R3-b).
• *Après analyse* : si cet écart résiduel correspond à des frais supplémentaires, il est réparti par chauffeur selon son nombre de courses et imputé au 62281{NOM}, avec régularisation de la commission coopérative (écriture E6).
Le montant par course est un paramètre de la plateforme, à arrêter par la DAF. Tant qu'il n'est pas arrêté, il est nul : rien n'est imputé aux chauffeurs et l'écart reste au 47190UBER, comme aujourd'hui.
Première question : ce traitement est-il faisable de ton côté, et sous quel délai ?
Deuxième question : j'ai besoin de savoir si Uber retient vraiment ces frais sur ses virements. Peux-tu me donner, pour quelques semaines récentes :
• le chiffre d'affaires de la semaine, le montant du relevé de compte et le virement reçu ;
• le solde du 40100UBER et celui du 41100UBER après le virement.
Dis-moi aussi comment le moteur répartit le virement entre ces deux comptes. La règle du draft_26 (§ 8.5, « Virement différent du relevé », écriture E7) : la créance 41100UBER est soldée en entier, et le 40100UBER est débité de la retenue réelle, soit la créance moins le virement reçu. L'écart reste au 40100UBER, sans produit ni charge.

*3. Compte 47170*
• Le document de commission seul ne suffit pas : il faut un total de chiffre d'affaires qui vienne de la plateforme. Chez Uber, ce total se calcule à partir du montant de TVA indiqué au relevé de compte : chiffre d'affaires HT = TVA ÷ 10 %, et chiffre d'affaires TTC = HT + TVA. Tant qu'une plateforme ne fournit pas de quoi établir ce total, on ne passe pas d'écriture au 47170 : l'écart de chiffre d'affaires se contrôle par le solde du 41100 après le virement.
• Délais proposés : pièce manquante réclamée à la plateforme à la régularisation du 10 de M+1 ; écart analysé dans les 30 jours du relevé ; tout solde justifié ligne à ligne à la clôture.

*4. Plateformes établies en France*
• Oui, FreeNow se traite comme française : c'est la facture qui décide, et elle porte 20 % de TVA. On l'applique mois par mois, selon la facture de chaque mois. Peux-tu vérifier les factures FreeNow depuis janvier (entité émettrice et TVA) ? Tout 2026 étant au brouillon, on corrige les mois où la facture porte la TVA.
• Je confirme : TVA au 445860 chaque jour, hors CA3, puis déduction au 445660 à la réception de la facture, pour le montant facturé. Je fais valider la date de déduction par l'expert-comptable.

*5. LeCab et Allocab sans facture*
Le compte provisoire 40810 existe parce que nous calculons la commission nous-mêmes, par différence entre le chiffre d'affaires et le revenu d'activité du chauffeur. Ce calcul n'est pas une pièce du fournisseur : il ne justifie ni la charge définitive, ni une déduction de TVA. Quand la plateforme nous facture sa commission, il n'y a plus rien à provisionner.
• *Allocab* nous fournit deux séries de pièces : les factures de vente aux clients, qu'elle émet en notre nom comme mandataire de facturation, et ses factures d'achat pour la commission. Les factures de vente alimentent le journal VT-ALLOCAB, les factures d'achat le journal HA-ALLOCAB.
• Si la facture d'achat est disponible à J+1, elle entre dans l'écriture journalière, sans compte provisoire : débit 62267{NOM} (commission HT) et 445660 (TVA déductible), crédit 40100ALLOCAB (TTC). Ni le 40810ALLOCAB ni le 445860 ne sont utilisés. Si elle arrive plus tard, on provisionne comme pour FreeNow (point 4), puis on solde à réception.
• Exemple : 110,00 € TTC de courses (100,00 HT + 10,00 de TVA), facture de commission de 24,00 € TTC (20,00 HT + 4,00 de TVA). Commission coopérative : (100,00 − 20,00) × 15 % = 12,00 €. Virement attendu : 110,00 − 24,00 = 86,00 €, qui solde le 41100ALLOCAB et le 40100ALLOCAB.
• Le calcul par différence reste utile comme contrôle. J'ai constaté des écarts sur ces factures : on enregistre la facture telle qu'elle est, sans écriture d'ajustement, et l'écart avec le calcul part en revue. Une facture fausse se corrige par un avoir ou une facture rectificative d'Allocab. Un virement différent du total des factures suit la règle du point 2 (l'écart reste au 40100ALLOCAB).
• *LeCab* : il faut lui demander par écrit une facture ou un relevé de commission. En attendant, la commission calculée reste provisoire, au 40810LECAB, sans aucune déduction de TVA. Si LeCab est établie en France (à vérifier), le montant retenu est TTC : TVA calculée en dedans, portée au 445860, hors CA3, puis virée au 445660 à réception de la facture. Si elle est établie à l'étranger, on autoliquide, comme pour Uber.
Le draft_26 de l'annexe est complété (§ 8.3, « Origine de la commission provisoire », écritures A1 et A2). Deux questions : à quel rythme recevez-vous les factures d'achat d'Allocab, et quel taux de TVA portent-elles ?

*6. Codes plateforme*
Je confirme 6 pour LeCab. Pour Allocab, je retiens le 7 et non le 8, pour ne pas sauter de numéro : il ne reste que neuf codes possibles. Les journaux sont VT-LECAB / HA-LECAB et VT-ALLOCAB / HA-ALLOCAB. Les comptes Allocab sont donc à renuméroter (70681… devient 70671…) ; tout 2026 étant au brouillon, cela se fait en régénérant les pièces. Les deux codes sont dans le draft_26 (§ 2.1). Si le 7 est déjà utilisé chez vous, dis-le-moi avant de renuméroter.

*7. Changement d'objet du 445710*
Oui, les nouveaux comptes s'appliquent à tout 2026. Il faut régénérer les pièces plutôt que renommer les comptes en place : les trois numéros permutent (ancien 445720 → 445710, ancien 445730 → 445720, ancien 445710 → 445730). Contrôle après reprise : chaque mois, le solde du 445730 est égal à celui du 44566CAE.

*8. Natures sans compte nommé*
• Ajustement de prix : 706{P}1 + TVA 10 %, confirmé, dans les deux sens. Le 7096 reste réservé aux gestes commerciaux et aux litiges.
• Frais d'annulation : 706{P}1 + TVA 10 %, confirmé, selon ce que porte la facture au client.
• Remboursement (péage, frais) : à corriger. Un péage ou un supplément refacturé au client est un accessoire de la course : 706{P}1 + TVA 10 %, comme sur la facture. Le 4671{P}0 sans TVA ne vaut que pour une somme absente de la facture client. Envoie-moi la liste de ces cas, je les qualifie un par un.
• Péage à taux inconnu : on n'extrait pas de TVA par présomption. En vente, le taux est celui de la facture client (10 %) ; s'il est illisible, la pièce part en revue humaine.

*9. Fleet Partners*
Ce point dépend de l'expert-comptable : c'est lui qui fournira le schéma adapté (nature de la prestation, taux de TVA, base et rythme de facturation). Je te le transmets dès que je l'ai.

Bonne journée,
Karim
```

## 3. Arbitrages pris en préparant la réponse

### 3.1 Planning de régularisation (question 1)

La proposition de Sylvain (pièce mensuelle datée du dernier jour du mois) est écartée. Trois règles la remplacent :

- La pièce du jour, passée à J+1, ne contient que les courses de la veille.
- Une facture en retard est reprise par un service de régularisation : chaque fin de semaine pour les courses du mois en cours, puis le 10 de chaque mois pour les mois terminés. La régularisation mensuelle s'applique à tous les mois de l'année en cours : le 10 mars, elle reprend aussi bien les courses de janvier que celles de février.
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

### 3.2 Frais supplémentaires d'Uber (question 2)

- Vocabulaire : les « frais supplémentaires » désignent les autres frais qu'Uber facture en plus des 25 % et qui ne sont pas encore identifiés. La note du 21 août 2026 les interprétait comme un forfait par course ; ce n'est pas confirmé.
- Le montant de 0,95 € par course est donné à titre d'exemple : ce n'est pas un tarif communiqué par Uber, et il ne sert pas de base aux écritures. Il vient de la note du 21 août 2026 : (178 360,18 − 150 768,57) ÷ 28 929 courses = 0,954 €, sur la seule semaine du 27 juillet au 2 août.
- Sur cette même semaine, Uber a conservé environ 141 000 € sur ses encaissements, pour une facture de 178 360 €. Il n'est donc pas établi que ces frais soient retenus sur les virements, ni que la recette correspondante figure dans le chiffre d'affaires facturé.
- Trois options ont été examinées : intégrer les frais supplémentaires à la commission provisoire (option A) ; les enregistrer au relevé de compte (option B) ; les intégrer au provisoire, puis constater au relevé l'écart supplémentaire (option C).
- Décision du 9 décembre : l'option C, avec des comptes séparés. Les frais sont provisionnés chaque jour au 40820UBER par le débit du 62281{NOM}, soldés au relevé avec le 40810UBER, et l'écart résiduel passe au 47190UBER (Annexe B draft_26, § 8.3 ; écritures R1-b, R2-b, R3-b et R5-b du § 8.4 ; écriture E6 du § 8.5).
- Le montant par course est un paramètre arrêté par la DAF. Tant qu'il n'est pas arrêté, il est nul : rien n'est imputé aux chauffeurs tant que le barème et la retenue réelle d'Uber ne sont pas connus.
- Hypothèses à valider : la provision journalière plutôt qu'au relevé ; la déduction des frais de la base de la commission coopérative ; l'autoliquidation de leur TVA ; le numéro 62281.
- Virement différent du relevé : la créance 41100UBER est soldée en entier et le 40100UBER est débité de la retenue réelle ; l'écart reste au 40100UBER, sans produit ni charge (draft_26, § 8.5, écriture E7). Un solde créditeur est une position d'attente, à expliquer par Uber ; son traitement à la clôture relève de l'expert-comptable.
- Questions posées à Sylvain : faisabilité et délai ; chiffre d'affaires, relevé, virement et soldes du 40100UBER et du 41100UBER sur quelques semaines ; répartition du virement par le moteur.

### 3.3 Chiffre d'affaires du relevé Uber (question 3)

- Le chiffre d'affaires du relevé Uber se calcule à partir du montant de TVA indiqué au relevé de compte : chiffre d'affaires HT = TVA ÷ 10 %, et chiffre d'affaires TTC = HT + TVA.
- C'est ce total qui est comparé au chiffre d'affaires enregistré au fil de la semaine, et dont l'écart est porté au 47170UBER.
- Limite : le calcul suppose que toute la TVA du relevé est au taux de 10 %. Une ligne à 20 % (parrainage, publicité) doit en être exclue avant de diviser.

### 3.4 Annexe B draft_25

Le draft_25 intègre le planning de régularisation :

- § 8.1 : deux lignes ajoutées au tableau des temps (régularisation hebdomadaire, régularisation du 10) ;
- § 8.2 : paragraphe « Planning de régularisation », calendrier de janvier 2026, exemples, définition de la date d'exécution ;
- § 8.4 : la course C (écritures R2 et F2) est enregistrée le 11 janvier au lieu du 8 ; la course D (R5 et F5) le 18 au lieu du 15 ; l'analyse du résidu (R6 et F6) passe du 16 au 19, puisqu'elle suit l'enregistrement de la course D ;
- § 4.5 et § 8.6 : grands livres et tableaux de bouclage alignés sur ces dates ;
- § 8.15 : point 16 ajouté, « Planning de régularisation ».

Le draft_24 est archivé.

### 3.5 Annexe B draft_26

Le draft_26 ajoute au draft_25 :

- les comptes 40820UBER (frais supplémentaires provisoires, racine 4082) et 62281{NOM} (§ 2.2, § 3, § 4.3 et § 8.3) ;
- § 8.3 : principe des frais supplémentaires autres d'Uber (constat, décision, traitement au relevé, portée) ;
- § 8.4 : les frais sont intégrés aux écritures journalières de l'exemple des quatre courses, pour 1,00 € par course à titre d'illustration (R1-b, R2-b), soldés au relevé (R3-b) et repris pour la course D (R5-b) ; le relevé passe à 43,00 €, le virement à 111,00 € et la commission coopérative à 14,55 € ; grands livres du § 4.5 et bouclage du § 8.6 alignés ;
- § 8.5 : écriture E6 (écart résiduel qualifié de frais supplémentaires) et sous-section « Virement différent du relevé » (écriture E7) ;
- § 9.1 : renvoi à la règle du virement ;
- § 2.1 : codes plateformes 6 (LeCab) et 7 (Allocab), avec leurs journaux. Sylvain utilisait le 8 pour Allocab : le 7 est retenu pour ne pas sauter de numéro ;
- § 8.3 : sous-section « Origine de la commission provisoire — plateforme qui facture sa commission ». Le 40810 tient à la méthode de calcul (chiffre d'affaires moins revenu d'activité) ; une plateforme qui adresse une facture d'achat, comme Allocab, est enregistrée directement au 40100 (écritures A1 et A2) ; renvoi au § 4.4 ;
- § 8.15 : points 17 (frais supplémentaires d'Uber), 18 (virement différent du relevé), 19 (codes plateformes 6 et 7), 20 (conformité des comptes 622 au plan comptable général) et 21 (plateforme qui facture sa commission, Allocab).

Le draft_25 est archivé.

## 4. Points encore ouverts

| Point | Ce qui reste à faire |
|---|---|
| Question 2 | Nature et barème des frais supplémentaires d'Uber (Théo) ; retenue réelle d'Uber sur plusieurs semaines (soldes du 40100UBER et du 41100UBER) ; montant par course à arrêter par la DAF ; hypothèses du draft_26 à valider (base de la commission coopérative, TVA, compte 62281) ; traitement à la clôture d'un solde créditeur du 40100UBER |
| Question 3 | Délais proposés (10 de M+1, 30 jours) à valider ; vérifier que la TVA du relevé Uber est entièrement au taux de 10 % |
| Question 4 | Factures FreeNow depuis janvier ; date de déduction de la TVA à valider par l'expert-comptable |
| Question 5 | Allocab : rythme d'émission, taux de TVA et détail par chauffeur des factures d'achat ; nature et montant des écarts constatés sur ces factures, seuil de mise en revue ; mandat de facturation écrit à retrouver ; LeCab : lieu d'établissement, facture ou relevé de commission à demander par écrit ; règle de déduction de la TVA (facture obligatoire, délai au 31 décembre de la deuxième année) à confirmer par l'expert-comptable |
| Question 6 | Codes 6 (LeCab) et 7 (Allocab) portés dans l'annexe draft_26 ; vérifier que le 7 n'est pas déjà utilisé dans le moteur, puis renuméroter Allocab du 8 au 7 |
| Question 8 | Taux de 10 % sur les frais d'annulation et sur les péages refacturés à confirmer par l'expert-comptable |
| Question 9 | Schéma comptable de la facture à Fleet Partners à obtenir de l'expert-comptable (nature, taux de TVA, base, rythme), puis à transmettre à Sylvain |
| Planning | Jour de la régularisation mensuelle ; sort d'une pièce arrivée après la fin de l'année (la régularisation mensuelle ne couvre que l'année en cours) ; plateformes sans relevé hebdomadaire ; course à cheval sur deux jours |
