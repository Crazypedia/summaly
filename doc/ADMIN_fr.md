Summaly est un proxy rapide et sans état.

- **Répertoire d'installation**: `__INSTALL_DIR__`
- **Nom du service systemd**: `__ID__` (ou `summaly` par défaut)
- **Journaux (Logs)**: Vous pouvez consulter les journaux du service à `/var/log/__ID__/__ID__.log` ou via journalctl:
  `journalctl -u __ID__ -f`
