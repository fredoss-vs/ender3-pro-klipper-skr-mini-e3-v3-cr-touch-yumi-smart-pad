# Configuration Webcam — Crowsnest v5 sur SmartPi (Klipper)

**Plateforme :** SmartPi / Orange Pi — Klipper + Mainsail  
**Crowsnest :** v5 (branche `v5`, implémentation Python)  
**Caméra :** CCX2F3298 (UVC, MJPEG, 1920×1080 @ 30fps)  
**Date :** 2026-06-02

---

## 1. Identification du périphérique vidéo

```bash
v4l2-ctl -d /dev/video1 --all
v4l2-ctl -d /dev/video2 --all
```

**Résultat :**

| Device | Caps | Usage |
|---|---|---|
| `/dev/video1` | Video Capture + Streaming | ✅ À utiliser |
| `/dev/video2` | Metadata Capture uniquement | ❌ À ignorer |

---

## 2. Diagnostic — Erreurs rencontrées

### Erreur 1 — Nom de section invalide

```
ERROR: Failed to load module 'Nebula_Cam' from 'crowsnest.components'
```

**Cause :** Crowsnest v5 interprète le nom de section comme un module Python. Les underscores et majuscules sont invalides.

**Correction :** Le préfixe `cam ` est obligatoire.

```ini
# ❌ Incorrect
[Nebula_Cam]

# ✅ Correct
[cam Nebula]
```

---

### Erreur 2 — Mode `mjpg` inexistant

```
ERROR: Failed to load module 'mjpg' from 'crowsnest.components.streamer'
```

**Cause :** Crowsnest v5 ne supporte pas le mode `mjpg`. Les modes disponibles sont :

```
/home/derf/crowsnest/crowsnest/components/streamer/
├── ustreamer.py       ← équivalent MJPEG
├── camera-streamer.py
├── spyglass.py
└── streamer.py
```

**Correction :** Utiliser `mode: ustreamer`.

---

## 3. Configuration finale — `crowsnest.conf`

Chemin : `~/printer_data/config/crowsnest.conf`

```ini
[crowsnest]
log_path: ~/printer_data/logs/crowsnest.log
log_level: verbose
delete_log: false
no_proxy: false

[cam Nebula]
mode: ustreamer
device: /dev/video1
port: 8080
resolution: 1280x720
max_fps: 20
```

---

## 4. Redémarrage et vérification

```bash
sudo systemctl restart crowsnest
sleep 3
sudo systemctl status crowsnest
sudo ss -tlnp | grep 8080
```

**Résultat attendu :**

```
LISTEN 0  128  0.0.0.0:8080  0.0.0.0:*  users:(("ustreamer",...))
```

---

## 5. Configuration Mainsail / OctoPrint

| Champ | Valeur |
|---|---|
| **Nom** | Nebula |
| **URL Stream** | `http://10.0.0.123:8080/?action=stream` |
| **URL Snapshot** | `http://10.0.0.123:8080/?action=snapshot` |
| **Service** | Adaptive MJPEG-Streamer |
| **Target FPS** | 15 |

---

## Récapitulatif des corrections

| Problème | Cause | Solution |
|---|---|---|
| `Failed to load module 'Nebula_Cam'` | Nom de section invalide | Renommer en `[cam Nebula]` |
| `Failed to load module 'mjpg'` | Mode inexistant en v5 | Remplacer par `mode: ustreamer` |
| `active (exited)` immédiat | Aucune cam démarrée | Les deux corrections ci-dessus |
