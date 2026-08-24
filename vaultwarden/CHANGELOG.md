# Changelog

## 1.37.2

Alignement sur l'upstream `hassio-addons/app-vaultwarden` @ [`v0.28.1`][v0281]
(publié le 22/08/2026), qui a rattrapé son retard : le Dockerfile, `build.yaml`
et `rootfs/` du fork sont maintenant **identiques à l'octet près** à ceux
d'upstream. Seul `config.yaml` diffère encore (identité de l'add-on).

### Modifié

- Vaultwarden passe de 1.37.1 à **1.37.2**. Cette version est **requise** pour
  les clients Bitwarden 2026.8.0 et suivants ([notes amont][rel1372]).
- Image de base `debian-base` 9.3.0 → **9.4.0**.
- Pin `libpq5` 17.10-0+deb13u1 → **17.11-0+deb13u1** (disponible dans
  `trixie-security`).
- Scripts s6 `nginx/finish` et `vaultwarden/finish` : corrections shellcheck
  reprises d'upstream (SC2155, SC2004). Aucun changement de comportement.

### Inchangé

Port `7277/tcp`, options, schéma de configuration, architectures, configuration
nginx, isolation du conteneur. Aucun port ni privilège ajouté.

[v0281]: https://github.com/hassio-addons/app-vaultwarden/releases/tag/v0.28.1
[rel1372]: https://github.com/dani-garcia/vaultwarden/releases/tag/1.37.2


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
