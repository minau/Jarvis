# Architecture (squelette)

## Principes

1. Jarvis est responsable de la voix, mémoire, orchestration et personnalité.
2. Home Assistant est un système externe piloté par Jarvis.
3. Les contrats inter-modules sont centralisés dans `Jarvis.Contracts`.

## Modules

- `Jarvis.Orchestrator` : pipeline conversationnel, routage d'intentions, coordination.
- `Jarvis.Memory` : stockage contextuel (court/long terme), historique, résumés.
- `Jarvis.HomeAssistantConnector` : adaptateur API/WS vers Home Assistant.
- `Jarvis.Contracts` : DTOs, événements, interfaces partagées.
- `Jarvis.AudioGateway` : entrée audio/STT gateway (placeholder).
- `Jarvis.TtsGateway` : sortie vocale/TTS gateway (placeholder).

## Flux de base

1. Audio entrant → `AudioGateway`
2. Texte/intention → `Orchestrator`
3. Si action domotique → `HomeAssistantConnector`
4. Résultat + contexte → `Memory`
5. Réponse finalisée → `TtsGateway`

## Contraintes d'architecture

- Aucune logique métier vocale dans Home Assistant.
- Home Assistant peut exposer des entités/services, mais pas l'intelligence conversationnelle.
- Les intégrations futures doivent respecter la séparation des responsabilités.
