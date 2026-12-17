# Régulation de la chaudière WTC par Home Assistant

État au 17/12/2026. Le journal détaillé (constats, tests, modifications) est dans la vue HA **Simulation chaudière**.

## Principe retenu

Le régulateur WTC (eBUS `35`, maître `30`) reste en place : il applique sa courbe, gère l'eau chaude et le hors-gel. HA ne fait qu'écrire ses consignes (surtout la normale). Remplacer complètement le régulateur (scénario B, en bas) est écarté pour l'instant.

- **Régulateur en mode normal permanent** depuis le 01/12/2026 : seule la consigne normale compte, la réduite reste à 14 °C. Le programme horaire Prog1 (6h00–20h30) n'est plus utilisé.
- **Thermostats HA** : `generic_thermostat`, un par pièce, preset confort à 6h00 et nuit à 22h00 (automatisations « Chauffe Mode jour/nuit »).
- **`Chaudiere - regulation couloir`** (automatisation active, `automation.chaudiere_regulation_couloir`, mode restart) :
  - une pièce demande de la chaleur → normale = ambiance du régulateur (couloir) + décalage + gain × D, où D est le plus grand écart consigne − mesure des 6 thermostats en chauffe ; bornée entre 14 °C et le plafond, arrondie à 0,5 ;
  - aucune demande → normale = ambiance du régulateur − 1,5 °C (arrondie à 0,5 vers le bas, au moins 14 °C). Le thermostat du régulateur coupe alors la pompe ;
  - réglages `input_number.chaudiere_regulation_…` au 17/12/2026 : `decalage_couloir` 3, `gain_ecart` 1,5, `plafond` 20 (historique dans [analyse-chauffage.md](analyse-chauffage.md)) ;
  - recalcul toutes les 10 min, et tout de suite si un réglage change, au retour de l'eBUS ou au démarrage de HA ;
  - n'écrit que si la valeur change, puis attend la relecture **6 min** au plus. En cas d'échec : notification, et nouvel essai au recalcul suivant. Mesuré le 17/12/2026 : confirmation en 4 min 30 environ.
- **`Chaudiere - relance`** : ancienne automatisation, **désactivée**. Ne pas activer les deux en même temps : elles écrivent la même consigne.
- **Simulation** : une régulation continue (PI sur la pièce la plus froide) tourne en parallèle sans rien écrire, pour comparer.

## Règles du régulateur (établies par essais)

- **Hors-gel (10 °C) ≤ réduite ≤ normale.** Une écriture qui casse cet ordre est acquittée puis ignorée sans message. D'où l'ordre : normale puis réduite pour monter, réduite puis normale pour baisser.
- **Pompe** : elle s'arrête quand l'ambiance mesurée par le régulateur dépasse la consigne active d'environ 1 °C, et redémarre quand elle repasse dessous. Le capteur du régulateur est dans le couloir, froid (15–18 °C) : en période normale à 19–22 °C, la pompe tournait 100 % du temps.
- **Départ demandé** ≈ S + 0,8 × (S − Text) + 4 × (S − Tamb régulateur), plus environ 0,5 °C/h tant que la pièce n'a pas atteint la consigne. +1 °C de consigne ≈ +5,8 °C de départ.
- **Ne pas couper l'influence d'ambiance (paramètre 341)** : l'arrêt de la pompe dépend de ce capteur.
- Écritures vérifiées : consignes normale et réduite, dates de vacances. Les autres paramètres sont repris de la documentation, non testés.

## Adaptateur eBUS (`esp-ebus.local`)

- Firmware `esp-ebus-firmware` compilé localement (ce dépôt ; commandes de la WTC 25-A dans [config/wtc25a/](../)). API HTTP `/api/v1/…` sans authentification.
- Écriture uniquement via des commandes déclarées (`write_cmd` + valeur), pas de télégramme brut. 16 commandes avec écriture au maximum.
- **Pas de relecture immédiate après une écriture** : la valeur est relue au cycle suivant. Consignes normale (clé 36) et réduite (clé 41) relues toutes les 300 s (60 s du 28/11 au 01/12/2026), limites 14–30 °C et 10–30 °C. Toute vérification d'écriture doit donc attendre plus de 5 min.
- Les 18,6 % d'erreurs viennent du décodage passif des `0507` du régulateur, pas du câblage (0 erreur en émission).

## Points ouverts

- **Matin** : à 6h00, la salle de jeux n'atteint 18,5 °C qu'entre 7h55 et 9h20 selon la température dehors. Il faudrait démarrer vers 4h15–5h30 pour 7h30. Laissé à 6h00 (choix du 28/11).
- **Simulation** : la correction lente se stabilise vers +2,6 °C par 4–5 °C dehors, ce qui suggère une pente plutôt vers 1,1 que 0,8. À confirmer sur plusieurs nuits froides.
- **Sélecteur de programme** : mal décodé (affiche « Standby »), retiré des vues.

## Scénario B : remplacer le régulateur (non retenu)

Le régulateur envoie toutes les 20 s le télégramme `0507` au système WTC :

```
30 F1 05 07 09 | 55 03 9D00 0080 FF 50 FF
QQ ZZ PB SB NN | Status Action SetTemp(D2C) SetPressure OutputDegree DHWSetTemp(D1C) Fueltype
```

Status : `AA` chauffage, `55` eau chaude, `BB` les deux, `00` arrêt. HA pourrait l'émettre via une commande `hex8` dont le `write_cmd` contient le Status (`f1050709aa`). Bloquants :
- répéter l'envoi toutes les 20 s (le cron de l'adaptateur ne descend pas sous la minute) ;
- savoir si la WTC accepte un `0507` venant de l'adresse `FF` (sinon `ebusAddress` = `30`, régulateur débranché) ;
- refaire eau chaude, pompe, hors-gel et anti-légionelles dans HA, avec un chien de garde si HA tombe.
