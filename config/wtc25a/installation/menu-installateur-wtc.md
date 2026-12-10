# Menu installateur de la chaudière WTC 15…32-A

Source : notice de montage et de mise en service Weishaupt WTC 15…32-A, réf. **83247604 1/2016-10**
(chap. 6.3, 6.11, 10.2), [PDF Weishaupt](https://www.weishaupt.de/uploads/tx_weishaupt_documents/documents/83247604_10_16.pdf).
Les valeurs d'usine sont celles de la **WTC 25-A**, sauf mention contraire. Le modèle est
déduit de A8 = 82 % et de A11 = 32 % : à confirmer sur la plaque signalétique.

Analyse de la consommation et historique des réglages : voir [analyse-chauffage.md](analyse-chauffage.md).

## Accès

1. Tourner le bouton rotatif : le groupe de symboles apparaît.
2. Placer le curseur sous le symbole **clé**, appuyer sur la touche de validation.
3. Sélectionner le **code 11** (confirmé sur l'installation le 10/12/2026), valider.
4. Choisir un des trois sous-menus : **1 Info (i)**, **2 Paramètres (P)**, **3 Mémoire de défauts**.
5. Pour sortir : tourner jusqu'à **ESC**, valider.

Modifier un paramètre : valider (la valeur clignote), tourner, valider pour enregistrer.
Selon la configuration de l'installation, certains paramètres ou certaines valeurs ne sont pas affichés.

**Accès eBUS** : aucun paramètre P ni A n'a de commande eBUS connue (automate de combustion, adresse 08,
voir [valeurs-disponibles.md](valeurs-disponibles.md)). Ils se règlent à l'écran (P) ou avec le logiciel
WCM-Diagnostic (A). Les paramètres du régulateur (171…383, adresse 35) sont décrits dans
[valeurs-lecture-ecriture.md](valeurs-lecture-ecriture.md).

## 1. Menu Info (lecture seule)

(R) = peut être remis à zéro en appuyant 2 s sur la touche de validation.

| N° | Valeur | Unité | Remarque |
|---|---|---|---|
| **Système** | | | |
| i 10 | Phase de fonctionnement | – | 0 brûleur arrêté · 1 contrôle ventilateur à l'arrêt · 2 vitesse de préventilation atteinte · 3 préventilation · 4 vitesse d'allumage atteinte · 5 allumage (temps de formation de flamme, 10 = 1,0 s) · 6 brûleur en service · 7 contrôle des vannes gaz · 8 post-ventilation |
| i 11 | Puissance | % | |
| i 12 (R) | Température extérieure pondérée | °C | |
| i 13 | Consigne | °C ou % | Chaudière seule : consigne de départ · cascade : consigne de puissance · DDC : consigne de température · WCM-FS / WCM-EM / B1 : demande de chaleur maximale |
| i 14 | Valeur de base SCOT® | pts | Remplacer l'électrode d'ionisation si WTC 15 < 70, **WTC 25 < 75**, WTC 32 < 78 |
| i 15 | Signal d'entrée commande à distance | mA | 4…20 mA |
| **Actionneurs** | | | |
| i 20 | Mode de fonctionnement | – | H chauffage · W eau chaude |
| i 21 | Signal de commande de la vanne gaz | % | |
| i 22 | Consigne de puissance du circulateur | % | |
| i 23 | Vitesse du ventilateur | tr/min × 10 | |
| **Sondes** | | | |
| i 30 | Température de départ | °C | |
| i 31 | Température des fumées | °C | |
| i 32 | Signal d'ionisation (consigne SCOT®) | pts | |
| i 33 | Température extérieure | °C | |
| i 34 | Température ECS | °C | |
| i 37 | Débit volumétrique (exécution C) | l/min | |
| i 38 | Température haute du ballon tampon (B10) | °C | |
| i 39 | Température bouteille casse-pression / basse du ballon tampon (B11) | °C | |
| **Info système** | | | |
| i 40 (R) | **Nombre de démarrages du brûleur du jour** (0…999) | – | À comparer avec le compteur HA `sensor.esp_ebus_chaudiere_demarrages_bruleur_aujourd_hui` |
| i 41 (R) | **Heures de fonctionnement du brûleur du jour** (0…255) | h | À comparer avec `sensor.esp_ebus_chaudiere_temps_de_marche_bruleur_aujourd_hui` |
| i 42 | Démarrages du brûleur (total) | × 1000 | |
| i 43 | Heures de fonctionnement du brûleur (total) | h × 100 | |
| i 44 | Version du logiciel WCM-CPU | – | |
| i 45 (R) | Temps écoulé depuis le dernier entretien | h × 10 | |

## 2. Menu Paramètres (réglables à l'écran)

Colonne « Relevé » : valeur lue sur l'installation (date). Vide = pas encore relevée.

### Configuration de base

| N° | Paramètre | Plage | Usine | Relevé |
|---|---|---|---|---|
| P 10 | Configuration de la chaudière | voir chap. 7.2 (`---` = relancer la détection) | – | |
| P 11 | Type de gaz | E gaz naturel · EA gaz naturel avec clapet de fumées · F propane | E | |
| P 12 | Adresse chaudière | 1 chaudière seule · A…E cascade / DDC (1 et A : alimentation eBUS active ; B…E : via P 71) | 1 | |
| P 13 | Fonction de la sortie MFA1 | 0 signal de marche (vanne gaz 1) · 1 signal de défaut · 2 pompe d'alimentation (chauffage + ECS) · 3 pompe du circuit de chauffage · 4 pompe de charge ECS / vanne 3 voies · 5 pompe de bouclage ECS · 6 bouclage via WCM-FS · 7 pompe de circuit via WCM-FS #1, #1+2 | 1 | |
| P 14 | Fonction de la sortie VA1 | mêmes choix que P 13 | 1 | |
| P 15 | Fonction de l'entrée H1 | 0 libération chauffage · 1 circuit réduit / normal · 3 veille avec hors-gel | 1 | |
| P 17 | Fonction de l'entrée H2 | 0 libération ECS · 1 ECS réduit / normal · 2 chauffage à niveau fixe · 3 verrouillage brûleur | 1 | |
| P 18 | Niveau fixe de chauffage (si P 17 = 2) | 8 °C…P 31 | 60 | |

### Régulation selon la température extérieure

P 21 et P 22 ne servent qu'**en l'absence de WCM-FS** ou si celui-ci est en panne. Ici, c'est la pente du régulateur (175) qui compte.

| N° | Paramètre | Plage | Usine | Relevé |
|---|---|---|---|---|
| P 20 | Correction de la sonde extérieure | −4…4 K | 0 | |
| P 21 | Isolation du bâtiment | 0 faible · 1 bonne | 0 | |
| P 22 | Pente de la courbe de chauffe | 2,5…40 · `---` = off | 12,5 | |
| P 23 | Protection hors-gel de l'installation | −10…10 °C | 5 | |

### Générateur de chaleur

| N° | Paramètre | Plage | Usine | Relevé |
|---|---|---|---|---|
| P 30 | Température de départ minimale | 8 °C…(P 31 − P 32) | 8 | |
| **P 31** | Température de départ maximale | (P 30 + P 32)…(85 °C − P 32) | 78 | **65** (modifié le 10/12/2026, avant : 78) |
| **P 32** | Différentiel de température de départ (arrêt à consigne + P 32, redémarrage à consigne − P 32) | +1…7 K | 3 | **6** (modifié le 10/12/2026, avant : 3) |
| P 33 | Température de sécurité des fumées | 80…120 °C | 120 | |
| **P 34** | Verrouillage brûleur anti-courts-cycles | 1…15 min · `---` = off | 5 | **10** (modifié le 10/12/2026, avant : 5) |
| P 35 | Débit de gaz à l'allumage | 5…31 % | 16 (WTC 15/25), 13 (WTC 32) | |
| P 36 | Puissance minimale | 32…100 % (WTC 15 : 33, WTC 32 : 31) | 32 | |
| P 37 | Puissance maximale en chauffage | 32…100 % | 100 | |
| P 38 | Puissance maximale en ECS | 32…100 % | 100 | |
| P 39 | Correction O2 sur toute la plage de puissance (avec analyseur uniquement) | −0,5…1,0 pt | 0,0 | |

### Circulateur

| N° | Paramètre | Plage | Usine | Relevé |
|---|---|---|---|---|
| P 40 | Pompe en mode chauffage | 0 post-fonctionnement · 1 continu | 0 | |
| P 41 | Durée de post-fonctionnement (si P 40 = 0) | 1…60 min | 3 | |
| P 42 | Puissance minimale de la pompe en chauffage | 20 %…P 43 | 40 | |
| P 43 | Puissance maximale de la pompe en chauffage | P 42…100 % | 70 (WTC 15 : 60, WTC 32 : 90) | |
| P 44 | Optimisation de la bouteille casse-pression | 1…7 K · `---` = off | 4 | |
| P 45 | Puissance de la pompe en ECS | 20…100 % | 60 (exécution C : 80) | |

Note (chap. 6.8) : avec sonde extérieure et en mode normal, la pompe tourne en continu quel que soit P 40.

### Eau chaude – exécution W (ballon)

| N° | Paramètre | Plage | Usine | Relevé |
|---|---|---|---|---|
| P 50 | Surélévation du départ pour la charge ECS | 10…30 K | 20 | |
| P 51 | Différentiel de commutation ECS (redémarrage à consigne + P 51) | −3…−10 K | −3 | |
| P 52 | Temps de charge maximal ECS | 10…60 min · `---` = off | 30 | |
| P 53 | Abaissement de la consigne ECS en mode réduit (si P 17 = 1, sans WCM-FS) | −5…−20 K | −15 | |

### Eau chaude – exécution C (instantanée)

| N° | Paramètre | Plage | Usine | Relevé |
|---|---|---|---|---|
| P 60 | Température de maintien de l'ECS | 30…60 °C · `---` = off | 55 | |
| P 61 | Différentiel d'enclenchement du maintien | −15…−30 K | −15 | |
| P 62 | Surélévation de puissance booster | 1 · `---` = off | 1 | |

### Système et entretien

| N° | Paramètre | Plage | Usine | Relevé |
|---|---|---|---|---|
| P 70 | Intervalle d'entretien | 100…500 h × 10 · `---` = off | 300 | |
| P 71 | Alimentation eBUS (si P 12 = A…E) | `---` inactif · 1 actif | 1 | |
| P 72 | Correction O2 en bas de plage (jusqu'à ~50 %, avec analyseur uniquement) | −0,5…0,5 pt | 0,0 | |

## 3. Paramètres A (logiciel WCM-Diagnostic uniquement)

Pas accessibles depuis l'écran. Ils demandent le câble PC et le logiciel WCM-Diagnostic (réf. 481 000 00 43 2).
(S) = paramètre de sécurité : modification seulement avec l'accord du SAV Weishaupt.

| N° | Paramètre | Plage | Unité | WTC 15 | WTC 25 | WTC 32 |
|---|---|---|---|---|---|---|
| A1 | Action proportionnelle (P), départ chauffage | 1…255 | × 0,25 | 110 | 110 | 110 |
| A2 | Action intégrale (I), départ chauffage | 1…7 | × 0,125 s | 2 | 2 | 2 |
| A3 | Action dérivée (D), départ chauffage | 0…63 | × 0,032 s | 32 | 32 | 32 |
| A4 | Action P, régulation chauffage + ECS | 1…255 | × 0,25 | – | 50 | – |
| A5 | Action I, régulation chauffage + ECS | 1…3 | × 0,125 s | – | 1 | – |
| A6 | Action D, régulation chauffage + ECS | 0…63 | × 0,032 s | – | 20 | – |
| A7 (S) | Écart maximal départ / fumées | 20…45 | K | 45 | 45 | 45 |
| A8 | Puissance à l'allumage | 50,0…90,0 | % | 84 | **82** | 62,1 |
| A9 (S) | Gradient maximal du départ | 0,5…1,5 | K/s | 1,0 | 1,0 | 1,0 |
| A10 | Vitesse maximale du ventilateur | S8−600…S8 | tr/min | 4380 | 4500 | 5940 |
| A11 | Puissance pendant le démarrage différé | P 36…P 37 | % | 33 | **32** | 31 |
| A12 | Pressostat gaz (GDW) | 0…1 | – | 0 | 0 | 0 |

## 4. Mémoire de défauts

Garde les **6 derniers défauts** avec l'état de l'installation au moment du défaut.
Menu 3 → le dernier défaut s'affiche en « défaut 1 », tourner le bouton pour voir les défauts 1…6.
Codes et état de l'installation : chap. 10.2 de la notice.
Par eBUS, l'historique est lisible avec le télégramme `ErrorHistory` (voir [valeurs-disponibles.md](valeurs-disponibles.md)).

## Puissances de la gamme (chap. 3.5.6)

| | WTC 15-A | WTC 25-A | WTC 32-A |
|---|---|---|---|
| Puissance brûleur | 4,0…14,0 kW | 6,9…24,0 kW (booster 28 kW) | 9,4…31,0 kW |
| Puissance chaudière 80/60 °C | 3,8…13,7 kW | 6,7…23,6 kW | 9,1…30,2 kW |
| Puissance chaudière 50/30 °C | 4,3…14,7 kW | 7,5…25,2 kW | 10,2…32,0 kW |
