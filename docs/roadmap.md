# Roadmap initiale

## Phase 0 — Squelette (actuel)

- [x] Structure monorepo
- [x] Docker Compose Home Assistant séparé
- [x] Documentation architecture et règles agent
- [x] Placeholders de modules

## Phase 1 — Contrats et pipeline minimal

- [ ] Définir contrats d'intentions dans `Jarvis.Contracts`
- [ ] Exposer endpoint minimal dans `Jarvis.Orchestrator`
- [ ] Ajouter appel de test vers Home Assistant dans `Jarvis.HomeAssistantConnector`

## Phase 2 — Mémoire et observabilité

- [ ] Journal d'interactions dans `Jarvis.Memory`
- [ ] Traçage des appels orchestrateur/connector
- [ ] Configuration centralisée des variables d'environnement

## Phase 3 — Audio/TTS (hors Home Assistant)

- [ ] Implémenter passerelle STT dans `Jarvis.AudioGateway`
- [ ] Implémenter passerelle TTS dans `Jarvis.TtsGateway`
- [ ] Connecter le flux voix complet via `Jarvis.Orchestrator`

## Phase 4 — Préparation Raspberry Pi/Linux

- [ ] Images multi-arch (amd64/arm64)
- [ ] Profils compose dev/prod
- [ ] Durcissement des secrets et persistance
