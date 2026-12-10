# Contexte
Chaudière Weishaupt WTC 25-A (gaz condensation), bus eBUS (bornier 7).
Régulateur WTC : esclave 35 / maître 30. Automate : 08 / 03. Système : f6 / f1.
Adaptateur eBUS matériel v7.0 (variante INTERNAL), ce firmware compilé localement, sans ebusd.
Commandes de la WTC 25-A : config/wtc25a/ (README.md + JSON).
Documents de l'installation : config/wtc25a/installation/ (index dans son README.md) :
- analyse-chauffage.md : optimisation du gaz (constats, pistes, indicateurs, historique des réglages).
  À lire avant toute question sur le chauffage ; ajouter les changements en haut de « Historique des changements ».
- etude-regulation-home-assistant.md : comment Home Assistant pilote les consignes du régulateur.
- menu-installateur-wtc.md : menu installateur de la chaudière (code 11, paramètres i / P / A).
- valeurs-lecture-ecriture.md (régulateur 35), valeurs-disponibles.md (08 et f6), devices.md.
Le journal détaillé des essais est aussi dans la vue HA « Simulation chaudière ».

# API de l'adaptateur (http://esp-ebus.local/api/v1, sans authentification)
- app/commands (GET) ; app/commands/insert puis app/commands/save (POST) pour modifier.
- app/values (GET), app/values/write (POST {key, value}), app/logs, metrics, health, system, network.
- Pas d'envoi de télégramme brut. 96 commandes max, dont 16 avec write_cmd.
- Après une écriture, la valeur n'est relue qu'au cycle suivant (age 0 = pas encore relue).
- Mise à jour : upgrade/upload (POST, binaire brut en corps, pas de multipart) ou interface web.

# Format d'une commande
{"key": "36", "name": "WTC/Heating/Normal_setpoint",
 "read_cmd": "35090203050002", "write_cmd": "350903040500",
 "interval": 60, "master": false, "write_encoding": "simple",
 "fields": [{"name": "value", "profile": "int16_celsius_div10", "position": 1,
             "ha_profile": "number_temperature", "min": 14, "max": 30}]}
- read_cmd / write_cmd en hex sans l'adresse source, avec l'octet de longueur (NN).
- Plusieurs valeurs d'un même télégramme = plusieurs fields (position 1-based).
- master: true = commande passive (écoute d'un télégramme émis par un autre maître).
- write_type a été renommé write_encoding (#466) ; l'ancienne clé est refusée à l'évaluation.

# Règles du régulateur (vérifiées)
- Hors-gel (10) <= réduite <= normale, sinon l'écriture est ignorée sans message.
  Ordre : normale puis réduite pour monter, réduite puis normale pour baisser.
- La pompe s'arrête quand l'ambiance du régulateur dépasse la consigne active d'environ 1 °C.
- Ne pas couper l'influence d'ambiance (341).

# Développement du firmware
- Remote : lebellier (https://github.com/LeBellier/esp-ebus.git), pas d'origin.
- pio n'est pas dans le PATH : ~/.platformio/penv/bin/pio run -e esp32-c3-internal
  (OTA : -e esp32-c3-internal-ota -t upload, vers esp-ebus.local).
- Tests PC : cmake n'est pas installé, utiliser ~/.platformio/packages/tool-cmake/bin
  (cmake -S test_host -B test_host/build ; cmake --build ... ; ctest --test-dir test_host/build).
- profiles/data_profiles_user.json est local (ignoré par git) : il faut recompiler après modification.

# Préférences
- Répondre en français.
- Fichiers YAML de Home Assistant de l'utilisateur : 100 % ASCII (pas d'accents ni de °) ;
  les noms avec accents se mettent dans le registre HA, pas dans le YAML.
- Ne rien écrire sur la chaudière sans accord explicite.
