# Valeurs en lecture et écriture – régulateur WTC (adresse 35)

Source : fichiers `weishaupt/*.inc` et `_templates.csv` du dépôt [ebusd-configuration-weishaupt](https://github.com/J0EK3R/ebusd-configuration-weishaupt). Les adresses **08** (automate) et **f6** (broadcast) sont en lecture seule, voir [valeurs-disponibles.md](valeurs-disponibles.md). Version vérifiée au format de l'adaptateur : [../README.md](../README.md).

## Format

- **Lecture** : `35 0902` + ID (finissant par `02` ou `04`). Pour l'adaptateur, insérer la longueur : `35 0902 03` + ID.
- **Écriture** : `35 0903 04` + ID d'écriture + valeur sur 2 octets, poids faible d'abord.
- **Encodage** : `SIN÷10` = valeur × 10 signée (21,0 °C → `D200`) ; `UIN` = entier non signé.
- **Vérifié** : consignes normale/réduite, dates de vacances. Le reste n'est pas testé.
- **Le régulateur impose hors-gel ≤ réduite ≤ normale** et ignore sans message une écriture qui casse cet ordre.

## Paramètres

| Nom | N° | ID lecture | ID écriture | Type | Valeurs |
|---|---|---|---|---|---|
| **Valeurs mesurées / calculées** (lecture seule) | | | | | |
| HeatDemand (départ demandé) | | `020002` | — | SIN÷10 | °C |
| SupplySetValueHC | | `040002` | — | SIN÷10 | °C |
| SupplyTemperatureWTC | | `0D0002` | — | SIN÷10 | °C |
| SupplyTemperatureHC | | `0F0002` | — | SIN÷10 | °C (souvent absent) |
| RoomTemperature (capteur du régulateur) | | `110002` | — | SIN÷10 | °C |
| RoomSetValue (consigne active) | | `120002` | — | SIN÷10 | °C |
| ExternalTemperature / lissée | | `0C0002` / `1A0A02` | — | SIN÷10 | °C |
| ProgramChooseSwitch | | `120102` | — | UIN | 1 veille, 3 normal, 4 réduit, 5 été, 11–13 prog. 1–3 (décodage HA faux) |
| DHWSetValue / DHWTemperature | | `030002` / `0E0002` | — | SIN÷10 | °C |
| **Utilisateur – chauffage** | | | | | |
| NormalSetTemp | 171 | `050002` | `0500` | SIN÷10 | °C, ≥ réduite |
| ReducedSetTemp | 172 | `080002` | `0800` | SIN÷10 | °C, ≥ hors-gel |
| FrostProtection | 173 | `140A02` | `140A` | SIN÷10 | °C |
| SummerWinterChangeOver | 174 | `160102` | `1601` | SIN÷10 | °C |
| Gradient (pente) | 175 | `0E0102` | `0E01` | SIN÷10 | |
| **Utilisateur – vacances** | | | | | |
| StartOfHoliday.Day / .Month | 181 | `1B0102` / `1C0102` | `1B01` / `1C01` | UIN | 0 = off ; jour 1–31, mois 1–12 |
| EndOfHoliday.Day / .Month | 182 | `1E0102` / `1F0102` | `1E01` / `1F01` | UIN | idem |
| HolidayTemp | 142 | `3D0102` | `3D01` (non testé) | UIN | 0 hors-gel, 1 réduit (vérifié à l'écran le 17/12/2026 ; `2D01` ne suit pas) |
| **Utilisateur – eau chaude** | | | | | |
| DHWSetpoint | 176 | `130002` | `1300` | SIN÷10 | °C |
| DHWMin | 177 | `330102` | `3301` | SIN÷10 | °C |
| **Chauffagiste – chauffage** | | | | | |
| RoomInfluence | 341 | `0F0102` | `0F01` | UIN | 0–20, `FFFF` off (ne pas couper) |
| RoomSensorCorrection | 342 | `090102` | `0901` | SIN÷10 | °C |
| Adaption | 343 | `150102` | `1501` | UIN | 0 off, 1 on |
| RoomThermostat | 344 | `1C0A02` | `1C0A` | SIN | °C |
| Reduces | 350 | `320102` | `3201` | UIN | 0 hors-gel, 1 réduit |
| Min / MaxSupplyTemperature | 351 / 352 | `2B0102` / `280002` | `2B01` / `2800` | SIN÷10 | °C |
| SwitchOnSetting (optimisation d'enclenchement max.) | 383 | `100102` | `1001` (non testé) | UIN | quarts d'heure : 3 = 00:45 (vérifié à l'écran le 17/12/2026) |
| SwitchOffSetting | 354 | `2E0102` | `2E01` | UIN | min ; registre probablement propre à l'ancien WCM-FB, non vérifié |
| **Chauffagiste – eau chaude** | | | | | |
| DHWMode | 361 | `350102` | `3501` | UIN | 0 programme, 1 24 h, 2 avant chauffage |
| MaxDHWTemp | 391 | `810102` | — (non testé) | SIN÷10 | °C ; 60,0 vérifié à l'écran le 17/12/2026 ; `3401` ne renvoie aucune valeur |
| LegionnairesFunction | 363 | `010102` | `0101` | UIN | 0 off (adresse à vérifier) |
| TypeOfConstruction | 371 | `280102` | `2801` | UIN | 0 lourde, 1 légère |

Paramètres 355–383 (circuit mélangé, séchage de chape) : définis dans `hc.expert2.inc` (dépôt ebusd-configuration-weishaupt), figés sur cette installation sans circuit mélangé.

## Programmes horaires

5 programmes × 7 jours × 3 plages. ID = `DS` + `PP`.
- `PP` : `14` chauffage 1 (Prog1), `15` chauffage 2, `16` chauffage 3, `17` eau chaude, `1A` circulation.
- `DS` : jour (1 = lundi … 7 = dimanche) puis plage (0, 1, 2). Ex. mercredi plage 2 = `31`.
- Valeur : 2 octets, **fin puis début** (vérifié le 17/12/2026 : Prog1 lundi plage 1 = `52 18`, soit 20:30 / 06:00), en quarts d'heure depuis minuit (`18` = 06:00, `52` = 20:30, `60` = 24:00).
- Exemple : lire Prog1 mercredi plage 2 = `35 0902 03 3114 02`.
