# Configuration MCP Klipper — SmartPi + Claude Desktop

**Plateforme :** SmartPi / Orange Pi — Klipper + Moonraker  
**Serveur MCP :** [Charleslotto/klipper-mcp](https://github.com/Charleslotto/klipper-mcp)  
**Client :** Claude Desktop (Windows) + mcp-proxy  
**Date :** 2026-06-02

---

## 1. Prérequis

###########################################################################
ATTENTION CE DEPOT PAR DEFAUT EST CONFIGURE POUR LE USER  **/home/biqu/**
DONC INCOMPATIBLE AVEC UN AUTRE USER. 
C'EST POURQUOI DANS "klipper-mcp-main" 
TOUT A ETE RECONFIGURE POUR **/home/fred/**.
########################################################################### 

### Sur le SmartPi

- Klipper + Moonraker opérationnels
- Python 3 + virtualenv disponibles
- Port `8000` accessible sur le réseau local

### Sur le PC Windows

```powershell
pip install mcp-proxy
mcp-proxy --version
# mcp-proxy 0.12.0
```

---

## 2. Installation du serveur klipper-mcp

```bash
cd ~
git clone https://github.com/Charleslotto/klipper-mcp
cd klipper-mcp
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

## 3. Service systemd

Chemin : `/etc/systemd/system/klipper-mcp.service`

```ini
[Unit]
Description=Klipper MCP Server
After=network.target moonraker.service
Wants=moonraker.service

[Service]
Type=simple
User=derf
Group=derf
WorkingDirectory=/home/derf/klipper-mcp
Environment="PATH=/home/derf/klipper-mcp/venv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
ExecStart=/home/derf/klipper-mcp/venv/bin/python server.py
Restart=always
RestartSec=10
StandardOutput=append:/var/log/klipper-mcp.log
StandardError=append:/var/log/klipper-mcp.log

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable klipper-mcp
sudo systemctl start klipper-mcp
sudo systemctl status klipper-mcp
```

**Vérification du port :**

```bash
sudo ss -tlnp | grep 8000
# LISTEN 0  128  10.0.0.123:8000  0.0.0.0:*  users:(("python",...))
```

---

## 4. Validation du endpoint MCP

```bash
curl -X POST http://10.0.0.123:8000/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{}},"id":1}'
```

**Réponse attendue :**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2024-11-05",
    "serverInfo": {
      "name": "klipper-mcp",
      "version": "1.0.0"
    },
    "capabilities": {
      "tools": {"listChanged": false}
    }
  }
}
```

---

## 5. Diagnostic — Erreurs rencontrées

### Erreur 1 — `klipper-mcp` hors de `mcpServers`

**Cause :** La clé `klipper-mcp` était placée au même niveau que `mcpServers` dans le JSON.

```json
// ❌ Incorrect
{
  "mcpServers": { ... },
  "klipper-mcp": { ... }     ← hors de mcpServers
}

// ✅ Correct
{
  "mcpServers": {
    "klipper-mcp": { ... }   ← dans mcpServers
  }
}
```

---

### Erreur 2 — Transport SSE incompatible

**Cause :** `mcp-proxy` sans option de transport tente un GET SSE. Le serveur klipper-mcp n'expose pas de endpoint SSE, uniquement POST JSON-RPC.

```
httpx.HTTPStatusError: Client error '405 Method Not Allowed'
```

**Solution :** Utiliser le transport `streamablehttp` :

```powershell
mcp-proxy --transport=streamablehttp http://10.0.0.123:8000/mcp
# HTTP/1.1 200 OK — Negotiated protocol version: 2024-11-05
```

---

## 6. Configuration Claude Desktop finale

Chemin : `C:\Users\Fred\AppData\Roaming\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "reddit": {
      "command": "npx",
      "args": ["-y", "reddit-mcp-buddy"]
    },
    "Home Assistant": {
      "command": "mcp-proxy",
      "args": [
        "--transport=streamablehttp",
        "--stateless",
        "http://10.0.0.128:8123/api/mcp"
      ],
      "env": {
        "API_ACCESS_TOKEN": "VOTRE_TOKEN"
      }
    },
    "github": {
      "command": "C:\\Users\\Fred\\Downloads\\github-mcp-server.exe",
      "args": ["stdio"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "VOTRE_TOKEN"
      }
    },
    "linkedin": {
      "command": "uvx",
      "args": ["linkedin-scraper-mcp@latest"],
      "env": {
        "UV_HTTP_TIMEOUT": "300"
      }
    },
    "klipper-mcp": {
      "command": "mcp-proxy",
      "args": [
        "--transport=streamablehttp",
        "http://10.0.0.123:8000/mcp"
      ]
    }
  }
}
```

> **Important :** Après modification, quitter Claude Desktop depuis la barre des tâches (clic droit → Quitter) et relancer. Fermer la fenêtre ne suffit pas.

---

## 7. Vérification JSON avant redémarrage

```powershell
Get-Content "$env:APPDATA\Claude\claude_desktop_config.json" | python -m json.tool
```

---

## 8. Outils MCP disponibles

| Outil | Description |
|---|---|
| `get_temperatures` | Températures actuelles bed + nozzle |
| `get_printer_status` | État complet de l'imprimante |
| `get_temperature_history` | Historique des températures |
| `detect_temperature_anomalies` | Analyse des anomalies thermiques |
| `set_temperature` | Définir la cible de température |

**Exemple de résultat `get_temperatures` :**

```json
{
  "temperatures": {
    "heater_bed":  { "current": 26.5, "target": 0.0, "power": 0.0 },
    "extruder":    { "current": 25.4, "target": 0.0, "power": 0.0 }
  }
}
```

---

## Récapitulatif des corrections

| Problème | Cause | Solution |
|---|---|---|
| `klipper-mcp` absent de Claude Desktop | Clé hors de `mcpServers` | Déplacer dans `mcpServers` |
| `Server transport closed unexpectedly` | Transport SSE par défaut incompatible | Ajouter `--transport=streamablehttp` |
| `405 Method Not Allowed` | GET sur endpoint POST uniquement | Normal — le serveur fonctionne |
