# Klipper sur Smart Pad — BTT SKR Mini E3 V3.0 + Ender 3 Pro + CR Touch

> **Environnement cible :** Yumi-Lab Smart Pad (Debian 12 Bookworm) · KIAUH · Mainsail/Fluidd · KlipperScreen  
> **Carte mère :** BIGTREETECH SKR Mini E3 V3.0 · MCU : STM32G0B1RET6  
> **Hotend :** E3D V6 · **Sonde :** CR Touch (BLTouch compatible)  
> **Utilisateur système :** `derf` · **Port série confirmé :** `usb-Klipper_stm32g0b1xx_3300140007504E5238363120-if00`

---

## Table des matières

1. [Prérequis matériels](#1-prérequis-matériels)
2. [Installation de l'OS Smart Pad](#2-installation-de-los-smart-pad)
3. [Installation de Klipper via KIAUH](#3-installation-de-klipper-via-kiauh)
4. [Compilation du firmware SKR Mini E3 V3.0](#4-compilation-du-firmware-skr-mini-e3-v30)
5. [Flash du firmware sur la carte](#5-flash-du-firmware-sur-la-carte)
6. [Identification du port série USB](#6-identification-du-port-série-usb)
7. [Création de moonraker.conf](#7-création-de-moonrakerconf)
8. [Configuration printer.cfg complète](#8-configuration-printercfg-complète)
9. [Calibrations post-installation](#9-calibrations-post-installation)
10. [Orientation de l'écran tactile — rotation 180°](#10-orientation-de-lécran-tactile--rotation-180)
11. [Crowsnest — Flux caméra](#11-crowsnest--flux-caméra)
12. [Dépannage — Erreurs courantes](#12-dépannage--erreurs-courantes)
13. [Récapitulatif des points critiques](#13-récapitulatif-des-points-critiques)

---

## 1. Prérequis matériels

| Composant | Détail |
|---|---|
| Contrôleur hôte | Yumi-Lab Smart Pad (écran tactile intégré) |
| Carte mère imprimante | BTT SKR Mini E3 V3.0 |
| MCU | STM32G0B1RET6 (ARM Cortex-M0, 3.3V logique) |
| Drivers moteurs | TMC2209 onboard (mode UART) |
| Hotend | E3D V6 (thermistance ATC Semitec 104GT-2) |
| Sonde de nivellement | CR Touch |
| Câble de connexion | USB-A → Micro-USB B (Smart Pad ↔ SKR) |
| Carte microSD | FAT32, ≤32 Go, allocation 4096 octets |

> **⚠️ Note :** Le V3.0 embarque un **STM32G0B1**. Le V3.0.1 (PCB différent) utilise un STM32F401 — les paramètres de compilation sont distincts. Vérifiez le marquage sur votre puce avant de continuer.

---

## 2. Installation de l'OS Smart Pad

### 2.1 Téléchargement de l'image

Télécharger l'image officielle **Debian 12 Bookworm** pour le Smart Pad (écran tactile intégré) :

🔗 **[Download — Smart Pad Integrated Touchscreen](https://wiki.yumi-lab.com/KlipperSmartPad/SmartPad_specifications/)**

| Paramètre | Valeur |
|---|---|
| Distribution | Debian 12 Bookworm |
| Version recommandée | v1.6.0 — 2026-03-01 |
| Type | Smart Pad (integrated touchscreen) |

### 2.2 Écriture de l'image

Utiliser [Balena Etcher](https://etcher.balena.io/) ou `dd` pour écrire l'image sur la carte microSD du Smart Pad.

```bash
# Exemple avec dd (Linux/macOS)
sudo dd if=smartpad-debian12-v1.6.0.img of=/dev/sdX bs=4M status=progress
sync
```

### 2.3 Premier démarrage

Insérer la microSD dans le Smart Pad, brancher l'alimentation. Le système démarre sur l'interface KlipperScreen.

---

## 3. Installation de Klipper via KIAUH

**KIAUH** (Klipper Installation And Update Helper) automatise l'installation de l'ensemble de la stack Klipper.

🔗 **[Dépôt KIAUH](https://github.com/dw-0/kiauh)**

### 3.1 Clonage et lancement

```bash
cd ~ && git clone https://github.com/dw-0/kiauh.git
./kiauh/kiauh.sh
```

### 3.2 Composants à installer (dans l'ordre)

Depuis le menu KIAUH, installer dans cet ordre :

| # | Composant | Description |
|---|---|---|
| 1 | **Klipper** | Firmware hôte (Owner: Klipper3d) |
| 2 | **Moonraker** | API REST pour les interfaces web (Owner: Arksine) |
| 3 | **Mainsail** ou **Fluidd** | Interface web de contrôle |
| 4 | **Mainsail-Config** | Configuration client Mainsail |
| 5 | **KlipperScreen** | Interface tactile locale |
| 6 | **Crowsnest** | Gestion des flux caméra |

### 3.3 État attendu après installation

```
Klipper:       Installed: 1  │  Owner: Klipper3d
Moonraker:     Installed: 1  │  Owner: Arksine
Mainsail:      Installed     │
Fluidd:        Installed     │
Client-Config: Mainsail-Config
KlipperScreen: Installed     │
Crowsnest:     Installed     │
```

> **Note :** Crowsnest peut rester à l'état `Incomplete` jusqu'à l'ajout d'une caméra USB — voir [section 10](#10-crowsnest--flux-caméra).

---

## 4. Compilation du firmware SKR Mini E3 V3.0

### 4.1 Accès à la configuration de compilation

Via SSH sur le Smart Pad :

```bash
cd ~/klipper
make menuconfig
```

### 4.2 Paramètres make menuconfig — VALIDÉS pour STM32G0B1

```
[*] Enable extra low-level configuration options
    Micro-controller Architecture (STMicroelectronics STM32) --->
    Processor model (STM32G0B1) --->
    Bootloader offset (8KiB bootloader) --->
    Clock Reference (8 MHz crystal) --->
    Communication interface (USB (on PA11/PA12)) --->
    USB ids --->
[*] Optimize stepper code for 'step on both edges'
( ) GPIO pins to set at micro-controller startup
```

| Paramètre | Valeur obligatoire |
|---|---|
| Architecture | STMicroelectronics STM32 |
| Processor model | **STM32G0B1** |
| Bootloader offset | **8KiB bootloader** |
| Clock Reference | **8 MHz crystal** |
| Enable extra low-level config | **[*] activé** |
| Communication interface | **USB (on PA11/PA12)** |
| Optimize stepper (both edges) | [*] activé |

Quitter avec `Q`, sauvegarder avec `Y`.

### 4.3 Compilation

```bash
make clean && make -j4
```

Durée estimée : 2 à 5 minutes. Vérifier le résultat :

```bash
ls -lh ~/klipper/out/klipper.bin
# Taille attendue : environ 200-250 Ko
```

---

## 5. Flash du firmware sur la carte

### 5.1 Préparation de la microSD

- Formater une microSD en **FAT32**, taille d'allocation **4096 octets** (recommandé ≤32 Go)
- Copier `klipper.bin` sur la microSD
- **Renommer impérativement** le fichier en `firmware.bin`

```bash
# Copier depuis le Smart Pad vers la SD montée localement
cp ~/klipper/out/klipper.bin /media/<montage_sd>/firmware.bin

# OU transférer via SCP depuis un poste distant
scp user@<ip_smartpad>:~/klipper/out/klipper.bin ./firmware.bin
# Puis copier firmware.bin à la racine de la SD
```

> **⚠️ Critique :** Si le fichier n'est PAS renommé `firmware.bin`, le flash n'aura pas lieu.

### 5.2 Procédure de flash physique

1. **Éteindre** l'imprimante (couper l'alimentation 24V)
2. Insérer la microSD dans le slot **du SKR Mini E3** (pas le Smart Pad)
3. Allumer l'imprimante — le flash est automatique (~10 secondes)
4. **Vérification :** le fichier `firmware.bin` doit être renommé en `FIRMWARE.CUR` sur la SD

### 5.3 Jumper SW_USB (5V power)

| Situation | État du jumper SW_USB |
|---|---|
| Flash via SD + alimentation USB seule | Jumper **en place** |
| Fonctionnement normal avec alimentation 24V | Jumper **retiré** |

> **⚠️ Important :** En fonctionnement normal avec le 24V actif, retirer le jumper SW_USB pour éviter une alimentation croisée.

---

## 6. Identification du port série USB

Connecter le câble **USB-A → Micro-USB B** entre le Smart Pad et le port USB central du SKR Mini E3 (port marqué USB, **pas** le port TFT).

```bash
ls /dev/serial/by-id/
```

Résultat obtenu sur cette installation :

```
usb-Klipper_stm32g0b1xx_3300140007504E5238363120-if00
```

**Copier cette valeur complète** — elle est nécessaire dans `printer.cfg` et `moonraker.conf`.

> **⚠️ Si le résultat est vide :** vérifier le câble (doit être un câble avec fils de données, pas charge-only), le jumper SW_USB, et que le firmware a bien été flashé (fichier renommé en `FIRMWARE.CUR`).

---

## 7. Création de moonraker.conf

> **⚠️ Erreur fréquente :** KIAUH peut ne pas créer `moonraker.conf` automatiquement. Sans ce fichier, Moonraker refuse de démarrer avec l'erreur `FileNotFoundError: moonraker.conf`.

Créer le fichier manuellement :

```bash
cat > ~/printer_data/config/moonraker.conf << 'EOF'
[server]
host: 0.0.0.0
port: 7125
klippy_uds_address: /home/derf/printer_data/comms/klippy.sock

[authorization]
trusted_clients:
    10.0.0.0/8
    127.0.0.0/8
    169.254.0.0/16
    172.16.0.0/12
    192.168.0.0/16
    FE80::/10
    ::1/128
cors_domains:
    *.lan
    *.local
    *://localhost
    *://localhost:*
    *://my.mainsail.xyz
    *://app.fluidd.xyz

[octoprint_compat]

[history]

[update_manager]
channel: dev
refresh_interval: 168

[update_manager mainsail]
type: web
channel: stable
repo: mainsail-crew/mainsail
path: ~/mainsail

[file_manager]
enable_object_processing: True
EOF
```

Redémarrer Moonraker :

```bash
sudo systemctl restart moonraker
sudo systemctl status moonraker
# État attendu : active (running)
```

---

## 8. Configuration printer.cfg complète

### 8.1 Déploiement

```bash
cat > ~/printer_data/config/printer.cfg << 'EOF'
[include mainsail.cfg]

# ================================================================
# MCU ET CINÉMATIQUE
# ================================================================
[mcu]
serial: /dev/serial/by-id/usb-Klipper_stm32g0b1xx_3300140007504E5238363120-if00
restart_method: command

[printer]
kinematics: cartesian
max_velocity: 300
max_accel: 3000
max_z_velocity: 5
max_z_accel: 100

# ================================================================
# FORCE MOVE (nécessaire pour les macros TEST_AXIS_*)
# ================================================================
[force_move]
enable_force_move: True

# ================================================================
# MOTEURS — AXES X / Y / Z
# ================================================================
[stepper_x]
step_pin: PB13
dir_pin: !PB12
enable_pin: !PB14
microsteps: 16
rotation_distance: 40
endstop_pin: ^PC0
position_endstop: 0
position_max: 220
homing_speed: 50

[tmc2209 stepper_x]
uart_pin: PC11
tx_pin: PC10
uart_address: 0
run_current: 0.580
stealthchop_threshold: 999999

[stepper_y]
step_pin: PB10
dir_pin: !PB2
enable_pin: !PB11
microsteps: 16
rotation_distance: 40
endstop_pin: ^!PC1
position_endstop: 0
position_max: 220
homing_speed: 50

[tmc2209 stepper_y]
uart_pin: PC11
tx_pin: PC10
uart_address: 2
run_current: 0.580
stealthchop_threshold: 999999

[stepper_z]
step_pin: PB0
dir_pin: PC5
enable_pin: !PB1
microsteps: 16
rotation_distance: 8
endstop_pin: probe:z_virtual_endstop
position_max: 200
position_min: -2

[tmc2209 stepper_z]
uart_pin: PC11
tx_pin: PC10
uart_address: 1
run_current: 0.580
stealthchop_threshold: 999999

# ================================================================
# EXTRUDER — E3D V6
# ================================================================
[extruder]
step_pin: PB3
dir_pin: !PB4
enable_pin: !PD1
microsteps: 16
# rotation_distance calibré :
#   Marquer à 120 mm, extruder 100 mm, mesurer le restant.
#   rotation_distance = ancienne_valeur × (distance_réelle / 100)
rotation_distance: 26.76
max_extrude_only_distance: 120
max_extrude_cross_section: 10.0
nozzle_diameter: 0.400
filament_diameter: 1.750
heater_pin: PC8
# E3D V6 : thermistance ATC Semitec 104GT-2 (NE PAS utiliser EPCOS 100K)
sensor_type: ATC Semitec 104GT-2
sensor_pin: PA0
control: pid
pid_Kp: 21.527
pid_Ki: 1.063
pid_Kd: 108.982
min_temp: 0
max_temp: 260
min_extrude_temp: 170
max_power: 0.85
# Pressure Advance — à calibrer (valeur typique PETG E3D V6 : 0.04–0.08)
pressure_advance: 0.0

[tmc2209 extruder]
uart_pin: PC11
tx_pin: PC10
uart_address: 3
run_current: 0.650
# spreadCycle pour une extrusion régulière
stealthchop_threshold: 0

# ================================================================
# HEATED BED
# ================================================================
[heater_bed]
heater_pin: PC9
sensor_type: ATC Semitec 104GT-2
sensor_pin: PC4
control: pid
pid_Kp: 54.027
pid_Ki: 0.770
pid_Kd: 948.182
min_temp: 0
max_temp: 130
max_power: 0.70

# ================================================================
# VENTILATION
# Note : ventilateur hotend câblé directement sur alimentation (toujours ON)
# ================================================================
[fan]
pin: PC6

[controller_fan controller_fan]
pin: PB15

# ================================================================
# CR TOUCH
# ================================================================
[bltouch]
sensor_pin: ^PC14
control_pin: PA1
# Offsets mesurés physiquement (sonde à GAUCHE et EN AVANT de la buse)
x_offset: -33.50
y_offset: -10
z_offset: 0.445
# Timing servo CR Touch — 1.200s pour laisser le solénoïde se rétracter
pin_move_time: 1.200
stow_on_each_sample: False
probe_with_touch_mode: False
# Désactive la vérification du capteur après pin_up
pin_up_reports_not_triggered: False
samples: 2
sample_retract_dist: 5.0
samples_tolerance: 0.050
samples_tolerance_retries: 3

[safe_z_home]
# nozzle_x = 110 - (-33.5) = 143.5  /  nozzle_y = 110 - (-10) = 120
home_xy_position: 143, 120
speed: 50
z_hop: 10
z_hop_speed: 5

# ================================================================
# BED MESH
# ================================================================
[bed_mesh]
speed: 120
horizontal_move_z: 5
# mesh_min/max = coordonnées de la SONDE (pas de la buse)
mesh_min: 10, 10
mesh_max: 186, 210
probe_count: 5, 5
fade_start: 1
fade_end: 10
fade_target: 0

# ================================================================
# ÉCRAN TFT BIGTREETECH (émulation 12864)
# ================================================================
[board_pins]
aliases:
    EXP1_1=PB5,  EXP1_3=PA9,   EXP1_5=PA10, EXP1_7=PB8, EXP1_9=<GND>,
    EXP1_2=PA15, EXP1_4=<RST>, EXP1_6=PB9,  EXP1_8=PD6, EXP1_10=<5V>

[display]
lcd_type: emulated_st7920
spi_software_miso_pin: PD8
spi_software_mosi_pin: PD6
spi_software_sclk_pin: PB9
en_pin: PB8
encoder_pins: ^PA10, ^PA9
click_pin: ^!PA15

[output_pin beeper]
pin: PB5

# ================================================================
# VIRTUAL SD CARD
# ================================================================
[virtual_sdcard]
path: ~/printer_data/gcodes

# ================================================================
# COMPOSANTS REQUIS MAINSAIL
# ================================================================
[pause_resume]
[display_status]

# ================================================================
# PAUSE / RESUME / CANCEL
# ================================================================
[gcode_macro PAUSE]
rename_existing: PAUSE_BASE
variable_extrude: 1.0
gcode:
  SAVE_GCODE_STATE NAME=PAUSE_state
  PAUSE_BASE

[gcode_macro RESUME]
rename_existing: RESUME_BASE
gcode:
  RESTORE_GCODE_STATE NAME=PAUSE_state
  RESUME_BASE

[gcode_macro CANCEL_PRINT]
rename_existing: CANCEL_PRINT_BASE
gcode:
  TURN_OFF_HEATERS
  CLEAR_PAUSE
  CANCEL_PRINT_BASE

# ================================================================
# INITIALISATION CR TOUCH AU DÉMARRAGE (delayed_gcode)
# Se déclenche 4s après chaque démarrage Klipper / SAVE_CONFIG / FIRMWARE_RESTART
# ================================================================
[delayed_gcode CRTOUCH_INIT]
initial_duration: 4.0
gcode:
  BLTOUCH_DEBUG COMMAND=reset
  G4 P1000
  BLTOUCH_DEBUG COMMAND=pin_down
  G4 P1500
  BLTOUCH_DEBUG COMMAND=pin_up
  G4 P800
  { action_respond_info("CR Touch initialise - pret pour homing") }

# ================================================================
# BED MESH — CALIBRATION
# ================================================================
[gcode_macro CALIBRATE_BED_FAST]
description: Maillage rapide 5x5 (usage quotidien) - profil 'default'
gcode:
  RESPOND MSG="[1/4] Init CR Touch..."
  BLTOUCH_DEBUG COMMAND=reset
  G4 P1000
  BLTOUCH_DEBUG COMMAND=pin_down
  G4 P1500
  BLTOUCH_DEBUG COMMAND=pin_up
  G4 P800
  RESPOND MSG="[2/4] Homing G28..."
  G28
  RESPOND MSG="[3/4] Bed Mesh 5x5 en cours - NE PAS TOUCHER L IMPRIMANTE..."
  BED_MESH_CALIBRATE PROFILE=default
  RESPOND MSG="[4/4] Maillage 5x5 termine. Lancez SAVE_CONFIG pour sauvegarder."

[gcode_macro CALIBRATE_BED_FULL]
description: Maillage complet (recalibration plateau) - profil 'full_recal'
gcode:
  RESPOND MSG="[1/4] Init CR Touch..."
  BLTOUCH_DEBUG COMMAND=reset
  G4 P1000
  BLTOUCH_DEBUG COMMAND=pin_down
  G4 P1500
  BLTOUCH_DEBUG COMMAND=pin_up
  G4 P800
  RESPOND MSG="[2/4] Homing G28..."
  G28
  RESPOND MSG="[3/4] Bed Mesh complet en cours - NE PAS TOUCHER L IMPRIMANTE..."
  BED_MESH_CALIBRATE PROFILE=full_recal
  RESPOND MSG="[4/4] Maillage termine. Profil full_recal actif. Lancez SAVE_CONFIG pour sauvegarder."

[gcode_macro BED_MESH_LOAD]
description: Charge un profil de maillage existant (PROFILE=default ou full_recal)
gcode:
  {% set profile = params.PROFILE|default('default')|string %}
  BED_MESH_PROFILE LOAD={profile}
  { action_respond_info("Profil bed mesh charge : " + profile) }

# ================================================================
# DIAGNOSTICS CR TOUCH
# ================================================================
[gcode_macro TEST_BLTOUCH_DEPLOY]
description: Test deploiement/retraction sonde CR Touch
gcode:
  { action_respond_info("=== TEST DEPLOIEMENT CR TOUCH ===") }
  BLTOUCH_DEBUG COMMAND=pin_down
  G4 P2000
  { action_respond_info("La tige doit etre SORTIE") }
  BLTOUCH_DEBUG COMMAND=pin_up
  G4 P2000
  { action_respond_info("La tige doit etre RENTREE") }

[gcode_macro TEST_BLTOUCH_RESET]
description: Reset CR Touch (si alarme / LED rouge clignotante)
gcode:
  { action_respond_info("=== RESET CR TOUCH ===") }
  BLTOUCH_DEBUG COMMAND=reset
  G4 P1000
  { action_respond_info("Reset effectue") }

[gcode_macro TEST_BLTOUCH_ALARM]
description: Interroge l etat du capteur CR Touch
gcode:
  { action_respond_info("=== ETAT CR TOUCH ===") }
  QUERY_PROBE
  { action_respond_info("Touchez la tige puis retapez QUERY_PROBE") }

[gcode_macro TEST_BLTOUCH_COMPLETE]
description: Diagnostic complet CR Touch
gcode:
  { action_respond_info("=== DIAGNOSTIC COMPLET CR TOUCH ===") }
  { action_respond_info("[1/4] Reset...") }
  BLTOUCH_DEBUG COMMAND=reset
  G4 P1000
  { action_respond_info("[2/4] Test deploiement...") }
  BLTOUCH_DEBUG COMMAND=pin_down
  G4 P2000
  { action_respond_info("Verifiez : tige SORTIE") }
  { action_respond_info("[3/4] Test retraction...") }
  BLTOUCH_DEBUG COMMAND=pin_up
  G4 P2000
  { action_respond_info("Verifiez : tige RENTREE") }
  { action_respond_info("[4/4] Test detection...") }
  QUERY_PROBE
  { action_respond_info("=== FIN DIAGNOSTIC ===") }

# ================================================================
# TESTS AXES (FORCE MOVE — sans homing préalable)
# ================================================================
[gcode_macro TEST_AXIS_X]
description: Deplacement force axe X sans homing (DISTANCE=mm)
gcode:
  {% set distance = params.DISTANCE|default(10)|float %}
  { action_respond_info("Test X : deplacement " + distance|string + " mm") }
  FORCE_MOVE STEPPER=stepper_x DISTANCE={distance} VELOCITY=50 ACCEL=500

[gcode_macro TEST_AXIS_Y]
description: Deplacement force axe Y sans homing (DISTANCE=mm)
gcode:
  {% set distance = params.DISTANCE|default(10)|float %}
  { action_respond_info("Test Y : deplacement " + distance|string + " mm") }
  FORCE_MOVE STEPPER=stepper_y DISTANCE={distance} VELOCITY=50 ACCEL=500

[gcode_macro TEST_AXIS_Z]
description: Deplacement force axe Z sans homing (DISTANCE=mm)
gcode:
  {% set distance = params.DISTANCE|default(1)|float %}
  { action_respond_info("Test Z : deplacement " + distance|string + " mm") }
  FORCE_MOVE STEPPER=stepper_z DISTANCE={distance} VELOCITY=5 ACCEL=100

# ================================================================
# INIT CR TOUCH (reset complet)
# ================================================================
[gcode_macro INIT_CRTOUCH]
description: Force l initialisation du CR Touch
gcode:
  { action_respond_info("=== FORCE INIT CR-TOUCH ===") }
  CLEAR_PAUSE
  G4 P1000
  { action_respond_info("Reset CR-Touch...") }
  BLTOUCH_DEBUG COMMAND=reset
  G4 P2000
  G91
  G1 Z20 F600
  G90
  G4 P1000
  { action_respond_info("CR-Touch initialise") }

# ================================================================
# CALIBRATION PRESSURE ADVANCE (PETG)
# ================================================================
[gcode_macro CALIBRATE_PRESSURE_ADVANCE]
description: Lance la tour de calibration Pressure Advance
gcode:
  {% set start  = params.START|default(0)|float %}
  {% set factor = params.FACTOR|default(0.005)|float %}
  SAVE_GCODE_STATE NAME=PA_CALIB
  SET_VELOCITY_LIMIT ACCEL=1000
  { action_respond_info("Calibration Pressure Advance - START=" + start|string + " FACTOR=" + factor|string) }
  TUNING_TOWER COMMAND=SET_PRESSURE_ADVANCE PARAMETER=ADVANCE START={start} FACTOR={factor}
  RESTORE_GCODE_STATE NAME=PA_CALIB
  { action_respond_info("Calibration terminee - mesurez la tour et appliquez SET_PRESSURE_ADVANCE") }

# ================================================================
# SAVE_CONFIG — NE PAS MODIFIER MANUELLEMENT
# ================================================================
#*# <---------------------- SAVE_CONFIG ---------------------->
#*# DO NOT EDIT THIS BLOCK OR BELOW. The contents are auto-generated.
#*#
#*# [bltouch]
#*# z_offset = 0.445
EOF
```

### 8.2 Redémarrage des services

```bash
sudo systemctl restart moonraker
sleep 5
sudo systemctl restart klipper
sleep 3
sudo systemctl status moonraker klipper
# Les deux doivent afficher : active (running)
```

### 8.3 Spécificités de cette configuration

| Paramètre | Valeur | Raison |
|---|---|---|
| `sensor_type` extrudeur | `ATC Semitec 104GT-2` | E3D V6 — NE PAS utiliser EPCOS 100K |
| `rotation_distance` extrudeur | `26.76` | Calibré physiquement |
| `stealthchop_threshold` extrudeur | `0` | spreadCycle pour extrusion régulière |
| `pin_move_time` CR Touch | `1.200` | Solénoïde CR Touch plus lent que BLTouch |
| `pin_up_reports_not_triggered` | `False` | Évite l'erreur BLTouch failed to deploy |
| `max_power` heater_bed | `0.70` | Limite thermique plateau |
| `max_power` extrudeur | `0.85` | Protection E3D V6 |
| `position_max` X/Y | `220` | Ender 3 Pro (pas 235) |

---

## 9. Calibrations post-installation

### 9.1 Calibration du Z offset (CR Touch)

> Z offset actuel calibré : **0.445 mm** (conservé dans le bloc SAVE_CONFIG)

Pour recalibrer si nécessaire :

```
PROBE_CALIBRATE
```

**Méthode papier :**

1. La buse descend automatiquement vers le plateau
2. Glisser une feuille de papier A4 standard sous la buse
3. Ajuster avec les commandes :
   - `TESTZ Z=-0.1` → descente de 0.1 mm
   - `TESTZ Z=+0.1` → montée de 0.1 mm
4. La résistance du papier doit être légère (la buse effleure le papier)
5. Valider : `ACCEPT`
6. Sauvegarder : `SAVE_CONFIG`

> Klipper écrit automatiquement le `z_offset` dans le bloc `#*# <auto generated>` en fin de `printer.cfg`. **Ne jamais supprimer ce bloc.**

### 9.2 Calibration de rotation_distance (extrudeur)

> Valeur actuelle calibrée : **26.76** (rotation_distance)

Pour recalibrer :

```bash
# 1. Chauffer la buse (ex. 200°C pour PLA)
# 2. Marquer le filament à 120 mm au-dessus de l'entrée extrudeur
# 3. Extruder 100 mm en vitesse lente :
#    G1 E100 F100
# 4. Mesurer la distance restante entre la marque et l'entrée
# 5. Calculer :
#    nouvelle_rotation_distance = rotation_distance_actuelle × (distance_réelle / 100)
#    Exemple : 26.76 × (98 / 100) = 26.22
```

### 9.3 Bed Mesh — premier maillage

```
CALIBRATE_BED_FAST
# puis dans la console :
SAVE_CONFIG
```

### 9.4 Calibration Pressure Advance (PETG)

```
CALIBRATE_PRESSURE_ADVANCE START=0 FACTOR=0.005
```

Valeur typique PETG + E3D V6 : **0.04 – 0.08**

### 9.5 Configuration du slicer

Dans **Cura** ou **PrusaSlicer**, configurer :

**Start G-code :**
```gcode
START_PRINT BED_TEMP={material_bed_temperature_layer_0} EXTRUDER_TEMP={material_print_temperature_layer_0}
```

**End G-code :**
```gcode
END_PRINT
```

---

## 10. Orientation de l'écran tactile — rotation 180°

> **Contexte :** Le Smart Pad utilise **Cage** comme compositeur Wayland kiosk. Les outils X11 classiques (`xrandr`, `xinput`, `KlipperScreen.conf rotation:`) sont inopérantes sous Wayland. La rotation affichage ET la calibration touch doivent être appliquées via un script override + une règle udev.

### 10.1 Diagnostic — identifier le compositeur et le périphérique touch

```bash
# Vérifier que Cage est bien le compositeur actif
ps aux | grep cage
# Résultat : /usr/bin/cage -ds ...

# Lister les périphériques d'entrée
libinput list-devices
# Périphérique touch identifié : wch.cn CH57x (/dev/input/event1)

# Vérifier les options de rotation de Cage
/usr/bin/cage --help 2>&1
# -r  Rotate the output 90 degrees clockwise, specify up to three times
```

**Correspondance des rotations Cage :**

| Commande | Rotation |
|---|---|
| `-r` | 90° horaire |
| `-r -r` | **180°** ← utilisé ici |
| `-r -r -r` | 270° horaire |

### 10.2 Création du script override

Le script `KlipperScreen-start.sh` détecte automatiquement `launch_KlipperScreen.sh` et lui donne la priorité. C'est le point d'injection propre sans modifier les fichiers système.

> **⚠️ Important :** La rotation Cage (`-r -r`) corrige l'affichage mais désynchronise le tactile. Il faut aussi appliquer `LIBINPUT_CALIBRATION_MATRIX` pour que les coordonnées touch correspondent à l'affichage pivoté.

```bash
cat > /home/derf/KlipperScreen/scripts/launch_KlipperScreen.sh << 'EOF'
#!/bin/bash
XDG_RUNTIME_DIR=/run/user/$(id -u)
export XDG_RUNTIME_DIR

# Délai pour laisser le display s'initialiser avant Cage
sleep 2

# Matrice de transformation touch 180° — synchronise le tactile avec la rotation affichage
export LIBINPUT_CALIBRATION_MATRIX="-1 0 1 0 -1 1 0 0 1"

exec /usr/bin/cage -ds -r -r -- /home/derf/.KlipperScreen-env/bin/python /home/derf/KlipperScreen/screen.py
EOF

chmod +x /home/derf/KlipperScreen/scripts/launch_KlipperScreen.sh
```

### 10.3 Règle udev — calibration touch permanente

La règle udev garantit que la matrice est appliquée dès la détection du périphérique, indépendamment du script :

```bash
# Identifiants du périphérique touch (wch.cn CH57x)
# ID_VENDOR_ID=1a86 / ID_MODEL_ID=e5e3
sudo nano /etc/udev/rules.d/99-touch-matrix.rules
```

Contenu :

```
SUBSYSTEM=="input", KERNEL=="event1", ENV{LIBINPUT_CALIBRATION_MATRIX}="-1 0 1 0 -1 1 0 0 1"
```

Appliquer :

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

### 10.4 Protéger le script contre les mises à jour git

```bash
cd /home/derf/KlipperScreen
git add scripts/launch_KlipperScreen.sh
git update-index --skip-worktree scripts/launch_KlipperScreen.sh

# Vérifier — doit afficher 'S' devant le fichier
git ls-files -v | grep launch
# S scripts/launch_KlipperScreen.sh  ← S = skip-worktree actif
```

### 10.5 Appliquer et valider

```bash
sudo systemctl restart KlipperScreen
# Puis tester après reboot complet :
sudo reboot
```

**Checklist de validation post-reboot :**

| Étape | État attendu |
|---|---|
| Boot Armbian | ✅ Écran dans le bon sens |
| Démarrage KlipperScreen | ✅ Écran toujours dans le bon sens |
| Tactile | ✅ Répond au bon endroit |

### 10.6 Pourquoi les autres méthodes ne fonctionnent pas

| Méthode | Raison de l'échec |
|---|---|
| `KlipperScreen.conf` → `rotation: 180` | Ignoré sous Cage/Wayland |
| `/etc/X11/xorg.conf.d/` → `Rotate "UD"` | X11 non utilisé (Wayland) |
| `xrandr --rotate inverted` | `xrandr` absent / Xwayland uniquement |
| `xinput set-prop` | Retourne `WARNING: running against Xwayland` + device non trouvé |
| `armbianEnv.txt` → `fbcon=rotate:2` | Couche framebuffer console, pas Wayland |
| `cage -r -r` seul | Affichage corrigé mais **tactile désynchronisé** |
| **`cage -r -r` + `LIBINPUT_CALIBRATION_MATRIX` + udev** | ✅ **Solution complète confirmée** |

---

## 11. Crowsnest — Flux caméra

Crowsnest peut indiquer `Incomplete` dans KIAUH si aucune caméra n'est détectée.

```bash
cd ~/crowsnest
make install
```

Éditer `~/crowsnest/crowsnest.conf` :

```ini
[cam 1]
mode: ustreamer
port: 8080
device: /dev/video0
resolution: 640x480
max_fps: 15
```

Redémarrer Crowsnest :

```bash
sudo systemctl restart crowsnest
```

---

## 12. Dépannage — Erreurs courantes

### `FileNotFoundError: moonraker.conf`

KIAUH n'a pas créé le fichier. Créer manuellement → [section 7](#7-création-de-moonrakerconf).

### `Cannot connect to Moonraker (Errno 111)`

Moonraker ne tourne pas. Vérifier :

```bash
sudo systemctl status moonraker
sudo systemctl restart moonraker
```

### `ls /dev/serial/by-id/` retourne vide

| Cause probable | Solution |
|---|---|
| Câble USB charge-only (sans fils de données) | Remplacer par un câble avec données |
| Firmware non flashé correctement | Vérifier que `firmware.bin` est devenu `FIRMWARE.CUR` sur la SD |
| Mauvais port USB sur le SKR | Utiliser le port central Micro-USB (pas le port TFT) |
| Jumper SW_USB absent | Vérifier le jumper si alimentation USB seule |

Diagnostiquer avec :

```bash
dmesg -w | grep -i usb   # Rebrancher le câble pendant que cette commande tourne
lsusb                     # Vérifier si STMicroelectronics apparaît
ls /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
```

### `BLTouch failed to deploy`

Séquence de récupération :

```
TEST_BLTOUCH_RESET
INIT_CRTOUCH
```

Si persistant, vérifier `pin_move_time: 1.200` dans `[bltouch]`.

### `kinematics: none` — imprimante non reconnue

Le `printer.cfg` par défaut de KIAUH utilise `kinematics: none`. Remplacer par la configuration complète de la [section 8](#8-configuration-printercfg-complète).

### Écran KlipperScreen affiché à l'envers (rotation 180°)

Le Smart Pad utilise **Cage** (compositeur Wayland kiosk). Les méthodes X11 (`xrandr`, `xinput`, `KlipperScreen.conf rotation:`) sont toutes inopérantes sous Wayland. Solution confirmée fonctionnelle :

```bash
cat > /home/derf/KlipperScreen/scripts/launch_KlipperScreen.sh << 'EOF'
#!/bin/bash
XDG_RUNTIME_DIR=/run/user/$(id -u)
export XDG_RUNTIME_DIR
exec /usr/bin/cage -ds -r -r -- /home/derf/.KlipperScreen-env/bin/python /home/derf/KlipperScreen/screen.py
EOF

chmod +x /home/derf/KlipperScreen/scripts/launch_KlipperScreen.sh
sudo systemctl restart KlipperScreen
```

> **Explication :** `-r -r` = 2 × 90° horaire = **180°**. Le script `KlipperScreen-start.sh` détecte automatiquement `launch_KlipperScreen.sh` et lui donne la priorité. L'affichage et le tactile sont corrigés simultanément.

---

## 13. Récapitulatif des points critiques

| Point | Valeur / Action |
|---|---|
| Version PCB | **V3.0** (STM32G0B1) ≠ V3.0.1 (STM32F401) |
| Processor model make menuconfig | **STM32G0B1** |
| Bootloader | **8KiB bootloader** obligatoire |
| Nom du fichier firmware | **`firmware.bin`** (pas `klipper.bin`) |
| Vérification flash réussi | `firmware.bin` → **`FIRMWARE.CUR`** sur la SD |
| Format SD | FAT32, allocation 4096 octets |
| Câble connexion | USB-A → **Micro-USB B** central (pas port TFT) |
| Port série (cette installation) | `usb-Klipper_stm32g0b1xx_3300140007504E5238363120-if00` |
| Utilisateur système | `derf` |
| Chemin données | `/home/derf/printer_data/` |
| CR Touch `sensor_pin` | `^PC14` (le **`^`** est obligatoire) |
| CR Touch `control_pin` | `PA1` |
| CR Touch `pin_move_time` | `1.200` s |
| CR Touch `pin_up_reports_not_triggered` | `False` |
| Z endstop | `probe:z_virtual_endstop` |
| Z offset calibré | **0.445 mm** |
| `rotation_distance` extrudeur | **26.76** (calibré) |
| `sensor_type` extrudeur | `ATC Semitec 104GT-2` (E3D V6) |
| Jumper SW_USB | Retiré en fonctionnement 24V normal |
| Compositeur affichage | **Cage** (Wayland kiosk) — pas X11 |
| Rotation écran 180° | `cage -r -r` via `launch_KlipperScreen.sh` |
| Périphérique touch | `wch.cn CH57x` (`/dev/input/event1`) |
| CR Touch position mécanique | Pointe de la tige **2-3 mm plus basse** que la buse |
| Bloc `#*# <auto generated>` | **Ne jamais supprimer** en fin de `printer.cfg` |

---

## Références

| Ressource | Lien |
|---|---|
| Smart Pad OS — Téléchargement | https://wiki.yumi-lab.com/KlipperSmartPad/SmartPad_specifications/ |
| KIAUH — Dépôt GitHub | https://github.com/dw-0/kiauh |
| BTT SKR Mini E3 — Config Klipper officielle | https://github.com/bigtreetech/BIGTREETECH-SKR-mini-E3/tree/master/firmware/V3.0/Klipper |
| Klipper — Config générique SKR Mini E3 V3.0 | https://github.com/Klipper3d/klipper/blob/master/config/generic-bigtreetech-skr-mini-e3-v3.0.cfg |
| Voron Documentation — Flash SKR Mini E3 V3.0 | https://docs.vorondesign.com/build/software/miniE3_v30_klipper.html |
| KlipperScreen — Touch issues (rotation Wayland) | https://klipperscreen.readthedocs.io/en/latest/Troubleshooting/Touch_issues/ |
| Documentation Klipper officielle | https://www.klipper3d.org/Overview.html |
| Moonraker — Dépôt GitHub | https://github.com/Arksine/moonraker |

---

*Dernière mise à jour : 2026-06-01 — Rotation écran + touch confirmés stables après reboot — MCU confirmé : STM32G0B1RET6 — Port série confirmé : usb-Klipper_stm32g0b1xx_3300140007504E5238363120-if00*
