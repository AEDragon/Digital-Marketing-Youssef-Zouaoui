# Idarati (إدارتي) : votre assistant pour l'administration tunisienne

**Projet : De l'idéation à la conception d'une application intelligente en Marketing Digital (Chapitre 2)**

Youssef Zouaoui · 2e année Informatique de Gestion · ESSECT · 2026

> **En une phrase :** le citoyen pose sa question comme il parle (en derja, en arabizi, en arabe ou en français, à l'écrit ou à la voix). Idarati lui dit **quels papiers apporter, combien payer et où aller**, avec la source officielle, pour qu'il ne se déplace **qu'une seule fois**.

**Application en ligne :** https://idarati-alpha.vercel.app · **Présentation :** voir le README du dépôt

---

## Étape 1 : du problème à l'idée

| Élément | Réponse |
|---|---|
| **Problème** | Pour une démarche (CIN, passeport, B3, extrait de naissance, compte bancaire…), le citoyen ne sait pas exactement quels papiers apporter ni combien payer. Il fait la queue, découvre qu'il manque un document et **revient 2 ou 3 fois**. Les informations officielles sont dispersées, écrites en langage administratif, en arabe classique ou en français formel. |
| **Cible** | Les citoyens tunisiens, surtout les **étudiants et jeunes actifs** (premières démarches : passeport, compte bancaire, B3), les **parents** (bulletins scolaires, extraits) et les **personnes âgées ou peu à l'aise avec l'écrit** (grâce à la voix et à la derja). |
| **Solution** | Un assistant IA conversationnel qui comprend la question en langage courant et répond avec une **fiche claire** : papiers à préparer, frais, étapes, lieu et délais, plus la **source officielle**. |
| **Nom** | **Idarati (إدارتي)**, « mon administration ». Court, en arabe, et le slogan dit la mission : *« Un seul déplacement, dossier complet. »* |

---

## Étape 2 : fonctionnalités et originalité

### Trois fonctionnalités (services concrets)

1. **Question libre multilingue et vocale.** On écrit ou on dit sa question en derja (« بطاقة التعريف متاعي ضاعتلي، شنوة نعمل؟ »), en arabizi (« ena etudiant n7eb n5arej passeport 9adeh n5alles? »), en arabe ou en français. Idarati reconnaît la démarche.
2. **Fiche démarche complète et sourcée.** Administration concernée, **frais exacts**, papiers (original ou copie, nombre d'exemplaires, obligatoire ou selon le cas), étapes, lieu et délais. Chaque fiche affiche sa **source officielle**, sa **référence légale** et sa **date de vérification**.
3. **Préparation du dossier.** **Checklist interactive** (« 0 sur 4 prêts » : on coche chaque papier), **lecture vocale** de la fiche, **fiche imprimable**, et bientôt le **bureau le plus proche**.

### Originalité (la valeur ajoutée)

- **Il parle comme les Tunisiens.** La derja et l'arabizi, à l'écrit et à la voix, alors que les portails officiels utilisent l'arabe classique ou le français administratif.
- **Il ne se contente pas d'informer, il prépare le dossier.** La checklist et la fiche imprimable transforment l'information en action, d'où le slogan « un seul déplacement ».
- **Il est fiable et transparent.** Contrairement à un chatbot généraliste, qui peut inventer un tarif, chaque réponse vient d'une fiche **sourcée et datée**.
- **Il est accessible.** Taille du texte réglable (A+), voix et interface bilingue arabe/français.

---

## Étape 3 : choisir et justifier l'approche IA

**Choix : combinaison RAG + agents.**

| Approche | Rôle dans Idarati |
|---|---|
| **RAG** | Indispensable : l'IA doit répondre **uniquement à partir des fiches officielles** (papiers, frais, étapes, lieux, références légales). Le RAG cherche la bonne fiche et la donne au modèle, ce qui évite d'inventer un prix ou un papier. |
| **Agent Compréhension** | Comprend la derja, l'arabizi, l'arabe et le français, identifie la démarche et le profil (étudiant, perte, renouvellement), et pose une question si la demande est ambiguë. |
| **Agent Vérificateur** | Vérifie que chaque frais et chaque papier cité vient bien d'une fiche sourcée. Sinon, il écrit « à vérifier auprès de l'administration ». |
| **Agent Préparation** | Utilise les outils : checklist, synthèse vocale, fiche PDF imprimable, localisation du bureau. |

**Justification :** Idarati a besoin à la fois de **connaissances spécifiques et officielles** (RAG) et d'**actions** (checklist, voix, impression, localisation). C'est le cas « Combinaison » du cours.
**Alternative plus simple :** pour une première version, un seul agent + RAG suffit. La séparation du Vérificateur se justifie parce qu'une **erreur de frais ou de papier coûte un déplacement au citoyen**.

---

## Étape 4 : données, connaissances et outils

| Données | Source | Utilité |
|---|---|---|
| Question du citoyen (texte ou voix) | Chat / micro | Comprendre la démarche et le profil |
| Fiches démarches : papiers, frais, étapes, lieux, délais | Sites officiels (ministères, municipalités, ATTT, BCT, CNAM…) structurés en base (**RAG**) | Répondre de façon exacte |
| Références légales (décrets, circulaires) | Textes officiels (JORT, circulaires BCT…) | Justifier et rassurer |
| Date de dernière vérification | Équipe Idarati | Signaler si une fiche est ancienne |
| Catégories de démarches | Base Idarati (Intérieur, Municipalité, Transport, Éducation, Santé, Finances, Banques) | Navigation par liste |

- **Modèle IA :** un modèle de langage (GPT, Gemini ou Claude) pour comprendre la derja et l'arabizi et formuler la réponse.
- **Outils :** recherche dans les fiches (RAG), **reconnaissance vocale** (« Parlez »), **synthèse vocale** (« Écouter »), **génération de fiche imprimable**, carte des bureaux (prochaine version).
- **Aucune donnée personnelle n'est nécessaire** : on demande « quelle démarche ? », jamais un numéro de CIN.

---

## Étape 5 : schéma de fonctionnement

```
Entrées : question écrite ou vocale (derja, arabizi, arabe, français)
          ou choix d'une démarche dans la liste
                              ↓
Agent Compréhension : langue + démarche + profil (étudiant, perte, renouvellement)
          → pose une question si c'est ambigu
                              ↓ interroge
RAG : base de fiches officielles (papiers, frais, étapes, lieu, délais,
      source, référence légale, date de vérification)
                              ↓ réponse proposée
Agent Vérificateur : chaque frais et chaque papier doit venir d'une fiche sourcée
          ↺ sinon renvoie à l'Agent Compréhension, ou affiche « à vérifier »
                              ↓
Agent Préparation : checklist interactive · lecture vocale · fiche imprimable
                              ↓
Le citoyen coche ses papiers et se déplace (contrôle humain final)
L'équipe met à jour les fiches à partir des sources officielles
                              ↓
Résultat : un seul déplacement, dossier complet
```

---

## Étape 6 : scénario concret d'utilisation

**Sami, étudiant, veut ouvrir un compte bancaire pour recevoir sa bourse.**

1. Il ouvre Idarati et écrit en arabizi : **« n7eb n7el compte f banka, chnowa lezem ? »**
2. L'**Agent Compréhension** reconnaît la démarche « Compte bancaire » et le profil « étudiant ».
3. Le **RAG** récupère la fiche officielle *Ouverture d'un compte bancaire courant pour résident* (source : bct.gov.tn, circulaire BCT sur l'ouverture des comptes et les obligations KYC, vérifiée en novembre 2026).
4. Le **Vérificateur** confirme les éléments ; Idarati affiche :
   - **Frais :** dépôt initial de **20 DT** (entre 10 et 50 DT selon la banque) ;
   - **4 papiers :** CIN originale + 1 copie, justificatif de domicile de moins de 3 mois (STEG/SONEDE ou bail), **certificat d'inscription** (pour les étudiants), premier versement en espèces ;
   - **Où aller :** une agence BIAT, BNA, Attijari, STB, BH, UIB… Ouverture immédiate, RIB sous 24 h, carte sous 7 à 10 jours.
5. Sami écoute la fiche, l'imprime et coche ses papiers : **« 4 sur 4 prêts »**.
6. Il se rend à l'agence **une seule fois** avec un dossier complet.

---

## Étape 7 : contraintes et responsabilité

### Contrainte technique / économique

**Problème :** chaque question envoyée au modèle IA a un coût, et les fiches doivent être tenues à jour (les frais et procédures changent).
**Mesures :**
- La plupart des questions portent sur une dizaine de démarches : les fiches sont **affichées directement** (liste de démarches) et les réponses fréquentes sont **mises en cache**. Le modèle n'est appelé que pour comprendre la question libre.
- Un modèle léger suffit, car il reformule une fiche existante.
- **Mise à jour :** chaque fiche a une date de vérification ; une fiche trop ancienne est revérifiée en priorité.
- **Financement :** gratuit pour les citoyens ; licences pour municipalités et administrations (B2G) et version pour banques et opérateurs (B2B).

### Enjeux éthiques

1. **Fiabilité :** une information fausse fait perdre du temps et de l'argent au citoyen. **Mesures :** réponses uniquement issues de fiches sourcées, source et date visibles, mention « informations indicatives, vérifiez auprès de l'administration », et l'IA dit quand elle ne sait pas.
2. **Données personnelles :** les questions peuvent révéler une situation (perte de CIN, casier judiciaire…). **Mesures :** pas de compte obligatoire, aucun numéro d'identité demandé, conversations non revendues, conformément à la loi organique n°2004-63 (INPDP).
3. **Inclusion :** l'outil ne doit pas exclure ceux qui lisent mal : voix, derja et taille de texte réglable.
4. **Neutralité :** pour les démarches bancaires, Idarati ne favorise aucune banque. Tout partenaire éventuel (photos d'identité, traduction) est **clairement signalé** comme partenaire.

---

## Stratégie marketing digital (lien avec le cours)

- **Acquisition :** série de vidéos courtes TikTok/Reels « 1 minute = 1 démarche » en derja, avec le QR code de l'appli. Le montage vidéo fait partie des compétences du porteur de projet.
- **Saisonnalité :** contenus aux pics de demande : rentrée (B3, bulletins, inscriptions), été (passeports), fin d'année (quitus fiscal).
- **SEO :** pages optimisées sur les vraies recherches (« papiers passeport Tunisie », « prix B3 »).
- **Viralité :** partage de la fiche sur WhatsApp, donc chaque utilisateur devient prescripteur.
- **Partenariats :** affiches QR dans les universités, municipalités et maisons de jeunes.
- **KPI :** utilisateurs actifs, démarches consultées, fiches imprimées ou partagées, taux de « dossier complet » (checklist à 100 %), avis des utilisateurs.

---

## Checklist finale

- [x] Problème, cible et solution clairement nommée (**Idarati**)
- [x] Trois fonctionnalités + une valeur ajoutée
- [x] Approche IA adaptée et justifiée (**RAG + agents**)
- [x] Données, sources et outils identifiés
- [x] Schéma : entrées, rôles, interactions, résultat
- [x] Scénario concret (Sami, compte bancaire)
- [x] Mesures face à une contrainte (coût, mise à jour) et à des enjeux éthiques (fiabilité, données, inclusion)

---

## Préparation à l'oral : réponses courtes (30 secondes chacune)

**Q1. Quel problème, pour qui ?**
Les Tunisiens se déplacent plusieurs fois pour une démarche parce qu'il manque un papier. Ma cible : les étudiants, jeunes actifs, parents et personnes âgées. Idarati leur dit avant de partir quels papiers apporter, combien payer et où aller.

**Q2. Vos trois fonctionnalités et l'originalité ?**
1. Questions en derja, arabizi, arabe ou français, même à la voix.
2. Fiche sourcée avec frais, papiers, étapes et lieu.
3. Checklist, lecture vocale et fiche imprimable.

L'originalité : il parle comme les Tunisiens, il prépare le dossier, et chaque réponse est sourcée et datée.

**Q3. Pourquoi RAG + agents ?**
RAG, parce que les réponses doivent venir des fiches officielles, sans rien inventer. Des agents, parce qu'il faut comprendre la derja, vérifier les informations, puis agir (checklist, voix, impression). Le Vérificateur est séparé parce qu'une erreur coûte un déplacement.

**Q4. Quelles données et quels outils ?**
La question de l'utilisateur, les fiches officielles (ministères, municipalités, ATTT, BCT, CNAM), les références légales et les dates de vérification. Outils : RAG, reconnaissance et synthèse vocale, fiche PDF, carte des bureaux. Aucune donnée personnelle.

**Q5. Expliquez votre schéma.**
Question → Agent Compréhension → RAG → Agent Vérificateur (avec boucle de correction) → Agent Préparation → le citoyen coche et se déplace → un seul déplacement.

**Q6. Un exemple concret ?**
Sami écrit « n7eb n7el compte f banka ». Idarati affiche 20 DT de dépôt, 4 papiers dont le certificat d'inscription, et les agences. Il coche 4 sur 4 et y va une seule fois.

**Q7. Contraintes et éthique ?**
Coût : cache et affichage direct des fiches, modèle léger. Mise à jour : date de vérification sur chaque fiche. Éthique : réponses sourcées et « informations indicatives », aucune donnée personnelle demandée, accessibilité par la voix, neutralité envers les banques.

**Questions pièges possibles**

- *« Le site officiel existe déjà ? »* Oui, mais il est en arabe classique ou en français administratif, sans conversation, sans voix et sans checklist. Idarati comprend la derja et prépare le dossier.
- *« Et si les frais changent ? »* Chaque fiche a une date de vérification, la source est affichée, et l'appli rappelle que l'information est indicative. Les fiches anciennes sont revérifiées en priorité.
- *« Comment gagnez-vous de l'argent ? »* C'est gratuit pour les citoyens. Les revenus viennent des licences pour municipalités et administrations, d'une version pour banques et opérateurs, et de partenaires clairement signalés.
- *« Quel lien avec le marketing digital ? »* Acquisition par vidéos courtes en derja, SEO sur les recherches réelles, viralité par WhatsApp, et KPI de suivi.
