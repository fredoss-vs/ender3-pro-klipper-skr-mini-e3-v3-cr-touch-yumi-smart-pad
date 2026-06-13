# README_2 — Modifications apportées

Ce fichier résume les corrections effectuées pour adapter Klipper MCP au compte utilisateur `derf` sur `/home/derf/`.

## Modifications apportées

- Remplacement des chemins codés en dur de `/home/biqu/...` vers `/home/derf/...`
- Alignement des fichiers de configuration, du service systemd et des scripts d’installation
- Mise à jour des chemins par défaut pour les données, journaux, scènes LED et données de maintenance
- Mise à jour des exemples et de la documentation pour refléter l’utilisateur `derf`

## Fichiers concernés

- `config.py`
- `config.example.py`
- `server.py`
- `klipper-mcp.service`
- `install.sh`
- `scripts/install_spoolman.sh`
- `README.md`

## Détail des changements

### `config.py`

- `PRINTER_DATA_PATH` pointe maintenant vers `/home/derf/printer_data`
- `MAINTENANCE_DATA_FILE` pointe maintenant vers `/home/derf/klipper-mcp/data/maintenance.json`
- `AUDIT_LOG_FILE` pointe maintenant vers `/home/derf/klipper-mcp/data/audit.log`
- `LED_SCENES_FILE` pointe maintenant vers `/home/derf/klipper-mcp/scenes/led_scenes.json`

### `config.example.py`

- Même alignement que `config.py` pour garder l’exemple cohérent

### `server.py`

- Chemin de fallback du log d’audit corrigé vers `/home/derf/klipper-mcp/data/audit.log`

### `klipper-mcp.service`

- `User=derf`
- `Group=derf`
- `WorkingDirectory=/home/derf/klipper-mcp`
- `PATH` et `ExecStart` utilisent désormais `/home/derf/klipper-mcp/venv/...`

### `install.sh`

- Répertoire d’installation par défaut: `/home/derf/klipper-mcp`
- Vérification utilisateur ajustée pour `derf`
- Propriété du log système ajustée vers `derf:derf`

### `scripts/install_spoolman.sh`

- Répertoire Spoolman par défaut: `/home/derf/spoolman`
- Service systemd généré avec `User=derf`

### `README.md`

- Exemple SSH mis à jour avec `derf`

## Étapes pour lancer le MCP server

### 1. Vérifier la configuration

Éditer le fichier:

```bash
nano /home/derf/klipper-mcp/config.py
```

Vérifier au minimum:

- `MOONRAKER_URL`
- `API_KEY`
- `ARMED`
- `PRINTER_DATA_PATH`

### 2. Activer les commandes dangereuses si nécessaire

Par défaut, garder:

```python
ARMED = False
```

Passer à:

```python
ARMED = True
```

uniquement si tu veux autoriser les opérations potentiellement destructrices.

### 3. Démarrer le service

```bash
sudo systemctl start klipper-mcp
```

### 4. Vérifier l’état

```bash
sudo systemctl status klipper-mcp
```

### 5. Consulter les logs

```bash
tail -f /var/log/klipper-mcp.log
```

### 6. URL d’accès MCP

Le serveur MCP est accessible à l’adresse:

```text
http://10.0.0.123:8000/mcp
```

## Notes

- Si le service ne démarre pas, vérifier que le virtual environment existe bien dans `/home/derf/klipper-mcp/venv`
- Vérifier aussi que le fichier `klipper-mcp.service` a bien été copié dans `/etc/systemd/system/`
- Si tu changes les chemins dans `config.py`, garde les mêmes valeurs cohérentes dans le service et les scripts d’installation
