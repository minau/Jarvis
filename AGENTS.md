# AGENTS.md — Règles du projet Jarvis

Ce document définit les règles de contribution pour les agents (Codex et assimilés).

## Règles de découpage des PR

1. **Une PR = une capacité fonctionnelle.**
2. **Ne pas mélanger** dans une même PR les domaines suivants :
   - infra
   - audio
   - mémoire
   - orchestration
3. Si une capacité touche plusieurs domaines, découper en plusieurs PR ordonnées.

## Règles d'architecture

1. Jarvis est le cerveau conversationnel (STT/TTS, mémoire, orchestration, personnalité).
2. Home Assistant est un moteur domotique externe.
3. **Interdiction de coder la voix dans Home Assistant** (pas de STT, pas de TTS, pas de logique de conversation principale).

## Configuration et variables d'environnement

1. Toute nouvelle variable d'environnement doit être :
   - ajoutée à `.env.example`
   - documentée dans `README.md` (ou doc dédiée)
2. Éviter les valeurs magiques en dur dans le code/infra.

## Qualité attendue

- Placeholders propres et explicitement marqués `TODO`.
- Pas d'implémentation métier complexe sans documentation.
- Maintenir un langage clair en français ou anglais, cohérent dans le fichier.
