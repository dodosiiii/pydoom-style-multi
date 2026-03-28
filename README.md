# PyDoom Online — v0.1

Prototype FPS 2.5D en Python (raycasting), multijoueur en ligne (hôte + client).

**Copyright**: © dodosi

---

## Features

- Raycasting 2.5D
- Multijoueur en ligne (1 hôte + 1 client)
- Lobby prêt/pas prêt
- 2 armes (pistolet / shotgun) + rechargement
- HUD (HP, munitions, armes, scoreboard)
- Projectiles visibles + impacts
- Textures murs/sol + éclairage simple
- UPnP automatique (si `miniupnpc` installé)

---

## Requirements

- **Python 3.10+** recommandé
- Windows / Linux / macOS
- Dépendances Python:
  - `pygame`
  - `miniupnpc` (optionnel, pour UPnP)

Installation:

```bash
pip install pygame miniupnpc
```

---

## Run

```bash
python pydoom_online.py
```

Menu:
- **Host & Play** : lance le serveur et joue sur ce PC
- **Join Game** : entre l’IP de l’hôte

Si UPnP est dispo, l’IP publique est affichée dans le lobby.

---

## Controls (AZERTY)

- Move: `Z Q S D`
- Turn: Arrow Left/Right
- Shoot: Left mouse
- Weapons: `1` / `2`
- Reload: `R`
- Lobby: `SPACE` ready, host `ENTER` to start

---

## Networking

Le jeu utilise le port **TCP 50007**.

Si le client ne peut pas rejoindre:
- Autoriser le port dans le pare-feu
- Activer UPnP sur la box (ou configurer un port forwarding manuel)

---

## Project Structure

- `pydoom_online.py` : tout le jeu (serveur + client)

---

## License

Ce prototype est un projet expérimental.  
Usage libre pour apprentissage / prototype.  
Crédit: © dodosi
"# pydoom-style-multi" 
