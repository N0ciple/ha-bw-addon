# Changelog

## 1.37.1

Première version de ce fork, basée sur `hassio-addons/app-vaultwarden` @ `6874f7a`.

### Modifié

- Vaultwarden passe de 1.36.0 à **1.37.1**, ce qui restaure la compatibilité avec
  les versions récentes des clients Bitwarden ([issue #425][issue]) et intègre les
  correctifs de sécurité de la 1.37.x (SSRF, accès inter-organisations, DDoS).
- Pins Debian rafraîchis pour que le build passe : `libpq5` 17.9 → 17.10-0+deb13u1,
  `nginx` 1.26.3-3+deb13u2 → deb13u7. Reprise de la PR upstream [#433][pr433].
- Identité de l'add-on : nom, slug (`vaultwarden_custom`) et URL du dépôt.

### Inchangé

Port `7277/tcp`, options, schéma de configuration, architectures, scripts s6,
configuration nginx, isolation du conteneur. Aucun port ni privilège ajouté.

[issue]: https://github.com/hassio-addons/app-vaultwarden/issues/425
[pr433]: https://github.com/hassio-addons/app-vaultwarden/pull/433
