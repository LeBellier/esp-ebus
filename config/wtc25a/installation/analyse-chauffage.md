# Analyse chauffage – chaudière Weishaupt (condensation)

Journal d'analyse et d'optimisation de la consommation de gaz. Ajouter les nouvelles
entrées en haut de la section « Historique des changements ».
Principe de la régulation par HA : voir [etude-regulation-home-assistant.md](etude-regulation-home-assistant.md).

**Pour toute analyse de consommation, partir de Gazpar** (`sensor.gazpar2`, intégration `gazpar`,
déjà dans le tableau Énergie de HA). Utiliser l'attribut `daily` de l'entité (kWh, m³ et
`temperature_degC` de GrDF par jour) plutôt que les statistiques HA, qui arrivent par paquets
(jours à 0 puis jours doublés). Données publiées avec 1 à 2 jours de retard.
Comparer à température extérieure égale : régression kWh/jour = a + b × T sur une période de réglage
stable, puis écart du jour mesuré au modèle. Eau chaude seule ≈ 5,3 kWh/jour (moyenne juillet–août 2026).
Les indicateurs eBUS (démarrages, charge brûleur) servent à expliquer, pas à mesurer le gaz.

## Contexte de l'installation (au 10/12/2026)

- Chaudière Weishaupt à condensation + régulateur WTC, lus/écrits via l'adaptateur esp-eBus (MQTT → HA).
- Régulateur en **mode normal permanent** depuis le 01/12/2026 : seule la consigne normale
  (`number.esp_ebus_wtc_heating_normal_setpoint`) compte ; la réduite reste à 14 °C.
  Contrainte du régulateur : hors-gel (10) ≤ réduite ≤ normale, sinon écriture ignorée.
- Sonde d'ambiance du régulateur dans le **couloir** (`sensor.esp_ebus_wtc_heating_room_temperature`, ~15–16 °C).
- 6 thermostats de pièce (climate.*) : salle_de_jeux, ch_come, salon, ch_parents, ch_marceau, ch_agathe.
  `binary_sensor.demande_chauffage_pieces` = au moins une pièce demande.
- Automatisation active : **« Chaudiere - regulation couloir »** (`automation.chaudiere_regulation_couloir`),
  recalcul toutes les 10 min :
  - demande : normale = T_couloir + décalage + gain × D (D = plus grand écart consigne − mesure
    des thermostats en chauffe), bornée [14 ; plafond], arrondie à 0,5.
  - sans demande : normale = T_couloir − 1,5 (≥ 14) → le régulateur coupe la pompe.
  - Réglages : `input_number.chaudiere_regulation_decalage_couloir`, `..._gain_ecart`, `..._plafond`.
  - Plafond 22 ≈ départ 65 °C (d'après la description de l'automatisation).
- Ancienne automatisation « Chaudiere - relance » : désactivée (ne pas activer les deux en même temps).
- Eau chaude sanitaire : consigne 50 °C, charges vers 6 h et 18 h (départ ~70 °C pendant la charge).
- Compteur de gaz : Gazpar dans HA (`sensor.gazpar2`), consommation journalière avec 1 à 2 jours de retard.

## Constats du 10/12/2026 (données des 24 h et des 14 jours précédents)

Extérieur 4–7 °C en moyenne journalière.

1. **Cycles courts du brûleur (problème principal)**
   - 87 démarrages en 24 h ; marche moyenne ≈ 5 min, souvent 1 min 30 à 3 min.
   - Motif répétitif de 10 h à 19 h : ~2–3 min de marche / exactement 5 min d'arrêt
     (temporisation anti-cycle de la chaudière), puis redémarrage.
   - Rafales de marches de 30 s vers 6 h 23 et 18 h 23 (charge eau chaude).
2. **Départ trop chaud pour condenser**
   - Départ moyen 40–50 °C, mais pointes à 65–70 °C tous les jours.
   - De 6 h à 11 h, consigne de départ du circuit à 60–65 °C (consigne d'ambiance active
     poussée à 25 °C à 6 h puis redescendant lentement).
   - Il faut un retour < ~55 °C (idéalement < 45 °C) pour condenser.
3. **Cause** : gain 3 et plafond 25 (montés le 07/12/2026). À la relance du matin, D est grand →
   consigne au plafond → départ 65 °C. Pendant ce temps, les têtes thermostatiques ferment
   (pièces déjà au-dessus de leur consigne : salon 19,4/18, parents 19,2/18) → eau qui ne circule
   presque plus → chaudière qui atteint vite sa température → arrêt → redémarrage 5 min après.
4. Brûleur jusqu'à 82 % de charge. **Correction après lecture de la notice** : 82 % est la
   puissance d'allumage de la WTC 25 (paramètre A8 = 82 %). Ce pic revient donc à **chaque
   démarrage**, ce n'est pas le niveau de modulation normal. Chaque démarrage coûte un passage à 82 %.
5. Les 5 min d'arrêt entre deux marches correspondent exactement à **P 34 « Verrouillage brûleur
   courts-cycles » = 5 min** (valeur d'usine, confirmée sur l'installation). P 32 était aussi à
   l'usine (3 K). Les deux ont été augmentés le 10/12/2026 au soir (voir l'historique).
6. Taux d'erreur eBUS de l'adaptateur : 18,6 % (à surveiller, sans rapport direct avec le gaz).

## Paramètres de la chaudière et du régulateur (ajout du 10/12/2026)

### Lus par eBUS sur le régulateur (adresse 35) le 10/12/2026

| Paramètre | N° | Valeur lue | Trame brute | Commentaire |
|---|---|---|---|---|
| Température de départ maximale | 352 | **65 °C** | `8a02` = 650 ÷ 10 | Explique la consigne de départ qui plafonne à 65 °C. C'est la limite du régulateur, en plus du plafond de HA. |
| Pente de la courbe de chauffe | 175 | **8,0** | `5000` = 80 ÷ 10 | Échelle à confirmer. La plage 0,2–4 de `wtc25a-unused.json` ne colle pas avec 8,0 ; sur la chaudière, P 22 va de 2,5 à 40 (usine 12,5), donc 8,0 est probablement sur la même échelle. |

Méthode : commandes de lecture seule ajoutées temporairement à l'adaptateur (`/api/v1/app/commands/insert`,
en mémoire vive, sans sauvegarde), lues, puis retirées. La pente a dû être lue avec le profil
`int16_celsius_div10`, car le profil `int16_div10` du README n'existe pas dans le firmware ;
le firmware renvoie alors l'erreur trompeuse « Missing required field: fields[0].position »
(un profil inconnu arrête l'analyse des champs suivants, puis le contrôle de `position` écrase le vrai message).
**Corrigé le 10/12/2026 dans le firmware** (branche `wifi-reboot-timeout`, commits 67c4624 et c4bfdfb) :
`src/app/command.cpp` garde l'erreur « Unknown data profile », avec un test ajouté ;
`profiles/data_profiles_user.json` créé en local avec les 5 profils du README wtc25a (fichier ignoré
par git, actif après recompilation et flash) ; plage de la pente corrigée en 2,5–40 dans `wtc25a-unused.json`.
Flash de ce firmware pas encore fait au 10/12 au soir (OTA en échec, lien Wi-Fi de l'adaptateur instable).

Les deux paramètres ont une commande d'**écriture** connue (`350903042800` pour 352,
`350903040E01` pour 175). Ces écritures **n'ont pas encore été testées**.

### Paramètres de l'écran de la chaudière (automate de combustion)

Source : notice de montage et de mise en service WTC 15…32-A, réf. 83247604 1/2016-10,
chap. 6.3.2 (tableau des paramètres), 6.7, 6.8 et 7.5.
Accès : bouton rotatif → symbole clé → **code 11** → menu Paramètres (P).
**Ces paramètres ne sont pas accessibles par eBUS** : aucune définition dans les deux dépôts
pour l'adresse 08. La seule piste serait d'espionner le bus pendant un réglage à l'écran ou avec WCM-Diagnose.

D'après l'allumage à 82 % (A8) et le démarrage différé à 32 % (A11), la chaudière est
probablement une **WTC 25-A** (puissance brûleur 6,9–24 kW). À confirmer sur la plaque signalétique.

| Param. | Nom (notice) | Plage | Usine | Proposition | Effet attendu |
|---|---|---|---|---|---|
| **P 34** | Verrouillage brûleur courts-cycles | 1…15 min, --- = off | 5 | **fait : 5 → 10** (10/12) | Moins de démarrages : c'était exactement la pause de 5 min observée. 15 possible si besoin. |
| **P 32** | Différentiel de température départ | +1…7 K | 3 | **fait : 3 → 6** (10/12) | Arrêt plus tard, redémarrage plus bas : marches plus longues. Maximum 7. |
| **P 37** | Puissance maximale chauffage | 32…100 % (WTC 25) | 100 | **50–60** | Moins de surpuissance, la chaudière module plus longtemps. Contrôler la combustion après coup (chap. 7.5). |
| P 36 | Puissance minimale | 32…100 % | 32 | garder | Déjà au minimum. |
| P 31 | Température de départ maximale (chaudière) | jusqu'à 85 − P 32 | 78 | **fait : 78 → 65** (10/12) | Limite côté chaudière, en plus de 352 (65 °C) sur le régulateur. Peut plafonner la charge ECS (50 + P 50 = 70 °C demandés) : surveiller la durée des charges. |
| P 40 / P 41 | Pompe : post-fonctionnement / continu ; durée de post-fonctionnement | 0/1 ; 1…60 min | 0 ; 3 | à voir | Une pompe en continu évite que la sonde du couloir « décroche » ; à évaluer avec la régulation HA. |
| P 42 / P 43 | Puissance min / max de la pompe en chauffage | 20 %…P 43 ; P 42…100 % | 40 ; 70 (WTC 25) | max 50–60 | Débit plus faible, donc retour plus froid et meilleure condensation. Vérifier que toutes les pièces chauffent. |
| **P 50** | Surélévation du départ pour la charge ECS | 10…30 K | 20 | **10–15** | Explique le départ à 70 °C pendant la charge (50 + 20). Moins chaud = meilleure condensation, charge un peu plus longue. |
| **P 51** | Différentiel de commutation ECS | −3…−10 K | −3 | **−6 à −8** | Moins de recharges pour 3 °C perdus : explique les rafales de marches de 30 s à 6 h 23 et 18 h 23. |
| P 52 | Temps de charge maximal ECS | 10…60 min | 30 | garder | |
| P 21 / P 22 | Isolation / pente (chaudière) | – | – | sans effet | Utilisés seulement sans WCM-FS : ici c'est le régulateur (175) qui compte. |
| A8, A11 | Puissance à l'allumage / démarrage différé | – | 82 % / 32 % | ne pas toucher | A8 relève du réglage de combustion (SAV). |

Liste complète du menu installateur (Info, P, A, défauts) : [menu-installateur-wtc.md](menu-installateur-wtc.md).

Remarque : P 34 et P 32 ont été augmentés le 10/12 (10 min, 6 K). Les leviers qui restent côté chaudière sont
P 37 (puissance max, avec contrôle de combustion), P 42/43 (pompe), P 50/51 (eau chaude).


## Pistes d'amélioration (du plus rentable au moins rentable)

### A. Home Assistant (gratuit)
1. Plafond 25 → 21–22 (départ maximum ~55 °C). **Fait le 10/12 (22).**
2. Gain 3 → 1–1,5. **Fait le 10/12 (1,5).**
3. Remplacer la relance brutale du matin par une relance progressive (démarrer vers 5 h 30, consigne modérée).
4. Mesurer : compteur de démarrages par jour et temps de marche par jour (**faits le 10/12**),
   consommation de gaz : Gazpar déjà présent dans HA (`sensor.gazpar2`).

### B. Chaudière / régulateur (installateur ou eBUS)
Détail des paramètres dans « Paramètres de la chaudière et du régulateur ».
5. Limiter la puissance maximale en chauffage : **P 37** sur l'écran de la chaudière, 100 → 50–60 %.
6. Pause anti-cycle **P 34** (5 → 10 min) et différentiel **P 32** (3 → 6 K). **Fait le 10/12.**
7. Baisser la température de départ maximale du régulateur **352** (65 → 55 °C, écriture eBUS possible
   mais pas encore testée), et éventuellement la pente **175** (8,0).
8. Eau chaude : **P 51** (−3 → −6 à −8 K), **P 50** (20 → 10–15 K), une seule charge par jour si le ballon suffit.

### C. Circuit de chauffage
9. Au moins un radiateur sans tête thermostatique dans la zone de la sonde (couloir), ou vérifier le by-pass.
10. Équilibrage des radiateurs + pompe en vitesse fixe basse ou en pression proportionnelle (objectif : retour 15–20 °C plus froid que le départ).
11. Mesurer la température de retour (sonde collée sur le tuyau, ou valeur eBUS si la chaudière la donne).

### D. Classiques
- −1 °C dans les pièces ≈ −7 % de consommation (chambres souvent 1 °C au-dessus de leur consigne).
- Purger les radiateurs, vérifier la pression du circuit.

Gain estimé avec A1, A2, B5, B6 : ~10–15 % de gaz (estimation, à confirmer par la mesure) ;
objectif < 20–30 démarrages par jour.

## Indicateurs à suivre

| Indicateur | Entité | Avant (10/12/2026) | Objectif |
|---|---|---|---|
| **Gaz / jour (indicateur principal)** | `sensor.gazpar2`, attribut `daily` (kWh + température GrDF) | 88 kWh à 6,5 °C (10/12) ; modèle 06–10/12 : 97,6 − 1,65 × T ; modèle 28/11–05/12 : 82,5 − 3,76 × T | baisser à température égale, sans perte de confort |
| Démarrages brûleur / jour | `sensor.esp_ebus_chaudiere_demarrages_bruleur_aujourd_hui` (history_stats, compte les passages à `Running` depuis minuit) | 87 / 24 h (79 entre minuit et 20 h) | < 20–30 |
| Temps de marche brûleur / jour | `sensor.esp_ebus_chaudiere_temps_de_marche_bruleur_aujourd_hui` (history_stats, heures en `Running` depuis minuit) | ≈ 7,2 h / 24 h | moins d'heures à confort égal, en marches plus longues |
| Départ max | `sensor.esp_ebus_boiler_temperature_flow` | 65–70 °C | ≤ 55 °C |
| Consigne départ circuit | `sensor.esp_ebus_wtc_heating_supply_setpoint_hc` | jusqu'à 65 °C | ≤ 55 °C |
| Charge brûleur moyenne / jour | `sensor.esp_ebus_boiler_burner_load` | 12–20 % | – |
| Confort pièces | climate.* (current_temperature vs temperature) | OK, souvent +1 °C | à garder ≥ consigne |

## Historique des changements

- **14/12/2026** – Bilan (aucun changement de réglage). Gazpar connu jusqu'au 12/12 (le plafond 20 n'y est pas encore).
  - Gaz normalisé par l'écart intérieur − extérieur : (kWh du jour − 5,3) ÷ (moyenne des 6 pièces − T ext).

    | Période | Réglage | kWh/K (T GrDF) | kWh/K (sonde rue) | Pièces (moy.) |
    |---|---|---|---|---|
    | 29/11–05/12 | relance 21, puis couloir plafond 16 | **4,3** | **5,1** | 17,8–18,5 |
    | 06–10/12 | gain 3, plafond 22–25 | 5,7 | 6,0 | 17,6–17,9 |
    | 11–12/12 | gain 1,5, plafond 22, P 34/P 32 | 5,9 | 6,5 | 18,2 |

    Environ +25–35 % par rapport au 29/11–05/12, sans pièces plus froides à cette période. 11–12/12 : 2 jours seulement (12/12 = samedi).
  - Pompe : ~9–10 h/jour les 01–03/12, 14–18 h/jour depuis le 05/12. 13/12 : 43 démarrages, brûleur 8,4 h
    (marche moyenne 12 min), pompe 13,6 h, 8 charges ECS (1,6 h).
  - Salle de jeux (confort 18,5, la plus haute des 6) : max 18,15 °C le 13/12, jamais à sa consigne, puis 16,7 °C de 19 h à 21 h
    (après le plafond 20, ou fin du soleil) → demande quasi continue de 6 h à 22 h : c'est elle qui fait tourner la pompe.
  - Pièces sans thermostat HA plus chaudes depuis le 11/12 (moyennes journalières) : bureau 15,5–16,0 → 16,4–17,1 ;
    Ch Marceau bas 15,5–16,2 → 17,4–18,2 ; Ch Agathe bas 13,8–16,6 → 16,3–17,4. Salon 19,3–19,4 pour une consigne de 18.
  - Hypothèse : le gaz suit surtout la durée de circulation (pompe longue = pièces non régulées chauffées), plus que
    la température de départ. Pistes proposées, non appliquées : robinets des pièces non régulées, salle de jeux 18,5 → 18
    (ou radiateur à vérifier), essai de 4–5 jours avec « Chaudiere - relance » à la place de « regulation couloir », comparé en kWh/K.

- **13/12/2026 ~14 h 30** – `input_number.chaudiere_regulation_plafond` 22 → **20** (gain 1,5 et décalage 3 inchangés).
  But : couper le pic de consigne de départ (62–64 °C) à la relance de 6 h. Retour arrière : remettre 22.
  À vérifier : Gazpar à température égale (modèle 06–10/12 et jour du 11/12 : 76 kWh à 6,9 °C),
  consigne de départ max le matin, pièces à consigne avant le lever. Prochaine étape prévue dans 2–3 jours :
  P 50 20 → 15 K et P 51 −3 → −6 K à l'écran de la chaudière.
- **13/12/2026** – Bilan des réglages du 10/12 au soir (aucun changement de réglage ce jour).
  Gazpar trouvé dans HA (`sensor.gazpar2`) : il devient l'indicateur principal (voir en tête de fichier).
  - Démarrages : 87 (10/12) → 50 (11/12) → ≥ 48 (12/12) ; à 6,2 °C dehors les deux jours (10 et 12/12) : −45 %.
    En journée, un démarrage toutes les 15–20 min au lieu de 7–8 min. Confort des pièces OK.
  - Gaz (Gazpar) : 88 kWh le 10/12 (6,5 °C) → 76 kWh le 11/12 (6,9 °C). Environ −12 % par rapport
    au modèle de la période 06–10/12 (gain 3, plafond 25), mais environ +35 % par rapport à la période
    28/11–05/12 (plafond 16). Le surcoût vient de la hausse gain/plafond des 06–07/12.
  - Toujours mauvais : départ à 70–71 °C (charges ECS vers 5 h, 13 h, 15 h, 19 h, P 31 ne les limite pas)
    et consigne de départ à 62–64 °C à la relance de 6 h (normale au plafond 22 de 6 h à 7 h 45).
  - À voir : confort avec le plafond 16 avant le 06/12 ; données Gazpar du 12 et 13/12.

- **10/12/2026 ~22 h** – Documents d'installation déplacés du dépôt ebusd-configuration-weishaupt vers
  `esp-ebus-firmware/config/wtc25a/installation/` (CLAUDE.md à la racine du firmware).
  Mise à jour OTA du firmware (branche `wifi-reboot-timeout` : redémarrage si Wi-Fi coupé, message
  « Unknown data profile ») en échec : 22 % en espota, timeout en HTTP ; 80 % de pertes de paquets
  vers l'adaptateur (RSSI -64 dBm), MQTT déconnecté. Essai à faire par l'interface web.

- **10/12/2026 ~21 h 30** – Réglé à l'écran de la chaudière (code installateur 11 confirmé) :
  **P 32 3 → 6 K**, **P 34 5 → 10 min**, **P 31 78 → 65 °C**. Retour arrière : remettre 3, 5 et 78.
  À vérifier : démarrages par jour (référence 87), durée des marches, confort, i 40 / i 41 à l'écran.
  Création de [menu-installateur-wtc.md](menu-installateur-wtc.md).
- **10/12/2026 ~21 h** – Lecture eBUS (sans écriture) : 352 = 65 °C, 175 = 8,0. Commandes temporaires
  retirées de l'adaptateur après lecture (jeu de 19 commandes inchangé). Ajout des paramètres
  P xx de la notice 83247604.
- **10/12/2026 ~20 h 20** – `input_number.chaudiere_regulation_plafond` 25 → **22** ;
  `input_number.chaudiere_regulation_gain_ecart` 3 → **1,5** (décalage inchangé à 3).
  Création du helper history_stats « Chaudiere demarrages bruleur aujourd'hui »
  (entry 01M9GPWWRXPZK0R7HHEYCQPHQA) et « Chaudiere temps de marche bruleur aujourd'hui »
  (entry 01M9GQ126976A67AWE93JSXZC5). Retour arrière : remettre 25 et 3.
  À vérifier dans les jours suivants : confort du matin (pièces à consigne avant le lever ?),
  nombre de démarrages, pointes de départ.
- 07/12/2026 – plafond 22 → 25, gain réglé à 3 (avant cette analyse).
- 06/12/2026 – gain passé à 3 ; plafond 16 → 22.
- 01/12/2026 – régulateur en mode normal permanent.
