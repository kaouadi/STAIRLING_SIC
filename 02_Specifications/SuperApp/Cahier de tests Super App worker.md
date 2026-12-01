# Cahier de tests Super App worker

Nov 13, 2026 · @Guillaume P

## Périmètre et règles de lecture

Ce cahier couvre l'app worker : Connexion, Onboarding, Wallet, Profile, Activités. Les stories Linear en Done ou To test sont couvertes, et les bugs ouverts sont rejoués en non-régression. Pour Connexion, Onboarding, Profile et Activités, les stories en Backlog ou Todo et les CA du Value Board pas encore livrés sont aussi couverts, marqués À la livraison. MySam, Adyen, Stairwork, Stairfleet et les tickets techniques sont hors périmètre.

**Source des critères d'acceptation**

| Marqueur | Signification |
| --- | --- |
| Confirmé | Règle écrite dans le ticket Linear ou validée par Guillaume le 13/11/2026 |
| Hypothèse | CA déduit du titre du ticket faute de description, à valider avant exécution |
| À trancher | Comportement contradictoire ou inconnu, le test ne peut pas être exécuté tel quel |
| À la livraison | Fonction en Backlog ou Todo dans Linear, ou CA encore ouvert au Value Board : le cas est prêt mais ne s'exécute qu'une fois la story livrée |

Chaque cas de test porte son ID STL. Le résultat attendu est observable dans l'app, sans accès aux logs ni à la base.

**Bornes validées le 13/11/2026**

| Borne | Règle |
| --- | --- |
| Paliers IR | Demi-IR dès 100,00 € de CA net inclus, IR complète dès 200,00 € inclus |
| Jour de rattachement IR | Heure de fin de course, fenêtre 0h00 à 23h59 heure française |
| Filtres de date | Dates de début et de fin incluses, sur toutes les listes |
| Listes vides | Pas de message imposé, mais l'écran affiche un état vide explicite, jamais une zone blanche |
| Semaine de performance | Suit la fenêtre de chaque plateforme, par exemple Uber de 4h00 à 4h00 |

**Données de test de référence**

Worker Yanis Morel, EOR Stairling Union, 2 plateformes rattachées (Uber, Heetch), véhicule actif AB-123-CD. Les montants des IR sont ceux du ticket STL-47 : demi-IR 10,40 €, IR complète 21,40 €.

## Connexion et déconnexion

Neuf stories, toutes en Done. Les tickets n'ont pas de description : leurs CA sont en hypothèse. Les règles du code de confirmation et de l'email déjà connu sont confirmées par le Value Board (US 1.2a, 1.2b, 1.2c, S.1). La connexion avec Uber n'est pas encore livrée.

### Connexion d'un worker existant (STL-140 à 143)

**CA 1 — Le worker saisit son email pour se connecter** · STL-140 · Hypothèse

☑️ **Saisie d'un email connu**

- Étant donné Yanis, déjà inscrit avec yanis.morel@test.fr
- Quand il saisit yanis.morel@test.fr et valide
- Alors l'écran de saisie du code de confirmation s'affiche

❌ **Email au format invalide**

- Étant donné l'écran de connexion
- Quand Yanis saisit « yanis.morel@test » et valide
- Alors un message d'erreur s'affiche sous le champ et l'écran du code ne s'ouvre pas

⚠️ **Espaces autour de l'email**

- Étant donné Yanis, inscrit avec yanis.morel@test.fr
- Quand il saisit « yanis.morel@test.fr » précédé et suivi d'un espace
- Alors l'écran de saisie du code s'affiche

**CA 2 — Le worker reçoit un code de confirmation** · STL-141 · Hypothèse

☑️ **Réception du code par email**

- Étant donné Yanis, qui vient de valider yanis.morel@test.fr
- Quand il ouvre sa boîte mail
- Alors il trouve un email Stairling contenant un code de confirmation

**CA 3 — Le worker se connecte avec le code** · STL-142, STL-143 · Hypothèse

☑️ **Code correct**

- Étant donné Yanis sur l'écran du code, avec le code reçu par email
- Quand il saisit ce code
- Alors il arrive sur la page d'accueil de l'app

❌ **Code erroné**

- Étant donné Yanis sur l'écran du code
- Quand il saisit 0000 alors que le code reçu est différent
- Alors un message d'erreur s'affiche et il reste sur l'écran du code

❌ **Code non reçu** · Confirmé (US S.1)

- Étant donné Yanis sur l'écran du code, sans email reçu
- Quand il attend puis cherche à sortir de l'écran
- Alors il voit un message d'échec et peut revenir à la saisie de l'email

### Création de compte (STL-144 à 147)

**CA 4 — Un nouveau worker s'authentifie par email et code** · STL-144, 145, 146 · Hypothèse

☑️ **Premier accès avec un email inconnu**

- Étant donné nadia.ferhat@test.fr, jamais inscrite
- Quand Nadia saisit cet email, puis le code reçu
- Alors elle est authentifiée

**CA 5 — Un nouveau worker est redirigé vers l'onboarding** · STL-147 · Hypothèse

☑️ **Redirection après le premier code**

- Étant donné Nadia, qui vient de saisir son premier code valide
- Quand l'authentification aboutit
- Alors elle arrive sur la première étape de l'onboarding, pas sur la page d'accueil

⚠️ **Reprise d'un onboarding interrompu**

- Étant donné Nadia, qui a quitté l'app après l'étape Informations personnelles
- Quand elle se reconnecte avec son email et un nouveau code
- Alors elle reprend l'onboarding à l'étape suivante, sans ressaisir ses informations

### Déconnexion (STL-139)

**CA 6 — Le worker se déconnecte** · STL-139 · Hypothèse

☑️ **Déconnexion depuis le profil**

- Étant donné Yanis, connecté
- Quand il appuie sur Se déconnecter puis confirme
- Alors il arrive sur l'écran de saisie de l'email

❌ **Pas de retour arrière après déconnexion**

- Étant donné Yanis, qui vient de se déconnecter
- Quand il utilise le geste retour du téléphone
- Alors il ne revoit aucun écran de l'app connectée

### Règles du code de confirmation (US 1.2a, 1.2b)

**CA 7 — Le code reçu compte 4 chiffres et vaut 15 minutes** · Confirmé (US 1.2a)

☑️ **Format du code**

- Étant donné Yanis, qui vient de valider yanis.morel@test.fr
- Quand il ouvre l'email Stairling
- Alors le code affiché compte exactement 4 chiffres

📐 **Code saisi à 14 min 59 s**

- Étant donné Yanis, qui a reçu un code à 10h00
- Quand il le saisit à 10h14:59
- Alors il est connecté

📐 **Code saisi à 15 min 01 s**

- Étant donné Yanis, qui a reçu un code à 10h00
- Quand il le saisit à 10h15:01
- Alors un message indique que le code a expiré et l'invite à en demander un nouveau

**CA 8 — Le worker a 3 essais en cas de code erroné** · Confirmé (US 1.2b)

☑️ **Erreur puis code correct**

- Étant donné Yanis sur l'écran du code
- Quand il saisit 1111 (faux), puis le bon code
- Alors il est connecté

📐 **Limite des essais** · À trancher

- Étant donné Yanis, qui a saisi 3 codes faux à la suite
- Quand il saisit ensuite le bon code
- Alors le code est invalidé et il doit en demander un nouveau. Reste à trancher si la limite tombe au 3e échec ou au 4e.

**CA 9 — Le worker peut demander un nouveau code** · Confirmé (US 1.2a)

☑️ **Renvoi du code**

- Étant donné Yanis, qui a reçu un premier code 4821
- Quand il demande un nouveau code et reçoit 7350
- Alors 7350 le connecte

❌ **Ancien code après renvoi**

- Étant donné Yanis, qui a reçu 4821 puis 7350 après renvoi
- Quand il saisit 4821
- Alors un message d'erreur s'affiche et il n'est pas connecté

📐 **Délai avant renvoi** · À trancher

- Étant donné Yanis, qui vient de recevoir un code
- Quand il demande un renvoi immédiatement
- Alors le renvoi est indisponible pendant un délai affiché. La durée de ce délai n'est écrite nulle part.

### Email déjà connu (US 1.2c)

**CA 10 — Un email déjà rattaché bascule vers la connexion** · Confirmé (US 1.2c)

☑️ **Création avec un email existant**

- Étant donné Yanis, déjà inscrit avec yanis.morel@test.fr
- Quand il lance une création de compte avec yanis.morel@test.fr
- Alors un message indique que l'email est déjà utilisé et il est orienté vers la connexion

### Session

**CA 11 — Le worker reste connecté à la réouverture de l'app** · Hypothèse

☑️ **Réouverture**

- Étant donné Yanis, connecté, qui ferme l'app
- Quand il la rouvre 2 heures plus tard
- Alors il arrive sur la page d'accueil sans ressaisir d'email

### Connexion avec Uber (US 1.1, 1.2) · À la livraison

**CA 12 — Le worker voit son activité Uber dès son arrivée** · Confirmé (US 1.2)

☑️ **Récapitulatif d'arrivée**

- Étant donné Nadia, qui s'inscrit avec son compte Uber
- Quand elle arrive dans l'app
- Alors un récapitulatif de son activité Uber importée s'affiche

📐 **Inscription le 15 du mois**

- Étant donné Nadia, qui s'inscrit le 15/11/2026
- Quand elle consulte l'activité importée
- Alors elle couvre novembre et octobre 2026

📐 **Inscription le 16 du mois**

- Étant donné Nadia, qui s'inscrit le 16/11/2026
- Quand elle consulte l'activité importée
- Alors elle couvre uniquement novembre 2026

❌ **Échec de récupération**

- Étant donné Nadia, dont l'import Uber échoue
- Quand elle arrive sur le récapitulatif
- Alors elle peut réessayer ou demander à être relancée plus tard

☑️ **Invitation aux autres plateformes**

- Étant donné Nadia sur le récapitulatif Uber
- Quand elle le fait défiler
- Alors elle est invitée à connecter ses autres plateformes

## Onboarding

Onze stories sont testables : informations personnelles, pièce d'identité, permis, carte VTC, Comprendre Stairling. La suite du parcours est couverte à partir du Value Board : inscription, qualification, validation compliance, véhicule, rattachement, contrat (STL-164, 165, en Backlog) et mise en route. Les CA confirmés viennent du Value Board (US 2.2b, 3.1a, 3.1b, 3.2). Les formats de fichier acceptés et la taille maximale ne sont écrits nulle part : à trancher avant d'exécuter les cas d'erreur d'upload.

### Informations personnelles (STL-154 à 157)

**CA 1 — Le worker renseigne prénom, nom, email et téléphone** · STL-154 à 157 · Hypothèse

☑️ **Saisie complète**

- Étant donné Nadia à l'étape Informations personnelles
- Quand elle saisit Nadia, Ferhat, nadia.ferhat@test.fr et 06 12 34 56 78, puis valide
- Alors elle passe à l'étape suivante

☑️ **Email pré-rempli**

- Étant donné Nadia, connectée avec nadia.ferhat@test.fr
- Quand elle arrive à l'étape Informations personnelles
- Alors le champ email affiche nadia.ferhat@test.fr

❌ **Téléphone invalide**

- Étant donné Nadia à l'étape Informations personnelles
- Quand elle saisit 06 12 34 dans le champ téléphone
- Alors un message d'erreur s'affiche sous le champ et le bouton Valider reste inactif

**CA 2 — Le worker ne peut pas valider avec un champ obligatoire vide** · STL-154 à 157 · Confirmé (US 3.1b)

❌ **Prénom vide**

- Étant donné Nadia avec nom, email et téléphone remplis, prénom vide
- Quand elle tente de valider
- Alors le bouton Valider est inactif

**CA 3 — Les champs lus par OCR sont pré-remplis et modifiables** · Confirmé (US 3.1a)

☑️ **Nom pré-rempli depuis la pièce d'identité**

- Étant donné Nadia, qui a déposé une CNI au nom de FERHAT Nadia
- Quand elle arrive sur ses informations personnelles
- Alors les champs nom et prénom affichent Ferhat et Nadia, et sont modifiables

### Pièce d'identité (STL-148, 149)

**CA 4 — Le worker dépose le recto et le verso de sa pièce d'identité** · STL-148, 149 · Confirmé (US 3.2)

☑️ **Dépôt recto puis verso**

- Étant donné Nadia à l'étape Pièce d'identité
- Quand elle photographie le recto puis le verso de sa CNI
- Alors les deux faces apparaissent comme déposées et elle peut poursuivre

⚠️ **Dépôt depuis la galerie**

- Étant donné Nadia, avec une photo du recto de sa CNI dans sa galerie
- Quand elle choisit Importer et sélectionne cette photo
- Alors le recto apparaît comme déposé

❌ **Verso manquant**

- Étant donné Nadia, qui a déposé uniquement le recto
- Quand elle tente de passer à l'étape suivante
- Alors elle ne peut pas poursuivre sans déposer le verso

**CA 5 — L'analyse OCR affiche un statut fidèle** · STL-407 · Confirmé (bug ouvert)

☑️ **Statut pendant l'analyse**

- Étant donné Nadia, qui vient de déposer les deux faces de sa CNI
- Quand l'analyse est en cours
- Alors l'écran affiche un statut d'analyse en cours, jamais « document validé »

**CA 6 — L'OCR refuse une CNI qui ne correspond pas au worker** · STL-408 · Confirmé (bug ouvert)

❌ **Nom différent**

- Étant donné Nadia Ferhat, dont le profil indique Ferhat
- Quand elle dépose une CNI au nom de MARTIN Julie
- Alors le document n'est pas validé et un message lui indique l'incohérence

❌ **Nationalité différente**

- Étant donné Nadia, de nationalité française dans son profil
- Quand elle dépose une pièce d'identité portant une autre nationalité
- Alors le document n'est pas validé et un message lui indique l'incohérence

### Permis de conduire (STL-167, 168)

**CA 7 — Le worker dépose le recto et le verso de son permis** · STL-167, 168 · Confirmé (US 3.2)

☑️ **Dépôt recto puis verso**

- Étant donné Nadia à l'étape Permis de conduire
- Quand elle photographie le recto puis le verso de son permis
- Alors les deux faces apparaissent comme déposées et elle peut poursuivre

❌ **Verso manquant**

- Étant donné Nadia, qui a déposé uniquement le recto du permis
- Quand elle tente de passer à l'étape suivante
- Alors elle ne peut pas poursuivre sans le verso

### Carte VTC (STL-150, 151)

**CA 8 — Le worker dépose sa carte VTC avec numéro et date d'expiration** · STL-150, 151 · Confirmé (US 2.2b)

☑️ **Carte valide**

- Étant donné Nadia à l'étape Carte VTC
- Quand elle dépose le recto et le verso, saisit le numéro VTC075230012345 et la date d'expiration 31/03/2030
- Alors elle peut poursuivre

📐 **Carte expirant aujourd'hui** · À trancher

- Étant donné Nadia, avec une carte VTC expirant le jour du test
- Quand elle saisit cette date d'expiration
- Alors comportement à trancher : carte acceptée ou refusée

❌ **Carte expirée**

- Étant donné Nadia, avec une carte VTC expirée le 01/01/2026
- Quand elle saisit cette date d'expiration
- Alors un message l'invite à fournir une carte valide et elle ne peut pas poursuivre avec cette carte

### Comprendre Stairling (STL-152, 153, 166)

**CA 9 — Le worker regarde la vidéo de présentation** · STL-152 · Hypothèse

☑️ **Lecture de la vidéo**

- Étant donné Nadia à l'étape Comprendre Stairling
- Quand elle appuie sur lecture
- Alors la vidéo démarre avec le son

**CA 10 — Le worker répond au questionnaire et voit son résultat** · STL-153, 166 · Hypothèse

☑️ **Questionnaire réussi**

- Étant donné Nadia, qui a terminé la vidéo
- Quand elle répond correctement à toutes les questions et valide
- Alors elle voit son résultat et peut poursuivre l'onboarding

⚠️ **Questionnaire échoué** · À trancher

- Étant donné Nadia, qui répond faux à toutes les questions
- Quand elle valide
- Alors elle voit son résultat. La suite reste à trancher : nouvelle tentative, proposition d'accompagnement (US 2.6, non livrée) ou poursuite libre

### Inscription : identité, coordonnées, zone d'activité (US 1.4, 1.4b, 1.4c)

Ces US couvrent les projets Linear Lieu de résidence et Informations sur l'activité, qui n'ont aucun ticket.

**CA 11 — Le worker renseigne prénom, nom, téléphone et nationalité** · Confirmé (US 1.4)

☑️ **Saisie de la nationalité**

- Étant donné Nadia à l'étape d'inscription
- Quand elle choisit la nationalité française dans la liste
- Alors la nationalité française et le drapeau français s'affichent

📐 **18 ans le jour du test**

- Étant donné Nadia, dont la date de naissance est le jour du test moins 18 ans pile
- Quand elle valide l'étape
- Alors elle poursuit l'inscription

📐 **18 ans le lendemain du test**

- Étant donné Nadia, dont la date de naissance est le lendemain du jour du test moins 18 ans
- Quand elle valide l'étape
- Alors elle ne peut pas poursuivre et un message indique l'âge minimum

☑️ **Récapitulatif et correction**

- Étant donné Nadia, qui a tout saisi
- Quand elle arrive au récapitulatif et corrige son nom de Ferhad en Ferhat
- Alors le récapitulatif affiche Ferhat avant validation

**CA 12 — Le worker renseigne son téléphone et son adresse** · Confirmé (US 1.4b)

☑️ **Adresse suggérée**

- Étant donné Nadia à l'étape Coordonnées
- Quand elle tape « 12 rue de la Paix Par »
- Alors des adresses suggérées s'affichent et elle peut sélectionner 12 rue de la Paix, 75002 Paris

❌ **Adresse manquante**

- Étant donné Nadia avec un téléphone valide et sans adresse
- Quand elle tente de valider
- Alors elle ne peut pas valider

❌ **Téléphone au mauvais format**

- Étant donné Nadia à l'étape Coordonnées
- Quand elle saisit 12345
- Alors un message l'invite à corriger le numéro

**CA 13 — La photo est facultative, la zone d'activité obligatoire** · Confirmé (US 1.4c)

⚠️ **Sans photo**

- Étant donné Nadia, avec une zone d'activité choisie et sans photo
- Quand elle valide
- Alors elle poursuit

❌ **Sans zone d'activité**

- Étant donné Nadia, sans zone d'activité choisie
- Quand elle tente de valider
- Alors elle ne peut pas valider

❌ **Photo au mauvais format** · À trancher

- Étant donné Nadia à l'étape Photo
- Quand elle dépose un fichier dans un format refusé
- Alors un message l'invite à en fournir une autre. Les formats acceptés restent à lister.

### Quizz de qualification (US 2.1a)

**CA 14 — Le worker répond au quizz et peut corriger avant validation** · Confirmé (US 2.1a)

☑️ **Quizz complété**

- Étant donné Nadia, qui démarre le quizz de qualification
- Quand elle répond à toutes les questions et valide
- Alors elle accède à l'étape suivante

⚠️ **Correction d'une réponse**

- Étant donné Nadia, qui a répondu « Oui » à la question 2
- Quand elle revient sur la question 2 et répond « Non » avant de valider
- Alors la réponse « Non » est retenue

### Carte VTC : déclaration (US 2.2a)

**CA 15 — Le worker déclare s'il possède une carte VTC** · Confirmé (US 2.2a)

☑️ **Possède une carte**

- Étant donné Nadia à l'étape Carte VTC
- Quand elle répond qu'elle possède une carte VTC
- Alors l'écran de dépôt de la carte s'affiche

⚠️ **Pas encore de carte** · À la livraison

- Étant donné Nadia, sans carte VTC
- Quand elle répond qu'elle n'en a pas
- Alors elle est orientée vers les écoles partenaires et sort du parcours

### Droit au travail (US 2.3a, 2.3b) · À la livraison

L'arbre réglementaire ATE attend encore la validation SOP. Les cas ci-dessous sont à reconfirmer avant exécution.

**CA 16 — Le worker non UE est orienté selon son titre de séjour** · Confirmé (US 2.3a), en attente de validation

☑️ **Titre avec mention transport**

- Étant donné Nadia, de nationalité tunisienne, avec un titre portant la mention transport
- Quand elle renseigne son titre
- Alors elle est éligible et peut déposer son titre

⚠️ **Titre sans mention transport**

- Étant donné Nadia, avec un titre autorisant le travail mais sans mention transport
- Quand elle renseigne son titre
- Alors elle est orientée vers le parcours ATE

📐 **Heures hebdomadaires prévues : 9 h**

- Étant donné Nadia dans le parcours ATE
- Quand elle déclare 9 heures par semaine
- Alors elle est disqualifiée

📐 **Heures hebdomadaires prévues : 10 h**

- Étant donné Nadia dans le parcours ATE
- Quand elle déclare 10 heures par semaine
- Alors elle poursuit et attend la vérification interne

❌ **Titre délivré hors métropole et Mayotte**

- Étant donné Nadia, avec un titre délivré en Guadeloupe
- Quand elle renseigne son titre
- Alors elle est orientée vers service-public.fr et sort du parcours

### Documents et validation compliance (US 3.2, 3.3)

**CA 17 — La carte VTC déjà fournie n'est pas redemandée** · Confirmé (US 3.2)

☑️ **Liste des documents**

- Étant donné Nadia, qui a déposé sa carte VTC à l'étape précédente
- Quand elle arrive aux documents d'activation
- Alors la carte VTC ne figure pas dans les documents demandés

**CA 18 — Le worker peut différer un document** · À la livraison (US 3.2)

⚠️ **Me le rappeler plus tard**

- Étant donné Nadia aux documents d'activation
- Quand elle choisit « Me le rappeler plus tard » sur la carte vitale
- Alors elle poursuit le parcours sans la carte vitale

**CA 19 — Le worker est informé du résultat de la validation** · Confirmé (US 3.3)

☑️ **Dossier validé**

- Étant donné Nadia, dont tous les documents sont validés par l'équipe OB
- Quand la validation est faite
- Alors elle reçoit une notification de validation

❌ **Signature inaccessible avant validation**

- Étant donné Nadia, avec un document encore en attente de validation
- Quand elle tente d'accéder à la signature du contrat
- Alors l'accès est bloqué

❌ **Document refusé** · À la livraison

- Étant donné Nadia, dont le permis est refusé par l'équipe OB
- Quand elle ouvre l'app
- Alors elle est invitée à fournir un nouveau permis

### Véhicule (US 3.4a, 3.4b, 3.4c, 2.1a)

**CA 20 — Le worker déclare son véhicule et ses documents** · Confirmé (US 3.4a, 3.4b)

☑️ **Plaque pré-remplie**

- Étant donné Nadia, qui déclare posséder un véhicule
- Quand elle saisit la plaque AB-123-CD
- Alors la marque et le modèle sont pré-remplis et modifiables

☑️ **Contrôle technique facultatif**

- Étant donné Nadia, avec carte grise et assurances déposées, sans contrôle technique
- Quand elle valide l'étape véhicule
- Alors elle poursuit

❌ **Carte grise manquante**

- Étant donné Nadia, avec les assurances déposées mais sans carte grise
- Quand elle tente de valider l'étape véhicule
- Alors elle ne peut pas valider

❌ **Nom absent de la carte grise** · Confirmé (US 2.1a)

- Étant donné Nadia, avec une carte grise au nom de Paul Durand, sans mention C3 à son nom
- Quand elle dépose la carte grise
- Alors une pièce complémentaire lui est demandée et le véhicule reste en attente

⚠️ **Véhicule en location** · À la livraison (US 3.4c)

- Étant donné Nadia, qui loue son véhicule
- Quand elle déclare la location
- Alors le dépôt du contrat de location lui est demandé

⚠️ **Sans véhicule** · À la livraison (US 3.4a)

- Étant donné Nadia, sans véhicule
- Quand elle le déclare
- Alors elle est redirigée vers les solutions partenaires de location

⚠️ **Étape véhicule passée** · À la livraison (US 3.4b)

- Étant donné Nadia, qui passe l'étape véhicule
- Quand elle termine l'onboarding
- Alors son statut indique qu'un véhicule validé est requis avant de rouler

### Rattachement aux plateformes (US 3.5) · À la livraison

**CA 21 — Le worker rattache ses plateformes et suit leur état** · Confirmé (US 3.5)

☑️ **Rattachement Uber**

- Étant donné Nadia à l'étape Rattachement
- Quand elle rattache Uber depuis l'app Stairling
- Alors Uber s'affiche comme rattaché et Bolt comme non rattaché

❌ **Aucune plateforme rattachée**

- Étant donné Nadia, sans plateforme rattachée
- Quand elle consulte son statut
- Alors elle voit qu'au moins une plateforme est requise avant de rouler

### Contrat (STL-164, 165, US 3.6a, 3.6b) · À la livraison

**CA 22 — Le worker consulte et signe son contrat** · Confirmé (US 3.6a, 3.6b)

☑️ **Consultation**

- Étant donné Nadia, dossier entièrement validé
- Quand elle ouvre son contrat
- Alors le contrat généré s'affiche dans l'app

☑️ **Signature Yousign**

- Étant donné Nadia sur son contrat
- Quand elle signe via Yousign
- Alors le contrat apparaît comme signé

☑️ **Date de démarrage**

- Étant donné Nadia, rattachée à Uber le 20/11/2026
- Quand elle lit son contrat
- Alors la date de démarrage est le 20/11/2026

### Mise en route (US 4.1, 4.4, 4.5) · À la livraison

**CA 23 — Le worker suit son activation jusqu'à pouvoir rouler** · Confirmé

☑️ **Évolution du statut**

- Étant donné Nadia, qui vient de signer
- Quand son embauche est déclarée puis son macaron reçu
- Alors son statut passe d'inscrit à activé, puis à actif

☑️ **Uber sans attendre le macaron**

- Étant donné Nadia, activée, sans macaron
- Quand elle consulte où elle peut rouler
- Alors Uber est indiqué comme accessible

☑️ **Attestation d'embauche**

- Étant donné Nadia, dont l'embauche est déclarée
- Quand elle ouvre ses documents
- Alors l'attestation d'embauche est disponible

⚠️ **Message spécifique à Marseille**

- Étant donné Nadia, avec une zone d'activité Marseille
- Quand elle arrive à la mise en route
- Alors un message spécifique sur les conditions pour rouler à Marseille s'affiche

## Wallet

49 stories sont testables : page principale, notes de frais, IK, IR. L'acompte (STL-48 à 54) est en Backlog et n'est pas couvert. Payer un tiers et Relevé d'activité n'ont aucun ticket Linear. Les remboursements suivent le modèle compteur validé : le worker peut demander un remboursement tant que son CA disponible couvre le montant, égalité comprise.

### Page principale (STL-5, 6, 14 à 23, 57 à 59, 314, 315)

**CA 1 — Le worker voit son solde brut disponible** · STL-5 · Confirmé (ticket + US O1.1)

☑️ **Affichage du solde**

- Étant donné Yanis, avec 850,00 € de CA disponible
- Quand il ouvre le wallet
- Alors il voit 850,00 € avec la légende Solde Brut en dessous

⚠️ **Worker sans activité**

- Étant donné Nadia, inscrite sans aucune course
- Quand elle ouvre le wallet
- Alors elle voit 0,00 €

☑️ **Montant exprimé hors taxe** · Confirmé (US O1.1)

- Étant donné Yanis sur le wallet
- Quand il lit le solde
- Alors une mention indique que le montant est hors taxe

**CA 2 — Le worker voit ses 10 derniers mouvements** · STL-6 · Confirmé

☑️ **Plus de 10 mouvements**

- Étant donné Yanis, avec 14 mouvements
- Quand il fait défiler la section sous le solde
- Alors il voit exactement les 10 plus récents

📐 **Exactement 10 mouvements**

- Étant donné Yanis, avec 10 mouvements
- Quand il fait défiler la section
- Alors il voit les 10 mouvements

⚠️ **Aucun mouvement**

- Étant donné Nadia, sans aucun mouvement
- Quand elle ouvre le wallet
- Alors la section affiche un état vide explicite, pas une zone blanche

**CA 3 — Les mouvements sont regroupés par jour** · STL-314 · Confirmé

☑️ **Mouvements sur deux jours**

- Étant donné Yanis, avec 2 mouvements le 01/11/2026 et 1 le 03/11/2026
- Quand il ouvre le wallet
- Alors il voit l'en-tête 1 novembre suivi de 2 mouvements, puis l'en-tête 3 novembre suivi de 1 mouvement

📐 **Un seul mouvement dans la journée**

- Étant donné Yanis, avec 1 seul mouvement le 03/11/2026
- Quand il ouvre le wallet
- Alors l'en-tête 3 novembre s'affiche au-dessus de ce mouvement

**CA 4 — Un remboursement affiche sa typologie de frais** · STL-315 · Confirmé

☑️ **Remboursement de notes de frais**

- Étant donné Yanis, qui vient de se faire rembourser des notes de frais
- Quand il ouvre le wallet
- Alors le mouvement s'intitule Remboursement de Notes de Frais

☑️ **Remboursement d'IR**

- Étant donné Yanis, qui vient de se faire rembourser des IR
- Quand il ouvre le wallet
- Alors le mouvement s'intitule Remboursement d'Indemnités Repas

☑️ **Remboursement d'IK**

- Étant donné Yanis, qui vient de se faire rembourser des IK
- Quand il ouvre le wallet
- Alors le mouvement s'intitule Remboursement d'Indemnités Kilométriques

**CA 5 — Le worker explore tous ses mouvements** · STL-14 à 18 · Hypothèse

☑️ **Liste complète**

- Étant donné Yanis, avec 40 mouvements depuis le 01/09/2026
- Quand il ouvre la liste de tous les mouvements
- Alors les 40 mouvements s'affichent, du plus récent au plus ancien

📐 **Filtre de date, bornes incluses**

- Étant donné Yanis, avec un mouvement le 01/10/2026 et un autre le 31/10/2026
- Quand il filtre du 01/10/2026 au 31/10/2026
- Alors les deux mouvements s'affichent

☑️ **Filtre par type**

- Étant donné Yanis, avec des courses et un remboursement d'IK
- Quand il filtre sur le type Remboursement d'IK
- Alors seul le remboursement d'IK s'affiche

☑️ **Recherche**

- Étant donné Yanis, avec une course Uber et une course Heetch
- Quand il recherche « Heetch »
- Alors seule la course Heetch s'affiche

⚠️ **Filtre sans résultat**

- Étant donné Yanis, sans mouvement en août 2026
- Quand il filtre du 01/08/2026 au 31/08/2026
- Alors un état vide explicite s'affiche

☑️ **Détail d'un mouvement**

- Étant donné Yanis sur la liste des mouvements
- Quand il appuie sur une course Uber de 32,50 €
- Alors le détail s'ouvre avec le montant 32,50 €, la date et la plateforme Uber

**CA 6 — Le worker accède à chaque section depuis le wallet** · STL-19 à 23 · Hypothèse

☑️ **Accès aux sections**

- Étant donné Yanis sur le wallet
- Quand il appuie successivement sur Notes de frais, IK, IR et Payer une facture
- Alors chaque appui ouvre la section correspondante

⚠️ **Accès acompte alors que la fonction est en Backlog** · À trancher

- Étant donné Yanis sur le wallet
- Quand il appuie sur Acompte de salaire (STL-22, en Done)
- Alors comportement à trancher : écran d'attente, entrée masquée ou parcours actif

**CA 7 — Le worker voit le détail d'une demande de remboursement** · STL-57 à 59 · Hypothèse

☑️ **Détail d'un remboursement d'IK**

- Étant donné Yanis, avec un remboursement d'IK de 3 indemnités
- Quand il l'ouvre depuis le wallet
- Alors il voit les 3 indemnités qui le composent, avec date et montant

### Notes de frais (STL-24 à 33, 60, 61)

**CA 8 — Le worker consulte ses notes de frais** · STL-24, 25, 26, 31 · Hypothèse

☑️ **5 dernières notes**

- Étant donné Yanis, avec 7 notes de frais
- Quand il ouvre la section Notes de frais
- Alors il voit les 5 plus récentes

⚠️ **Aucune note**

- Étant donné Nadia, sans note de frais
- Quand elle ouvre la section
- Alors un état vide explicite s'affiche

☑️ **Toutes les notes, par statut**

- Étant donné Yanis, avec 2 notes remboursées et 3 en attente
- Quand il ouvre la liste complète
- Alors les notes sont regroupées par statut

☑️ **Détail d'une note**

- Étant donné Yanis, avec une note de carburant de 64,20 € du 05/11/2026
- Quand il l'ouvre
- Alors il voit la catégorie carburant, 64,20 €, le 05/11/2026 et le justificatif

**CA 9 — Le worker filtre ses notes** · STL-32, 33 · Hypothèse

📐 **Filtre de date, bornes incluses**

- Étant donné Yanis, avec une note le 01/11/2026 et une le 10/11/2026
- Quand il filtre du 01/11/2026 au 10/11/2026
- Alors les deux notes s'affichent

☑️ **Filtre par type**

- Étant donné Yanis, avec une note carburant et une note péage
- Quand il filtre sur péage
- Alors seule la note péage s'affiche

**CA 10 — Le worker dépose une note de frais** · STL-28 · Hypothèse

☑️ **Dépôt avec justificatif**

- Étant donné Yanis dans la section Notes de frais
- Quand il dépose un ticket de péage de 12,80 € et valide
- Alors la note apparaît dans sa liste avec le statut en attente

**CA 11 — Le worker voit son compteur de notes à rembourser** · STL-27 · Confirmé (US 2.5f)

☑️ **Compteur distinct du solde**

- Étant donné Yanis, avec 2 notes validées de 64,20 € et 12,80 €
- Quand il ouvre la section
- Alors le compteur affiche 77,00 €, séparé du solde brut

**CA 12 — Le worker se fait rembourser ses notes** · STL-29, 30, 60, 61 · Confirmé (US 2.5f + borne validée)

☑️ **CA disponible suffisant**

- Étant donné Yanis, avec 850,00 € de CA disponible et 77,00 € de notes validées
- Quand il demande le remboursement et confirme
- Alors les 2 notes passent en remboursé et son solde affiche 773,00 €

📐 **CA disponible égal au montant**

- Étant donné Yanis, avec 77,00 € de CA disponible et 77,00 € de notes validées
- Quand il demande le remboursement
- Alors la demande est acceptée et son solde affiche 0,00 €

☑️ **Ordre de la plus ancienne à la plus récente**

- Étant donné Yanis, avec 70,00 € de CA disponible, une note de 64,20 € du 01/11 et une de 12,80 € du 05/11
- Quand il demande le remboursement
- Alors seule la note du 01/11 est remboursée et celle du 05/11 reste au compteur

❌ **CA disponible insuffisant**

- Étant donné Yanis, avec 50,00 € de CA disponible et une seule note de 64,20 €
- Quand il ouvre la demande de remboursement
- Alors un message indique qu'il ne peut pas encore faire de demande

☑️ **Remboursement visible sur le wallet**

- Étant donné Yanis, qui vient de valider un remboursement
- Quand il revient sur le wallet
- Alors la demande apparaît dans ses mouvements

### Indemnités kilométriques (STL-11, 34 à 40, 55, 56, 318)

**CA 13 — Le worker valide ou non ses IK** · STL-11, 34 · Hypothèse

☑️ **Validation d'une IK**

- Étant donné Yanis, avec une IK de 18,60 € du 06/11/2026 à valider
- Quand il la valide
- Alors elle passe dans ses IK validées

☑️ **Refus d'une IK**

- Étant donné Yanis, avec une IK de 18,60 € du 06/11/2026 à valider
- Quand il ne la valide pas
- Alors elle n'apparaît pas dans ses IK validées

**CA 14 — Le worker consulte ses IK validées** · STL-35, 36, 40 · Hypothèse

☑️ **5 dernières IK**

- Étant donné Yanis, avec 8 IK validées
- Quand il ouvre la section IK
- Alors il voit les 5 plus récentes

📐 **Filtre de date, bornes incluses**

- Étant donné Yanis, avec une IK le 01/11/2026 et une le 07/11/2026
- Quand il filtre du 01/11/2026 au 07/11/2026
- Alors les deux IK s'affichent

**CA 15 — Le worker voit son solde d'IK disponible** · STL-39, 318 · Confirmé (US IK.v1)

☑️ **Compteur d'IK**

- Étant donné Yanis, avec 3 IK validées non remboursées de 18,60 €, 22,40 € et 15,00 €
- Quand il ouvre la section IK
- Alors le solde disponible affiche 56,00 €

**CA 16 — Le worker se fait rembourser ses IK** · STL-37, 38, 55, 56 · Confirmé (US IK.v1 + borne validée)

☑️ **Remboursement total**

- Étant donné Yanis, avec 850,00 € de CA disponible et 56,00 € d'IK validées
- Quand il demande le remboursement et confirme
- Alors il reçoit 56,00 € sans charge déduite

📐 **CA disponible égal au compteur**

- Étant donné Yanis, avec 56,00 € de CA disponible et 56,00 € d'IK validées
- Quand il demande le remboursement
- Alors la demande est acceptée

❌ **CA disponible inférieur à la plus petite IK**

- Étant donné Yanis, avec 10,00 € de CA disponible et une plus petite IK de 15,00 €
- Quand il ouvre le remboursement
- Alors il ne peut pas faire de demande

☑️ **Remboursement visible sur le wallet**

- Étant donné Yanis, qui vient de confirmer un remboursement d'IK
- Quand il revient sur le wallet
- Alors le mouvement Remboursement d'Indemnités Kilométriques apparaît

### Indemnités repas (STL-41 à 47, 62, 320)

**CA 17 — Le worker voit ses IR débloquées au fil de la journée** · STL-47 · Confirmé

📐 **CA juste sous le premier palier**

- Étant donné Yanis, avec 99,99 € de CA net plateforme le 12/11/2026
- Quand il ouvre la section IR
- Alors aucune IR n'est débloquée pour le 12/11

📐 **CA pile au premier palier**

- Étant donné Yanis, avec 100,00 € de CA net plateforme le 12/11/2026
- Quand il ouvre la section IR
- Alors une demi-IR de 10,40 € est débloquée

📐 **CA juste sous le second palier**

- Étant donné Yanis, avec 199,99 € de CA net plateforme le 12/11/2026
- Quand il ouvre la section IR
- Alors seule la demi-IR de 10,40 € est débloquée

📐 **CA pile au second palier**

- Étant donné Yanis, avec 200,00 € de CA net plateforme le 12/11/2026
- Quand il ouvre la section IR
- Alors l'IR complète de 21,40 € est débloquée

📐 **Course terminée à 23h59**

- Étant donné Yanis, avec 80,00 € de CA le 12/11 et une course de 25,00 € terminée le 12/11 à 23h59
- Quand il ouvre la section IR
- Alors une demi-IR est débloquée pour le 12/11

📐 **Course commencée la veille, terminée à 00h01**

- Étant donné Yanis, avec 80,00 € de CA le 12/11 et une course de 25,00 € démarrée le 12/11 à 23h40, terminée le 13/11 à 00h01
- Quand il ouvre la section IR
- Alors aucune IR n'est débloquée pour le 12/11 et la course compte pour le 13/11

**CA 18 — Le worker voit le palier restant** · STL-320 · Confirmé

☑️ **Libellé du premier palier**

- Étant donné Yanis, mardi, avec 0,00 € de CA du jour
- Quand il ouvre la section IR
- Alors il lit « Aujourd'hui mardi, 0 € de CA, 100 € restant pour premier palier »

⚠️ **Libellé du second palier** · À trancher

- Étant donné Yanis, avec 140,00 € de CA du jour
- Quand il ouvre la section IR
- Alors le libellé attendu reste à fixer, par exemple « 60 € restant pour second palier »

**CA 19 — Le worker consulte ses IR** · STL-41 à 44 · Confirmé

☑️ **Solde d'IR à rembourser**

- Étant donné Yanis, avec 2 IR non remboursées de 21,40 € et 10,40 €
- Quand il ouvre la section IR
- Alors le solde affiche 31,80 €

☑️ **5 dernières IR avec date, montant et statut**

- Étant donné Yanis, avec 9 IR
- Quand il ouvre la section IR
- Alors il voit les 5 plus récentes, chacune avec sa date, son montant et son statut

☑️ **Historique complet**

- Étant donné Yanis, avec 9 IR depuis le 01/09/2026, remboursées et non remboursées
- Quand il ouvre la liste complète
- Alors les 9 IR s'affichent

📐 **Filtre de date, bornes incluses**

- Étant donné Yanis, avec une IR le 03/11/2026 et une le 07/11/2026
- Quand il filtre du 03/11/2026 au 07/11/2026
- Alors les deux IR s'affichent

**CA 20 — Le worker se fait rembourser ses IR** · STL-45, 46, 62 · Confirmé (borne validée)

☑️ **Remboursement total**

- Étant donné Yanis, avec 850,00 € de CA disponible et 31,80 € d'IR
- Quand il ouvre le remboursement puis confirme
- Alors il reçoit 31,80 € et le mouvement Remboursement d'Indemnités Repas apparaît sur le wallet

📐 **CA disponible égal au compteur**

- Étant donné Yanis, avec 31,80 € de CA disponible et 31,80 € d'IR
- Quand il demande le remboursement
- Alors la demande est acceptée

❌ **CA disponible inférieur à la plus petite IR**

- Étant donné Yanis, avec 5,00 € de CA disponible et une plus petite IR de 10,40 €
- Quand il ouvre le remboursement
- Alors il ne peut pas faire de demande

## Profile

37 stories sont testables : informations personnelles, véhicule, absences, mutuelle, fiches de paie, partenaires. Les autres projets sont en Backlog ou Todo et sont couverts plus bas, marqués À la livraison : contrat, documents d'entreprise, compte bancaire, plateformes, préférences, assistance juridique, parrainage. Ça représente environ 35 stories.

### Mes informations personnelles (STL-12, 65 à 82)

**CA 1 — Le worker voit ses informations personnelles** · STL-12 · Confirmé (US 3.1a)

☑️ **Consultation du profil**

- Étant donné Yanis, inscrit avec Yanis Morel, yanis.morel@test.fr et 06 12 34 56 78
- Quand il ouvre Mes informations personnelles
- Alors il voit ces trois informations

**CA 2 — Le worker consulte chaque document fourni** · STL-65, 68, 71, 74, 77, 80 · Hypothèse

☑️ **Ouverture de chaque document**

- Étant donné Yanis, qui a fourni pièce d'identité, carte vitale, permis, carte VTC, ADCS et attestation de domicile
- Quand il ouvre chacun des six documents
- Alors chaque document s'affiche en entier, recto et verso quand il y en a deux

⚠️ **Document jamais fourni**

- Étant donné Nadia, sans ADCS ni RIR fourni
- Quand elle ouvre la ligne ADCS ou RIR
- Alors un état explicite indique que le document n'est pas fourni

**CA 3 — Le worker voit le statut et l'expiration de chaque document** · STL-67, 70, 73, 76, 79, 82 · Confirmé (US G.1)

☑️ **Document valide**

- Étant donné Yanis, avec une carte VTC expirant le 31/03/2030
- Quand il ouvre ses documents
- Alors la carte VTC affiche le statut valide et la date 31/03/2030

❌ **Document expiré**

- Étant donné Yanis, avec un permis enregistré expiré le 01/10/2026
- Quand il ouvre ses documents
- Alors le permis affiche le statut expiré

📐 **Document proche de l'expiration** · À trancher

- Étant donné Yanis, avec une attestation de domicile expirant dans N jours
- Quand il ouvre ses documents
- Alors le statut proche de l'expiration s'affiche. Le seuil N reste à fixer.

### Mes véhicules (STL-99, 100, 103, 105, 115)

**CA 4 — Le worker consulte son véhicule actif** · STL-103, 105 · Confirmé (US 3.4b)

☑️ **Informations du véhicule**

- Étant donné Yanis, avec le véhicule actif AB-123-CD, Toyota Corolla
- Quand il ouvre Mes véhicules
- Alors il voit la plaque AB-123-CD, la marque Toyota et le modèle Corolla

☑️ **Carte grise**

- Étant donné Yanis, avec une carte grise déposée pour AB-123-CD
- Quand il ouvre la carte grise
- Alors le document s'affiche

**CA 5 — Le worker récupère son mémo assurance** · STL-99, 100 · Hypothèse

☑️ **Statut et téléchargement**

- Étant donné Yanis, avec un mémo assurance disponible
- Quand il ouvre Mes véhicules puis appuie sur Télécharger
- Alors il voit le statut du mémo et le PDF s'ouvre

**CA 6 — Le worker signale un changement de véhicule** · STL-115 · Hypothèse

☑️ **Signalement**

- Étant donné Yanis, avec AB-123-CD actif
- Quand il signale un changement vers EF-456-GH et valide
- Alors une confirmation indique que la demande est transmise et AB-123-CD reste affiché comme actif jusqu'à validation

### Arrêter mon activité (STL-136, 162, 163)

**CA 7 — Le worker se met en inactif** · STL-163 · Hypothèse

☑️ **Mise en inactivité**

- Étant donné Yanis, au statut actif
- Quand il choisit Me mettre en inactif et valide
- Alors son statut affiche inactif

❌ **Bouton de validation sans texte** · STL-409

- Étant donné Yanis sur l'écran de mise en inactivité
- Quand l'écran s'affiche
- Alors le bouton de validation affiche un libellé lisible

**CA 8 — Le worker se remet en activité** · STL-162 · Confirmé (US G.4d)

☑️ **Reprise**

- Étant donné Yanis, au statut inactif depuis le 01/11/2026
- Quand il déclare sa reprise
- Alors son statut repasse à actif

**CA 9 — Le worker voit l'historique de ses arrêts** · STL-136 · Confirmé (US G.3)

☑️ **Historique**

- Étant donné Yanis, avec un arrêt maladie du 02/10 au 06/10/2026 et une inactivité du 01/11/2026
- Quand il ouvre ses arrêts
- Alors les deux absences s'affichent avec leur type, leurs dates et leur statut

⚠️ **Aucun arrêt**

- Étant donné Nadia, sans aucune absence
- Quand elle ouvre ses arrêts
- Alors un état vide explicite s'affiche

### Mutuelle (STL-158, 401, 410)

**CA 10 — Le worker consulte sa mutuelle dans une section dédiée** · STL-158, 401 · Confirmé (ticket + bug ouvert)

☑️ **Section mutuelle**

- Étant donné Yanis, affilié à la mutuelle Stairling
- Quand il ouvre Profile
- Alors une section Mutuelle distincte de la prévoyance est accessible et affiche ses informations

❌ **Mutuelle et prévoyance confondues** · STL-410

- Étant donné Yanis, avec un arrêt dans son historique
- Quand il consulte la mutuelle puis la prévoyance
- Alors les deux écrans affichent des informations différentes

### Fiches de paie (STL-8, 13, 404, 405)

**CA 11 — Le worker consulte toutes ses fiches de paie** · STL-13, 404 · Confirmé (US G.2)

☑️ **Liste complète par période**

- Étant donné Yanis, avec 4 bulletins disponibles de juillet à octobre 2026
- Quand il ouvre Fiches de paie
- Alors les 4 bulletins s'affichent, chacun avec sa période

☑️ **Détail d'un bulletin**

- Étant donné Yanis sur la liste
- Quand il ouvre octobre 2026
- Alors le détail du bulletin d'octobre 2026 s'affiche

⚠️ **Bulletin du mois en cours** · STL-405 · À trancher

- Étant donné Yanis, le 13/11/2026
- Quand il ouvre Fiches de paie
- Alors le bulletin de novembre en construction s'affiche. Son état exact reste à préciser : aperçu provisoire ou ligne « en cours ».

**CA 12 — Le worker télécharge un bulletin en PDF** · STL-8 · Confirmé (US G.2)

☑️ **Téléchargement**

- Étant donné Yanis sur le bulletin d'octobre 2026
- Quand il appuie sur Télécharger
- Alors un PDF du bulletin d'octobre 2026 s'ouvre

### Partenaires (STL-122 à 135, 403)

**CA 13 — Le worker accède à l'annuaire des partenaires** · STL-122 · Confirmé (US PART.0)

☑️ **Liste des partenaires**

- Étant donné Yanis, worker EOR
- Quand il ouvre Partenaires
- Alors les 13 partenaires du tableau ci-dessous s'affichent

**CA 14 — Le worker voit l'offre et est redirigé vers le partenaire** · STL-123 à 135 · Confirmé (US PART.1 à 13)

☑️ **Contrôle par partenaire**

- Étant donné Yanis sur l'annuaire
- Quand il ouvre la carte d'un partenaire puis appuie sur l'action
- Alors l'offre affichée et la destination correspondent à la ligne du tableau

| Partenaire | Ticket | Offre à vérifier sur la carte | Destination attendue |
| --- | --- | --- | --- |
| Urban Cod | STL-123 | LLD dès 350 € TTC/sem les 8 premières semaines | tally.so/r/w2RaZM |
| Klavem | STL-124 | Dès 259 € TTC/sem, 7000 km/mois, liste des documents à apporter | Calendly Klavem |
| Flexla | STL-125 | Électrique dès 275 € TTC/sem, 3000 km/mois | tally.so/r/w5g9YN |
| E-Lutetia | STL-126 | Électrique dès 250 €/sem sans engagement | tally.so/r/mRV6Xj |
| Clicar | STL-127 | Dès 167 € TTC/sem, 6000 km/mois, caution 500 € | tally.so/r/rjy4JN |
| Yeet VTC | STL-128 | Jusqu'à -20 % sur la prime, 200 à 240 €/mois | À confirmer |
| Vert Assur | STL-129 | Frais de dossier 199 € au lieu de 289 € | tally.so/r/44QkZX |
| Cabis | STL-130 | Clôture SASU 800 €, sommeil 360 €, clôture micro 120 € | Appel au 01 45 61 23 00 |
| Cabinet Laurent | STL-131 | 1er mois offert, 50 €/mois, forfait 750 € | tally.so/r/wA6YLB |
| Caarl | STL-132 | Protection juridique gratuite, visio-avocat sous 72 h | stairling.caarl.fr/login |
| Action Logement | STL-133 | Aides gratuites, réservé aux salariés Stairling Union | versement.actionlogement.fr/connexion |
| Avantages chauffeurs | STL-134 | Hypothèse : aucun CA au Value Board | À confirmer |
| Electra | STL-135 | 0,39 €/kWh, code STAIRLING50 copiable | À confirmer |

❌ **Liens Tally hors service** · STL-403

- Étant donné Yanis sur la carte Urban Cod
- Quand il appuie sur l'action
- Alors le formulaire Tally s'ouvre dans le navigateur externe, sans page d'erreur. On rejoue le test sur les 6 partenaires Tally.

☑️ **Code Electra**

- Étant donné Yanis sur la carte Electra
- Quand il appuie sur le code STAIRLING50
- Alors le code est copié et une confirmation s'affiche

### Alertes d'expiration des documents (US G.1)

**CA 15 — Le worker est alerté avant l'expiration d'un document** · Confirmé (US G.1)

☑️ **Alerte reçue**

- Étant donné Yanis, avec une carte VTC qui entre dans la période « proche de l'expiration »
- Quand le seuil est atteint
- Alors il reçoit une alerte nommant la carte VTC et sa date d'expiration

☑️ **Document renouvelé**

- Étant donné Yanis, avec une carte VTC signalée expirée
- Quand sa nouvelle carte, valable jusqu'au 31/03/2031, est validée
- Alors la carte n'est plus signalée comme expirée ni proche de l'expiration

### Modifier mes documents (STL-64, 66, 69, 72, 75, 78, 81) · À la livraison

**CA 16 — Le worker remplace un document fourni** · Hypothèse

☑️ **Remplacement du permis**

- Étant donné Yanis, avec un permis déposé
- Quand il choisit Modifier et dépose le recto et le verso d'un nouveau permis
- Alors le permis passe au statut en attente de validation

☑️ **Chaque document est modifiable**

- Étant donné Yanis sur Mes informations personnelles
- Quand il ouvre successivement pièce d'identité, carte vitale, permis, carte VTC, ADCS et attestation de domicile
- Alors chacun propose une action Modifier

**CA 17 — Le worker signale un changement de situation** · STL-64 · Hypothèse

☑️ **Changement d'adresse**

- Étant donné Yanis, domicilié 12 rue de la Paix, 75002 Paris
- Quand il signale un déménagement au 4 avenue de Paris, 94300 Vincennes
- Alors une confirmation indique que la demande est transmise et un justificatif de domicile lui est demandé

### Mes véhicules : gestion complète (STL-97, 98, 104, 106 à 114, 121) · À la livraison

**CA 18 — Le worker consulte et met à jour les documents de son véhicule** · Hypothèse

☑️ **Consultation**

- Étant donné Yanis, avec le véhicule AB-123-CD
- Quand il ouvre Mes véhicules
- Alors il accède au contrôle technique, au contrat de location, à la photo de profil, à la photo face avant, au macaron et à l'attestation d'assurance titre onéreux

☑️ **Mise à jour du contrôle technique**

- Étant donné Yanis, avec un contrôle technique du 10/01/2026
- Quand il dépose le contrôle technique du 08/11/2026
- Alors le nouveau document passe en attente de validation

☑️ **Statut de l'attestation titre onéreux**

- Étant donné Yanis, avec une attestation titre onéreux valide
- Quand il ouvre Mes véhicules
- Alors il voit son statut et peut la télécharger en PDF

**CA 19 — Le worker ne peut avoir qu'un véhicule actif** · STL-121 · Confirmé (US 2.1a)

❌ **Second véhicule**

- Étant donné Yanis, avec AB-123-CD actif
- Quand il tente d'enregistrer EF-456-GH comme nouveau véhicule
- Alors l'ajout est refusé et le remplacement du véhicule lui est proposé

**CA 20 — Le worker voit son régime de remboursement** · Confirmé (US 2.1c, 2.2a)

☑️ **Régime affiché**

- Étant donné Yanis, propriétaire de AB-123-CD sans mention C4a
- Quand il ouvre son profil
- Alors il voit le régime IK et le véhicule AB-123-CD qui le détermine

📐 **Bascule de régime au 1er du mois suivant**

- Étant donné Yanis, qui fait valider le 18/11/2026 un véhicule loué en remplacement
- Quand il ouvre son profil le 30/11/2026
- Alors son régime affiché est toujours IK, et passe en frais réels le 01/12/2026

### Absences (STL-137, 138, US G.4a, G.4b, G.4c)

**CA 21 — Le worker pose des congés** · Confirmé (US G.4a)

☑️ **Demande de congés**

- Étant donné Yanis, avec un solde de 5,0 jours
- Quand il demande 2,5 jours de congés payés du 01/12 au 03/12/2026 (demi-journée le 03/12)
- Alors la demande apparaît au statut Demandé

📐 **Demande égale au solde**

- Étant donné Yanis, avec un solde de 5,0 jours
- Quand il demande 5,0 jours
- Alors la demande est acceptée

📐 **Demande au-delà du solde**

- Étant donné Yanis, avec un solde de 5,0 jours
- Quand il demande 5,5 jours
- Alors il ne peut pas soumettre la demande

❌ **Durée hors pas de 0,5 jour**

- Étant donné Yanis dans la demande de congés
- Quand il tente de saisir 1,25 jour
- Alors seules les durées par pas de 0,5 jour sont possibles

**CA 22 — Le worker déclare un arrêt maladie** · STL-138 · Confirmé (US G.4b)

☑️ **Déclaration**

- Étant donné Yanis
- Quand il déclare un arrêt maladie du 20/11 au 24/11/2026
- Alors l'arrêt apparaît dans son historique avec ces dates

⚠️ **Arrêt de travail joint** · À la livraison

- Étant donné Yanis dans la déclaration d'arrêt
- Quand il joint le PDF de son arrêt de travail
- Alors le document est rattaché à l'arrêt

**CA 23 — Le worker déclare une immobilisation** · Confirmé (US G.4c)

☑️ **Immobilisation véhicule**

- Étant donné Yanis
- Quand il déclare une immobilisation pour motif véhicule à partir du 20/11/2026
- Alors l'immobilisation apparaît dans son historique

**CA 24 — Le worker voit le détail d'une absence** · STL-137 · Hypothèse

☑️ **Détail**

- Étant donné Yanis, avec un arrêt maladie du 02/10 au 06/10/2026
- Quand il l'ouvre
- Alors il voit le type, les dates, le statut et le justificatif joint

### Contrat Stairling (STL-159, 160, 174, US G.5) · À la livraison

**CA 25 — Le worker consulte et télécharge son contrat** · Hypothèse

☑️ **Consultation et téléchargement**

- Étant donné Yanis, contrat signé le 01/09/2026
- Quand il ouvre son contrat puis appuie sur Télécharger
- Alors le contrat s'affiche puis s'ouvre en PDF

**CA 26 — Le worker demande la fin de son contrat** · Confirmé (US G.5)

☑️ **Motif dans la liste**

- Étant donné Yanis sur Mettre fin à mon contrat
- Quand il choisit un motif dans la liste et envoie
- Alors sa demande apparaît au statut Demandé

⚠️ **Motif Autres**

- Étant donné Yanis sur Mettre fin à mon contrat
- Quand il choisit Autres
- Alors un champ libre lui permet de préciser le motif

### Fiches de paie : accès et confidentialité (US G.2)

**CA 27 — Le worker ne voit que ses propres bulletins** · Confirmé (US G.2)

☑️ **Nouveau bulletin disponible**

- Étant donné Yanis, dont le bulletin de novembre 2026 vient d'être mis à disposition
- Quand il ouvre Fiches de paie
- Alors le bulletin de novembre apparaît sans action de sa part

❌ **Bulletin d'un autre worker**

- Étant donné Yanis, connecté
- Quand il ouvre un lien vers un bulletin de Nadia
- Alors l'accès lui est refusé

### Documents d'entreprise (STL-83 à 96) · À la livraison

**CA 28 — Le worker consulte le statut de ses documents d'entreprise et les télécharge** · Hypothèse

☑️ **Contrôle par document**

- Étant donné Yanis sur Mes documents d'entreprise
- Quand il ouvre chaque document du tableau
- Alors il voit son statut quand le ticket le prévoit et peut le télécharger en PDF

| Document | Tickets | Statut affiché | Téléchargement |
| --- | --- | --- | --- |
| Contrat de travail Stairling | STL-83 | Non | Oui |
| Attestation employeur | STL-85 | Non | Oui |
| Extrait KBIS | STL-87, 88 | Oui | Oui |
| DPAE URSSAF | STL-89 | Non | Oui |
| Attestation de vigilance URSSAF | STL-91 | Non | Consultation seule |
| Attestation d'inscription REVTC | STL-93, 94 | Oui | Oui |
| Assurance RC Pro | STL-95, 96 | Oui | Oui |

⚠️ **Documents selon le statut du worker** · À trancher

- Étant donné Yanis, worker EOR, sans KBIS ni REVTC personnels
- Quand il ouvre Mes documents d'entreprise
- Alors la liste affichée reste à trancher : documents SASU masqués ou affichés comme non applicables

### Compte bancaire (STL-101, 102) · À la livraison

**CA 29 — Le worker consulte et modifie ses informations bancaires** · Hypothèse

☑️ **Consultation**

- Étant donné Yanis, avec l'IBAN FR76 3000 6000 0112 3456 7890 189
- Quand il ouvre son compte bancaire
- Alors il voit l'IBAN et le titulaire Yanis Morel

☑️ **Modification**

- Étant donné Yanis sur son compte bancaire
- Quand il remplace l'IBAN par FR76 1027 8060 3100 0205 2840 112 et valide
- Alors le nouvel IBAN s'affiche

❌ **IBAN invalide**

- Étant donné Yanis sur la modification
- Quand il saisit FR76 1234
- Alors un message d'erreur s'affiche et l'IBAN n'est pas enregistré

### Gestion de mes plateformes (STL-116, 117, 118) · À la livraison

**CA 30 — Le worker voit ses plateformes et s'enregistre sur les autres** · Hypothèse

☑️ **Plateformes rattachées**

- Étant donné Yanis, rattaché à Uber et Heetch
- Quand il ouvre Mes plateformes
- Alors Uber et Heetch sont marquées rattachées

☑️ **Plateformes disponibles**

- Étant donné Yanis sur Mes plateformes
- Quand il consulte la liste
- Alors Bolt et Free Now apparaissent comme disponibles

☑️ **Enregistrement sur une plateforme**

- Étant donné Yanis, non rattaché à Bolt
- Quand il appuie sur Bolt
- Alors la page d'inscription Bolt s'ouvre

### Mes préférences (STL-172, 173) · À la livraison

**CA 31 — Le worker règle ses notifications et son thème** · Hypothèse

☑️ **Thème sombre**

- Étant donné Yanis, en thème clair
- Quand il choisit le thème sombre
- Alors l'app passe immédiatement en thème sombre

☑️ **Notifications**

- Étant donné Yanis, avec toutes les notifications actives
- Quand il désactive les notifications de remboursement
- Alors il ne reçoit plus de notification à son remboursement suivant

### Assistance juridique (STL-161) · À la livraison

**CA 32 — Le worker consulte l'aide juridique incluse** · Hypothèse

☑️ **Consultation**

- Étant donné Yanis, worker EOR
- Quand il ouvre Assistance juridique
- Alors il voit les services inclus et un accès à l'espace Caarl

Le projet Parrainage n'a aucun ticket Linear ni CA au Value Board : rien à tester.

## Activités et performance

Sept stories sont en Done, et STL-178 (évolution du nombre de courses vs semaine précédente) est couverte À la livraison, comme les courses privées (US 3.1 à 3.4). La semaine suit la fenêtre de chaque plateforme, borne validée. Le jour de début de semaine (lundi) est une hypothèse.

**CA 1 — Le worker voit son rapport d'activité de la semaine, toutes plateformes** · STL-169 · Hypothèse

☑️ **Semaine en cours**

- Étant donné Yanis, avec 12 courses Uber et 5 courses Heetch cette semaine
- Quand il ouvre Activités
- Alors le rapport de la semaine en cours affiche 17 courses

⚠️ **Semaine sans course**

- Étant donné Nadia, sans course cette semaine
- Quand elle ouvre Activités
- Alors un état vide explicite s'affiche

**CA 2 — Le worker navigue de semaine en semaine** · STL-170 · Hypothèse

☑️ **Semaine précédente**

- Étant donné Yanis sur la semaine du 09/11/2026
- Quand il passe à la semaine précédente
- Alors le rapport de la semaine du 02/11/2026 s'affiche

❌ **Semaine future**

- Étant donné Yanis sur la semaine en cours
- Quand il tente de passer à la semaine suivante
- Alors la navigation vers une semaine future est impossible

**CA 3 — Les courses sont regroupées par plateforme** · STL-175, 176 · Hypothèse

☑️ **Regroupement**

- Étant donné Yanis, avec 12 courses Uber et 5 courses Heetch cette semaine
- Quand il ouvre le rapport
- Alors il voit un bloc Uber de 12 courses et un bloc Heetch de 5 courses

☑️ **Courses d'une plateforme**

- Étant donné Yanis sur le rapport de la semaine
- Quand il ouvre le bloc Heetch
- Alors ses 5 courses Heetch de la semaine s'affichent

📐 **Course Uber terminée à 3h59 le lundi**

- Étant donné Yanis, avec une course Uber terminée le lundi 09/11/2026 à 3h59
- Quand il ouvre la semaine du 02/11/2026
- Alors la course y figure, car la semaine Uber se termine à 4h00

📐 **Course Uber terminée à 4h00 le lundi**

- Étant donné Yanis, avec une course Uber terminée le lundi 09/11/2026 à 4h00
- Quand il ouvre la semaine du 09/11/2026
- Alors la course y figure

**CA 4 — Le worker voit le détail d'une course et sa facture** · STL-171, 177 · Hypothèse

☑️ **Détail**

- Étant donné Yanis, avec une course Uber de 32,50 € le 10/11/2026
- Quand il l'ouvre
- Alors il voit la date, la plateforme Uber et le montant 32,50 €

☑️ **Facture associée**

- Étant donné Yanis sur le détail de cette course
- Quand il ouvre la facture
- Alors la facture de la course s'affiche

⚠️ **Facture pas encore disponible**

- Étant donné Yanis, avec une course terminée il y a 5 minutes
- Quand il ouvre la facture
- Alors un état explicite indique que la facture n'est pas encore disponible

**CA 5 — Le worker voit son prix moyen par course** · STL-179 · Hypothèse

☑️ **Calcul du prix moyen**

- Étant donné Yanis, avec 4 courses de 20,00 €, 30,00 €, 40,00 € et 50,00 € cette semaine
- Quand il ouvre le rapport
- Alors le prix moyen affiché est 35,00 €

⚠️ **Prix moyen sans course**

- Étant donné Nadia, sans course cette semaine
- Quand elle ouvre le rapport
- Alors aucun prix moyen chiffré n'est affiché, ni 0,00 € ni une erreur

**CA 6 — Le worker retrouve revenus, classement et objectif hebdomadaire** · Confirmé (objectif &140)

☑️ **Onglet Activités**

- Étant donné Yanis, avec 640,00 € de revenus cette semaine et un objectif de 800,00 €
- Quand il ouvre l'onglet Activités
- Alors il voit 640,00 € de revenus, son classement et son objectif de 800,00 €

☑️ **Onglet par défaut**

- Étant donné Yanis, connecté
- Quand il ouvre l'app
- Alors l'onglet Wallet s'affiche, pas l'onglet Activités

**CA 7 — Le worker compare son nombre de courses à la semaine précédente** · STL-178 · À la livraison, hypothèse

☑️ **Hausse**

- Étant donné Yanis, avec 10 courses la semaine du 02/11 et 12 la semaine du 09/11/2026
- Quand il ouvre la semaine du 09/11
- Alors il voit 12 courses et +20 %

📐 **Même nombre**

- Étant donné Yanis, avec 10 courses chacune des deux semaines
- Quand il ouvre la semaine du 09/11
- Alors il voit 10 courses et 0 %

📐 **Semaine précédente sans course** · À trancher

- Étant donné Yanis, avec 0 course la semaine du 02/11 et 8 la semaine du 09/11/2026
- Quand il ouvre la semaine du 09/11
- Alors il voit 8 courses. L'affichage du pourcentage reste à trancher, puisqu'il n'est pas calculable.

### Courses privées (US 3.1 à 3.4) · À la livraison

**CA 8 — Le worker consulte les courses privées disponibles** · Confirmé (US 3.1)

☑️ **Course proposée**

- Étant donné Yanis, worker VTC avec un macaron valide, à proximité d'une course Gare de Lyon vers Orly à 14h00 payée 48,00 €
- Quand il ouvre les courses privées
- Alors il voit la prise en charge Gare de Lyon, la destination Orly, l'horaire 14h00 et 48,00 €

❌ **Sans macaron valide**

- Étant donné Yanis, avec un macaron expiré
- Quand il ouvre les courses privées
- Alors aucune course ne lui est proposée

📐 **Limite de proximité** · À trancher

- Étant donné Yanis, avec une course située juste au-delà de la limite de proximité
- Quand il ouvre les courses privées
- Alors la course n'apparaît pas. La distance limite reste à fixer.

**CA 9 — Le worker prend et libère une course** · Confirmé (US 3.2)

☑️ **Prise**

- Étant donné Yanis devant la course Gare de Lyon vers Orly
- Quand il la prend
- Alors il reçoit la confirmation qu'elle lui est affectée

❌ **Prise simultanée**

- Étant donné Yanis et Nadia devant la même course
- Quand Nadia la prend une seconde après Yanis
- Alors Nadia est informée que la course n'est plus disponible

📐 **Libération après le délai** · À trancher

- Étant donné Yanis, qui a pris une course
- Quand il tente de la libérer après le délai de libération
- Alors la libération est impossible. La durée du délai reste à fixer.

**CA 10 — Le worker suit ses courses et voit son CA alimenté** · Confirmé (US 3.3, 3.4)

☑️ **Course réalisée**

- Étant donné Yanis, dont la course de 48,00 € est confirmée réalisée par MySam
- Quand il ouvre son historique puis son wallet
- Alors la course figure dans l'historique et son CA a augmenté de 48,00 €

⚠️ **Montant définitif différent**

- Étant donné Yanis, avec une course affichée 48,00 € à la prise et remontée 52,00 € par MySam
- Quand la réalisation est confirmée
- Alors son activité et son CA retiennent 52,00 €

⚠️ **Course en attente de confirmation**

- Étant donné Yanis, avec une course de 14h00 sans confirmation de réalisation à 15h00
- Quand il ouvre ses courses
- Alors elle s'affiche au statut en attente de confirmation et son CA n'est pas augmenté

## Bugs ouverts en non-régression

Dix bugs ouverts touchent l'app worker. Huit sont déjà couverts dans les sections ci-dessus. Les deux restants ont leurs cas ci-dessous.

| Bug | Statut Linear | Cas de test |
| --- | --- | --- |
| STL-387 Cause d'échec d'envoi du contrat | To test | Ci-dessous |
| STL-401 Pas de section mutuelle | In Progress | Profile, CA 10 |
| STL-403 Liens Tally Partenaires | Backlog | Profile, CA 14 |
| STL-404 Bulletins manquants | In Progress | Profile, CA 11 |
| STL-405 Bulletin du mois en cours | Backlog | Profile, CA 11 (à trancher) |
| STL-406 IBAN mal affiché | Backlog | Ci-dessous |
| STL-407 OCR « validé » pendant l'analyse | In Progress | Onboarding, CA 5 |
| STL-408 OCR accepte une CNI incohérente | In Progress | Onboarding, CA 6 |
| STL-409 Bouton d'inactivité sans texte | In Progress | Profile, CA 7 |
| STL-410 Mutuelle et prévoyance identiques | In Progress | Profile, CA 10 |

**STL-387 — Le worker voit la vraie cause d'échec de l'envoi du contrat** · Hypothèse

❌ **Échec d'envoi du contrat**

- Étant donné Nadia, dossier validé, dont l'envoi du contrat échoue faute d'adresse postale renseignée
- Quand elle arrive à l'étape Signature
- Alors le message affiché nomme l'adresse postale manquante, pas une erreur générique

**STL-406 — Le worker lit son IBAN correctement** · Hypothèse

☑️ **Affichage de l'IBAN**

- Étant donné Yanis, avec l'IBAN FR76 3000 6000 0112 3456 7890 189
- Quand il ouvre son compte bancaire
- Alors l'IBAN s'affiche en entier, par blocs de 4 caractères, sans troncature

## Points ouverts

Seize points bloquent l'exécution de certains cas. Ensuite, quatre tickets Linear sont à remettre d'équerre.

**À trancher avant exécution**

| Sujet | Cas concernés | Question |
| --- | --- | --- |
| Upload de documents | Onboarding CA 4, 7, 8 | Formats acceptés et taille maximale ? |
| Carte VTC expirant le jour même | Onboarding CA 8 | Acceptée ou refusée ? |
| Échec au questionnaire | Onboarding CA 10 | Nouvelle tentative, accompagnement ou poursuite libre ? |
| Entrée Acompte sur le wallet | Wallet CA 6 | La fonction est en Backlog mais l'accès (STL-22) est en Done. Que voit le worker ? |
| Libellé du second palier IR | Wallet CA 18 | Formulation attendue entre 100 € et 200 € de CA ? |
| Seuil « proche de l'expiration » | Profile CA 3 | Combien de jours avant l'échéance ? |
| Bulletin du mois en cours | Profile CA 11 | Aperçu provisoire ou simple ligne « en cours » ? |
| Redirections Yeet VTC, Electra, Avantages chauffeurs | Profile CA 14 | Liens cibles non confirmés au Value Board |
| Début de semaine Activités | Activités CA 3 | Lundi confirmé ? |
| Essais de code | Connexion CA 8 | Le code est-il invalidé au 3e échec ou au 4e ? |
| Délai avant renvoi du code | Connexion CA 9 | Combien de secondes ? |
| Format de la photo de profil | Onboarding CA 13 | Formats acceptés et refusés ? |
| Documents d'entreprise selon le statut | Profile CA 28 | Un worker EOR voit-il les documents SASU (KBIS, REVTC) ? |
| Évolution sans semaine précédente | Activités CA 7 | Que s'affiche-t-il quand la semaine précédente compte 0 course ? |
| Limite de proximité des courses privées | Activités CA 8 | Quelle distance ? |
| Délai de libération d'une course | Activités CA 9 | Quelle durée après la prise ? |

**Tickets Linear à mettre à jour**

| Ticket | Écart |
| --- | --- |
| STL-38 (IK) | Décrit la sélection automatique plafonnée par le CA, l'ancien modèle. Le cahier teste le modèle compteur. |
| STL-46 (IR) | Même écart que STL-38. |
| STL-22 (accès acompte) | Done alors que tout le parcours acompte (STL-48 à 54) est en Backlog. |
| Environ 90 stories sans description | Leurs CA sont en hypothèse dans ce cahier. Une fois validés, ils sont à reporter dans les tickets. |
