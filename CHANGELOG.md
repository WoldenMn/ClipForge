# Changelog

Les modifications notables de ClipForge sont notées ici, au format Keep a
Changelog, et les versions suivent le versionnage sémantique.

## [1.0.1] - 2026-12-22

### Corrigé

- Intégration continue : l'installation de ffmpeg réessaie après une coupure
  réseau et s'arrête au bout de dix minutes au lieu de bloquer le job.

### Sécurité

- Dépendance Python dnspython mise à jour en 2.9.2 (GHSA-vvf4-9x63-8xvv).
- Dépendance Python filelock mise à jour en 4.3.0 (GHSA-22wc-j8c9-7gxg,
  GHSA-386w-3w6q-9c53).
- Dépendance Rust url mise à jour en 2.5.9 (GHSA-hrj5-67jp-wqp9).
- Dépendance Rust cookie mise à jour en 0.18.3 (GHSA-8wcq-xq25-7fhm).
- Dépendance Rust serde_json mise à jour en 1.0.157 (RUSTSEC-2026-0649,
  RUSTSEC-2026-0650).

## [1.0.0] - 2026-11-11

Première version publique. ClipForge transforme une VOD de stream, Twitch ou
enregistrement OBS, en clips verticaux courts et sous-titrés, entièrement en
local sous Windows.

### Ajouté

- Repérage des moments forts par l'audio, le chat replay et la transcription,
  avec un classement par IA en option.
- Transcription par faster-whisper sur carte graphique, mots recalés par
  l'aligneur de WhisperX quand il est installé.
- Rendu vertical par FFmpeg et NVENC, sous-titres animés, zones sûres des
  réseaux, son normalisé à −14 LUFS.
- Montage automatique : coupes sur les silences, accroche en ouverture, zooms
  sur les temps forts.
- Mode automatique d'une adresse de VOD jusqu'à cinq clips prêts à poster.
- Application native Tauri et installeur MSI.
