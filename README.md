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
**Vaultwarden 1.37.1**, en attendant que la mise à jour soit intégrée en amont.

Contexte : [issue #425][issue] — les versions récentes des clients Bitwarden ne
fonctionnent plus avec Vaultwarden 1.36.x. Le build upstream est par ailleurs cassé
par des pins de paquets Debian devenus obsolètes.

#### Différences avec l'upstream

Le fork est volontairement **minimal**. C'est la garantie de sécurité principale :
capabilities, volumes, mode réseau, ports, isolation et scripts s6 sont ceux
d'upstream, à l'octet près.

Base : upstream `main` @ `6874f7a`.

**`vaultwarden/Dockerfile`** — 3 lignes, reprises de la PR upstream [#433][pr433] :

| | Upstream | Ici |
|---|---|---|
| Image source | `vaultwarden/server:1.36.0` | `vaultwarden/server:1.37.1` |
| `libpq5` | `17.9-0+deb13u1` | `17.10-0+deb13u1` |
| `nginx` | `1.26.3-3+deb13u2` | `1.26.3-3+deb13u7` |

**`vaultwarden/config.yaml`** — identité de l'add-on uniquement :

| Clef | Upstream | Ici |
|---|---|---|
| `name` | `Vaultwarden` | `Vaultwarden Custom` |
| `slug` | `bitwarden` | `vaultwarden_custom` |
| `version` | `dev` | `1.37.1` |
| `url` | dépôt upstream | ce dépôt |

Ports, `map`, `options`, `schema`, `arch`, `init` : **inchangés**. Le port reste
`7277/tcp`, donc un reverse proxy existant n'a rien à modifier.

**Autres fichiers** : `rootfs/`, `translations/`, `build.yaml`, `DOCS.md`, icônes —
copiés tels quels. Seul `.README.j2` (gabarit de la CI upstream) a été retiré.

#### Construction

Il n'y a **pas** de clef `image:` dans `config.yaml` : le Supervisor construit
l'add-on localement sur la machine. Aucune CI, aucun registre, aucun identifiant
à gérer. Rien n'est compilé — le binaire et le web-vault sont copiés depuis
l'image officielle `vaultwarden/server`, publiée par le projet Vaultwarden.

Chaîne d'approvisionnement :

```
Home Assistant Supervisor
  └── ce dépôt (recette de build uniquement)
        ├── ghcr.io/hassio-addons/debian-base:9.3.0   (base upstream)
        ├── docker.io/vaultwarden/server:1.37.1       (binaire officiel Vaultwarden)
        └── paquets Debian 13 épinglés
```

#### Mettre à jour

Pour une nouvelle version de Vaultwarden :

1. Dans `vaultwarden/Dockerfile`, changer le tag de `FROM "vaultwarden/server:X.Y.Z"`.
2. Dans `vaultwarden/config.yaml`, aligner `version:` sur la même valeur.
3. Committer, pousser. Home Assistant propose la mise à jour et reconstruit.

**Le mode d'échec attendu, ce sont les pins Debian.** Debian retire les anciennes
révisions de ses dépôts à chaque point release ; `apt-get` échoue alors avec un
`Version '...' for '...' was not found`. Le message donne la version à mettre.
Vérifier sur `https://packages.debian.org/trixie/<paquet>` et corriger la ligne.
Les quatre paquets concernés : `libmariadb-dev-compat`, `libpq5`, `nginx`, `sqlite3`.

Réserver un suffixe `-N` (ex. `1.37.1-2`) pour les versions qui ne corrigent que
le packaging, sans changement de version Vaultwarden.

#### Revenir à l'upstream

Ce fork est **temporaire**. Quand [#433][pr433] sera fusionnée et publiée en amont,
la marche à suivre est l'inverse de la migration : arrêter cet add-on, copier son
`/data` vers celui de l'add-on officiel, redémarrer. Les données ne sont pas
partagées entre deux slugs différents.

[upstream]: https://github.com/hassio-addons/app-vaultwarden
[issue]: https://github.com/hassio-addons/app-vaultwarden/issues/425
[pr433]: https://github.com/hassio-addons/app-vaultwarden/pull/433

## Licence

Le code de l'add-on est sous licence MIT, héritée d'upstream. Voir
[`hassio-addons/app-vaultwarden`][upstream] pour les auteurs originaux.
