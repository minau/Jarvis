# Jarvis Monorepo

Monorepo initial pour un Jarvis personnel **centré sur la conversation et l'orchestration**, avec Home Assistant comme **moteur domotique externe uniquement**.

## Vision

- **Jarvis** gère :
  - STT (speech-to-text)
  - TTS (text-to-speech)
  - mémoire
  - orchestration d'actions et de compétences
  - personnalité et logique conversationnelle
- **Home Assistant** gère :
  - états d'équipements
  - automatismes domotiques
  - intégrations de protocoles (Zigbee, MQTT, etc.)

> Règle fondamentale : **pas de logique voix/conversation principale dans Home Assistant**.

## Structure du repo

```text
src/
  Jarvis.Orchestrator/
  Jarvis.Memory/
  Jarvis.HomeAssistantConnector/
  Jarvis.Contracts/
  Jarvis.AudioGateway/
  Jarvis.TtsGateway/
infra/
  docker/
    docker-compose.yml
    homeassistant/
      configuration.yaml
      automations.yaml
      scripts.yaml
docs/
  architecture.md
  roadmap.md
AGENTS.md
.env.example
README.md
```

## Développement local (Mac) et cible Linux / Raspberry Pi

Ce squelette est pensé pour :
- dev local sur macOS (Docker Desktop)
- déploiement futur sur Linux / Raspberry Pi (Docker Engine)

### 1) Préparer l'environnement

```bash
cp .env.example .env
```

### 2) Lancer Home Assistant (service séparé)

```bash
docker compose -f infra/docker/docker-compose.yml up -d
```

### 3) Vérifier

- URL : `http://localhost:${HA_PORT:-8123}`
- Données persistées dans `infra/docker/homeassistant`

## Contrat d'architecture Jarvis ↔ Home Assistant

- Jarvis appelle Home Assistant via `Jarvis.HomeAssistantConnector` (API / WebSocket).
- Home Assistant **n'est jamais** responsable du STT/TTS ni de la conversation principale.
- `Jarvis.Contracts` centralise les contrats d'échange inter-modules.

## Prochaine étape recommandée

- Implémenter d'abord la capacité “commande domotique simple” :
  1. Orchestrator reçoit une intention structurée
  2. Connector convertit en appel Home Assistant
  3. Memory journalise l'action
