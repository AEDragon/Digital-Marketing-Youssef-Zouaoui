# Idarati (إدارتي) : un seul déplacement, dossier complet

Youssef Zouaoui · 2e année Informatique de Gestion · ESSECT 2026 · Application : https://idarati-alpha.vercel.app

> Le citoyen pose sa question **comme il parle** (derja, arabizi, arabe ou français, même à la voix). Idarati lui dit **quels papiers apporter, combien payer et où aller**, avec la source officielle.

## 1. Du problème à l'idée

- **Problème :** pour une démarche (CIN, passeport, B3, compte bancaire…), on ne sait pas quels papiers apporter. On fait la queue, il manque un document, on revient 2 ou 3 fois.
- **Cible :** les citoyens tunisiens, surtout étudiants, jeunes actifs, parents et personnes âgées.
- **Solution :** un assistant IA qui prépare le dossier avant le déplacement.
- **Nom :** **Idarati**, « mon administration ».

## 2. Fonctionnalités et originalité

1. **Question libre** en derja, arabizi, arabe ou français, à l'écrit ou à la voix.
2. **Fiche sourcée :** frais exacts, papiers (original/copie), étapes, lieu, délais, source et référence légale.
3. **Préparation :** checklist « 0 sur 4 prêts », lecture vocale, fiche imprimable.

**Originalité :** il parle comme les Tunisiens (derja et voix), il **prépare** le dossier au lieu de seulement informer, et chaque réponse est **sourcée et datée**, contrairement à un chatbot généraliste.

## 3. Approche IA : RAG + agents

- **RAG :** les réponses viennent uniquement des **fiches officielles**, donc pas de tarif inventé.
- **Agents :** **Compréhension** (derja/arabizi → démarche), **Vérificateur** (chaque frais et papier sourcé), **Préparation** (checklist, voix, impression).
- **Pourquoi :** il faut des connaissances officielles (RAG) **et** des actions (agents). Le Vérificateur est séparé, car une erreur coûte un déplacement.

## 4. Données et outils

| Données | Source | Utilité |
|---|---|---|
| Question (texte ou voix) | Chat / micro | Comprendre la démarche |
| Papiers, frais, étapes, lieux | Sites officiels (RAG) | Répondre exactement |
| Décrets, circulaires, date de vérification | Textes officiels | Justifier, rester à jour |

**Modèle :** GPT, Gemini ou Claude. **Outils :** RAG, reconnaissance et synthèse vocale, fiche PDF, carte des bureaux (bientôt). **Aucune donnée personnelle demandée.**

## 5. Schéma de fonctionnement

```
Question (derja / arabizi / arabe / français / voix)
  → Agent Compréhension (démarche + profil)
  → RAG : fiches officielles sourcées et datées
  → Agent Vérificateur (boucle de correction, sinon « à vérifier »)
  → Agent Préparation (checklist, voix, fiche imprimable)
  → Le citoyen coche ses papiers → un seul déplacement
```

## 6. Scénario concret

Sami, étudiant, écrit : **« n7eb n7el compte f banka, chnowa lezem ? »**. Idarati affiche la fiche « Compte bancaire » (source : BCT, vérifiée en novembre 2026) : dépôt de **20 DT**, **4 papiers** (CIN + copie, justificatif de domicile, certificat d'inscription, premier versement), agences BIAT, BNA, STB… Il coche **4 sur 4**, imprime la fiche et y va **une seule fois**.

## 7. Contraintes et responsabilité

- **Coût :** fiches fréquentes affichées directement et mises en cache, modèle léger ; gratuit pour les citoyens, financé par des licences pour municipalités, administrations et banques.
- **Mise à jour :** date de vérification sur chaque fiche ; les fiches anciennes sont revérifiées en priorité.
- **Fiabilité :** réponses sourcées et mention « informations indicatives » ; l'IA dit quand elle ne sait pas.
- **Données et inclusion :** aucun numéro de CIN demandé (loi 2004-63) ; voix et derja pour ceux qui lisent mal ; neutralité envers les banques.
