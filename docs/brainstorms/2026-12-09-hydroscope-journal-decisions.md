# Brief pour OpenSpec Explore — Restructuration du journal des décisions HydroScope

_Date : 2026-12-09 · Mode : multi-agents (6/6 retours)_

## Problème

Le fichier `journal_des_decisions.qmd` (Phase A) mélange des décisions actées, des orientations d'atelier et des propositions non validées sous un statut binaire `Validé / vide`. Quatre défauts factuels rendent le document dangereux pour la rédaction du CCF : D04 a `Instance` et `Statut` vides ; D05 porte la date `xxxx` ; l'ID D05 est dupliqué (l.19 socle Open Source, l.43 exclusion des données brutes = deux décisions différentes) ; le callout du 14/04 contredit en substance le « Validé » de D02 (06/04) sans que le tableau ne le signale. La section `@todo` (historisation 5/10 ans, pondération, canaux d'alerte) est datée d'avril alors que le découpage V1/V2 a déjà tranché les canaux d'alerte.

Conséquence : un lecteur du CCF (prestataire AMOA) peut conclure que le module multicritère est livrable en V1 et que trois interfaces distinctes sont attendues, alors que les échanges d'avril à août vont dans l'autre sens.

## Contexte technique

- Projet Quarto, sorties HTML / PDF (`eisvogel-pdf`) / DOCX ; `toc-depth: 3`, filtre `todo.lua`, callouts.
- Sources disponibles : `journal_des_decisions.qmd`, `réunion.txt` (20 réunions, 23/02 → 20/07), `tableau arbitrage.xlsx` (D01–D05 + ligne « Captage comme unité de gestion de référence », statut `atelier`, `id parent amendé = 3`).
- Gouvernance : HydroScope projet de l'ŒIL, DAVAR partenaire fort et financeur ; Marjolaine cheffe de projet, Hugo AMOA, Fabien demande un recentrage AMOA sur le fonctionnel et un CDC léger sur la technique.
- Statut des sources : les dates sont celles des échanges documentés, pas des validations formelles ; l'atelier de septembre n'a pas de validation finale retrouvée dans les éléments consultés.

## Options envisagées

**Option A — Table unique enrichie (architecte opt.1 / product opt.A).** Une table avec colonne Statut obligatoire. Avantage : faible coût, une seule source. Inconvénient : ne peut pas porter les garanties multicritère ni la nuance juillet/août ; le doublon D05 reste structurel.

**Option B — Trois sections thématiques + registre de contrôle (product opt.B, avocat adopté en débat).** Gouvernance / architecture / multicritère / données / prestation + registre en tête + ouverts en fin. Avantage : respecte le travail rédigé, lecture naturelle pour DAVAR et AMOA. Inconvénient : double maintenance tableau/fiche.

**Option C — Registre synoptique + fiche par décision, ID stable (architecte opt.3, UX opt.1).** Registre à 5 colonnes en tête ; une fiche par entrée portant les 9 champs ; le statut est une propriété révisable de la fiche, pas son emplacement. Avantage : résout le doublon D05 (D05/D06), rend D03→D04 visible sans filtre, fonctionne en HTML et PDF sans JavaScript. Inconvénient : coût de rédaction plus élevé.

**Option D — Conserver `Validé` et ajouter une colonne `Portée` (avocat opt.2).** `Validé — principes` pour D02/D03. Rejetée en l'état par le product-strategist : le mot « Validé » reste lu comme un engagement V1 par le prestataire.

##analyse comparative

| Option | Valeur | Complexité | Risques | Verdict |
|---|---|---|---|---|
| A — Table unique | Vue COPIL immédiate | Faible | D05 dupliqué, garanties multicritère perdues | Insuffisant |
| B — Thématique + registre | Lecture DAVAR/AMOA naturelle | Moyenne | Divergence registre/fiches | Partiellement retenue (registre en tête) |
| C — Registre + fiches ID stable | Traçabilité, réversibilité, HTML/PDF | Élevée à la rédaction | Verbosité PDF | **Retenu** |
| D — `Validé` + Portée | Respecte l'histoire | Moyenne | « Validé » lu comme commande V1 | Rejetée en l'état |

## Désaccords entre agents

1. **Cadrage dans le journal ou en préambule ?** L'avocat du diable voulait gouvernance/finalité/exclusions hors du journal (fourre-tout de statuts) ; product-strategist, UX et architecte voulaient les journaliser (consigne explicite de l'utilisateur). **Résolu en débat** : les deux agents cèdent sur l'emplacement — entrées dans le journal, mais avec le type d'entrée **`Cadrage explicité`**, distinct de `Validé / Orienté / Ouvert`, défini en légende en une phrase. Règle retenue : « Ces entrées fixent le périmètre dans lequel les décisions s'appliquent ; elles ne font pas l'objet d'un acte de validation et ne sont pas réversibles par un arbitrage. »
2. **Statut de D02/D03.** L'avocat proposait `Validé (principe)` ; le product-strategist craignait que cela n'autorise encore la commande. **Synthèse** : `Validé (principe)` **avec colonne `Portée` obligatoire** et règle « Validé (principe) autorise la conception, pas la commande ». D01 et D05 restent `Validé` nu.
3. **Alternatives écartées en section dédiée ou dans les fiches ?** Architecte : section dédiée. Product : champ dans chaque fiche. **Synthèse** : champ « motif et alternatives écartées » dans la fiche + encadré unique « Hors périmètre Phase A » alimenté par les lignes du registre.
4. **Ordre des chapitres : thématique ou par statut ?** Implementation-planner recommande le thématique avec un préalable de réconciliation (L0) : traiter D03/D02/D05 **avant** de répartir les entrées, sinon on recopie les contradictions. Architecte proposait l'ID stable avec statut révisable. **Synthèse** : les deux sont compatibles — préalable L0 de réconciliation + registre à ID stable + sections thématiques, le statut restant un champ de fiche.

## Recommandation

Structurer `journal_des_decisions.qmd` en : **légende des statuts → registre synoptique (ID · date · question · statut · décision remplacée) → trois sections (Décisions actées / Orientations à confirmer / Arbitrages en attente) + encadré Cadrage explicité en tête → fiches à 9 champs**.

Règles de rédiction impératives :
- Les 9 champs demandés portés **une seule fois**, dans la fiche : date · question à trancher · décision retenue · motif et alternatives écartées · valideur · impacts périmètre/coût/délai · source · statut · décision remplacée.
- D05 (socle Open Source) reçoit une vraie date ou « Date non renseignée dans la source » ; l'ancien D05 « exclusion des données brutes » devient **D06**.
- D03 est marquée **remplacée par D04 / juillet**, motif : rationalisation vers une application principale + services ; « 3 interfaces distinctes écartées ».
- Le module multicritère porte **mot pour mot**, dans le registre, l'architecture et la section multicritère : *« Module à arbitrer, chiffré séparément en option, hors V1 par défaut »*.
- Atelier de septembre : statut `Ouvert — validation finale non retrouvée`, jamais `Acté`.
- TODO redistribuée **hors de la section `@todo`** : historisation 5/10 ans et canaux d'alerte → arbitrages ouverts (canaux déjà reportés V2) ; pondération → orientations avec la DAVAR.
- Préalable L0 (implementation-planner) : réconcilier D01–D05 (maintenu / remplacé / requalifié) et verrouiller le gabarit avant d'écrire les fiches ; le callout du 14/04 et la `@todo` sont des données à **requalifier**, pas à recopier.

## Contraintes

- Ne pas écrire de code source, de spec ni de tâche OpenSpec.
- Ne journaliser que ce qui change périmètre, livrables, méthode ou responsabilités — pas le détail des corrections de fiches indicateurs.
- Ne pas trancher à la place des agents : les désaccords non résolus (colonne ci-dessous) restent visibles.
- Compatibilité HTML/PDF/DOCX : pas de filtre interactif, pas de couleur seule pour les statuts.
- **Ne pas laisser les arbitrages ouverts dans la section `@todo`** : le filtre `strip-todo.lua` peut les supprimer au rendu. Ils doivent figurer dans une section dédiée du journal.
- Ne pas recopier l'exclusion « données météorologiques » du D06 actuel : la pluviométrie est seulement **maintenue hors multicritère**, pas exclue du projet.

## Hypothèses à valider

1. Autorité de validation finale des pondérations : DAVAR seul, ŒIL seul, ou validation conjointe COPIL ?
2. Date et instance réelles du socle Open Source (D05) — `xxxx` aujourd'hui.
3. Existe-t-il un PV COPRO 06/04 et un compte-rendu OEIL 08/04 disant littéralement « validé » ?
4. L'atelier de septembre a-t-il produit un compte-rendu, même non signé, et qui en est le dépositaire ?
5. La liste Service de l'eau de la DAVAR est-elle partageable avec le prestataire et à quelle fréquence est-elle mise à jour ?
6. Le conseil scientifique est-il consultatif ou décisionnel sur normalisation, données manquantes, dépendances et combinaisons incohérentes ?
7. Fabien accepte-t-il le cadrage fonctionnel évolutif intégré au CDC plutôt que des notes autonomes par interface ?

## Risques

- **Dérive de périmètre** : multicritère lu comme livrable V1 à cause de D02 `Validé` → coût de chiffrage et avenant.
- **Dérive d'interface** : D03 lu comme toujours actif → livraison de 3 écrans au lieu d'une application + services.
- **Réécriture rétroactive** : retirer le mot « Validé » là où un PV l'a écrit → perte de légitimité auprès de la DAVAR. Mitigée par `Validé (principe)` + Portée, pas par suppression.
- **Comparabilité territoriale** : entre données homogènes et richesse inégale à lacunes visibles, un choix non tracé rend les indicateurs agrégés (D06) comparés à tort entre provinces.
- **Atelier de septembre** : des résultats non validés deviennent des faits acquis par omission.

## Questions à clarifier

- Qui arbitre l'unité de distribution (accès, autorisations, liens captages, anti double comptage des populations) — COPRO ou groupe de travail DAVAR, et quelle échéance ?
- Unités spatiales et agrégation : captage / bassin / PPE / maille, H3 ou autre, règles de passage entre échelles — D01 (BVAEP) reste-t-elle l'unité de référence unique ?
- Comparabilité territoriale : homogénéité ou lacunes visibles ?
- Pondération : juillet (poids internes fixés + 4 familles ajustables) et août (tous poids modifiables + jeux de référence) sont-ils deux étapes ou deux versions concurrentes ?
- Répartition interne / prestataire (modèle, traitements, interfaces, maintenance) : plusieurs répartitions envisagées, aucune clôture.
- Le référentiel DAVAR est-il déjà formalisé et livrable au prestataire ?

## Périmètre minimal viable

Un journal en trois blocs + cadrage, avec : (1) légende des statuts ; (2) registre à 5 colonnes ; (3) 3 entrées `Cadrage explicité` ; (4) D01, D02, D03, D04, D05, D06 corrigés ; (5) les orientations socle V1/options V2, interface commune, explorateur de priorisation, responsabilités ŒIL/DAVAR ; (6) liste des arbitrages en attente avec propriétaire et instance à nommer ; (7) 3 mentions identiques sur le multicritère hors V1.

Hors périmètre de cette passe : correction détaillée des fiches indicateurs, choix définitif des sources OS, sélection du prestataire, chiffrage réel du module multicritère.

## Critères de décision

- Aucune entrée sans statut ni sans source.
- Aucune proposition de juillet/août présentée comme engagement de réalisation.
- `Validé (principe)` toujours accompagné d'une Portée ; `Cadrage explicité` toujours défini en légende.
- Chaque changement de cap porte un ID de décision remplacée (D03 → D04/juillet).
- Le journal et la liste des arbitrages en attente sont deux objets distincts, sans chevauchement.

## Handoff

Commande proposée : `/opsx:explore Analyse le brief docs/brainstorms/2026-12-09-hydroscope-journal-decisions.md et détermine l'approche la plus adaptée à ce dépôt.`
