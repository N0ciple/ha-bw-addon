# N0ciple — Add-ons Home Assistant

Dépôt d'add-ons personnel pour Home Assistant OS.

## Ajouter ce dépôt

Dans Home Assistant : **Paramètres → Modules complémentaires → Boutique → ⋮ → Dépôts**, puis coller :

```
https://github.com/N0ciple/ha-bw-addon
```

## Add-ons

### Vaultwarden Custom

Fork de [`hassio-addons/app-vaultwarden`][upstream] (MIT, © Franck Nijhof) embarquant
**Vaultwarden 1.37.2**.

Cette version est **requise** pour les clients Bitwarden 2026.8.0 et suivants
([notes amont][rel1372]).

#### Différences avec l'upstream

Base : upstream [`v0.28.1`][v0281] (22/08/2026).

Le fork est volontairement **minimal**. C'est la garantie de sécurité principale :
capabilities, volumes, mode réseau, ports, isolation et scripts s6 sont ceux
d'upstream, à l'octet près.

Depuis `v0.28.1`, l'upstream a intégré les correctifs qui avaient motivé ce fork
(Vaultwarden 1.37.2 et pins Debian rafraîchis). **`vaultwarden/Dockerfile`,
`build.yaml` et `rootfs/` sont désormais identiques à l'upstream** — il ne reste
plus aucune divergence technique.

Seul **`vaultwarden/config.yaml`** diffère, et uniquement sur l'identité de l'add-on :

| Clef | Upstream | Ici |
|---|---|---|
| `name` | `Vaultwarden` | `Vaultwarden Custom` |
| `slug` | `bitwarden` | `vaultwarden_custom` |
| `version` | `dev` | `1.37.2` |
| `url` | dépôt upstream | ce dépôt |

Ports, `map`, `options`, `schema`, `arch`, `init` : **inchangés**. Le port reste
`7277/tcp`, donc un reverse proxy existant n'a rien à modifier.

**Autres fichiers** : `translations/`, `DOCS.md`, icônes — copiés tels quels.
Seul `.README.j2` (gabarit de la CI upstream) a été retiré ; `CHANGELOG.md` est
propre à ce fork.

#### Construction

Il n'y a **pas** de clef `image:` dans `config.yaml` : le Supervisor construit
l'add-on localement sur la machine. Aucune CI, aucun registre, aucun identifiant
à gérer. Rien n'est compilé — le binaire et le web-vault sont copiés depuis
l'image officielle `vaultwarden/server`, publiée par le projet Vaultwarden.

Chaîne d'approvisionnement :

```
Home Assistant Supervisor
  └── ce dépôt (recette de build uniquement)
        ├── ghcr.io/hassio-addons/debian-base:9.4.0   (base upstream)
        ├── docker.io/vaultwarden/server:1.37.2       (binaire officiel Vaultwarden)
        └── paquets Debian 13 épinglés
```

#### Mettre à jour

Pour une nouvelle version de Vaultwarden :

1. Dans `vaultwarden/Dockerfile`, changer le tag de `FROM "vaultwarden/server:X.Y.Z"`.
2. Dans `vaultwarden/config.yaml`, aligner `version:` sur la même valeur.
3. Committer, pousser. Home Assistant propose la mise à jour et reconstruit.

Maintenant que l'upstream suit de nouveau les versions de Vaultwarden, le plus
simple est de recopier son `vaultwarden/Dockerfile` et son `vaultwarden/build.yaml`
tels quels depuis la dernière release, puis d'ajuster `version:` dans `config.yaml`.

**Le mode d'échec attendu, ce sont les pins Debian.** Debian retire les anciennes
révisions de ses dépôts à chaque point release ; `apt-get` échoue alors avec un
`Version '...' for '...' was not found`. Le message donne la version à mettre.
Vérifier sur `https://packages.debian.org/trixie/<paquet>` et corriger la ligne.
Les quatre paquets concernés : `libmariadb-dev-compat`, `libpq5`, `nginx`, `sqlite3`.
Attention : certains pins pointent vers `trixie-security` (c'est le cas de `libpq5`
en 17.11-0+deb13u1) et n'apparaissent donc pas dans `trixie` tout court.

Réserver un suffixe `-N` (ex. `1.37.2-2`) pour les versions qui ne corrigent que
le packaging, sans changement de version Vaultwarden.

#### Revenir à l'upstream

Ce fork est **temporaire**, et sa raison d'être a disparu : l'upstream `v0.28.1`
embarque la même version de Vaultwarden avec un Dockerfile identique. Migrer en
sens inverse est donc possible dès maintenant — arrêter cet add-on, copier son
`/data` vers celui de l'add-on officiel, redémarrer. Les données ne sont pas
partagées entre deux slugs différents.

[upstream]: https://github.com/hassio-addons/app-vaultwarden
[v0281]: https://github.com/hassio-addons/app-vaultwarden/releases/tag/v0.28.1
[rel1372]: https://github.com/dani-garcia/vaultwarden/releases/tag/1.37.2

## Licence

Le code de l'add-on est sous licence MIT, héritée d'upstream. Voir
[`hassio-addons/app-vaultwarden`][upstream] pour les auteurs originaux.
