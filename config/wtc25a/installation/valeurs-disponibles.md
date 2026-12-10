# Valeurs lisibles sur le bus (lecture seule)

Appareils : **08** automate de combustion, **35** régulateur (détail dans [valeurs-lecture-ecriture.md](valeurs-lecture-ecriture.md)), **f6** système / broadcast. Commande brute = `ZZ PBSB ID`.

## f6 – broadcast `FE 500A` (le plus utile, une seule trame)

| Champ | Type | Description |
|---|---|---|
| Operatingphase | UCH | Phase du brûleur (codes ci-dessous) |
| Flame, GasValve1/2 | bits | Flamme et vannes gaz (changent ensemble) |
| Pump | bit | Pompe |
| Error | bit | Défaut |
| SoWi | bit | 0 été, 1 hiver |
| SettingUV | bit | 0 chauffage, 1 eau chaude |
| Load | UCH | Charge du brûleur (%) |
| SupplyTemp, FlueGasTemp, DHWTemp | D1C | Départ, fumées, eau chaude (°C) |
| ExternalTemp | SCH | Extérieur (°C) |
| SupplySetTemp | UCH | Consigne de départ du brûleur (°C) |

**Phases** : `00` arrêt · `01`–`05` démarrage (contrôle ventilateur, préballayage, allumage, formation de flamme) · `06` **en marche** · `07`/`08` contrôle vannes gaz · `09` post-ballayage · `0B` défaut chaudière > 105 °C · `0C` alerte > 95 °C · `0D` défaut fumées > 120 °C · `0E` gradient départ trop fort · `0F` écart de température · `10` alerte fumées > 115 °C · `15` pas de flamme au démarrage · `16` perte de flamme · `17` simulation de flamme · `18` thermostat sol (H2).

Autres valeurs f6 (`PBSB 5000`) : demande et état du circuit 1 `5F03BB` / `4803AC` (champs `TimeSinceLastCommand`, `ReleaseDHW`, `ReleaseHC`), consigne système `2703C3`, consigne eau chaude `33016F`. Les circuits 2–8 n'existent pas ici.

## 08 – automate de combustion (`PBSB 5000`)

| Données | ID | Remarque |
|---|---|---|
| Vitesse ventilateur consigne / mesurée | `BC1162016511700174` | × 60 tr/min ; autres octets non décodés |
| Consignes utilisateur vues par l'automate | `C1623D` | 6 températures |
| Statistiques 1 à 6 | `67B2A3`, `6BB2AF`, `7FB2BB`, `03B2C7`, `17B2D3`, `1BB2DF` | heures depuis entretien, compteurs de défauts (flamme, ventilateur, vannes, sondes, STB…), heures du jour |
| Historique des 6 dernières erreurs | `ErrorHistory` (7 télégrammes chaînés) | code, phase, charge, départ, fumées, ionisation, ext., eau chaude |
| Seuils fabricant | `C5B201`, `41720D` | STB/STW/ASTB, PID ventilateur |

## 35 – régulateur (`PBSB 0902`)

Valeurs utiles en lecture : ambiance du régulateur `110002`, consigne active `120002`, départ demandé `020002`, extérieur `0C0002` (lissé `1A0A02`), eau chaude `0E0002` / consigne `030002`. Paramètres et programmes : voir [valeurs-lecture-ecriture.md](valeurs-lecture-ecriture.md).

## Régulateur → système : `30 F1 0507` (toutes les 20 s)

`Status` (`AA` chauffage, `55` eau chaude, `BB` les deux, `00` arrêt), `Action`, `SetTemp` (D2C), `SetPressure`, `OutputDegree`, `DHWSetTemp` (D1C), `Fueltype`. Écoutable par une commande passive `f1050709`.
