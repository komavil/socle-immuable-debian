# socle-immuable-debian

**by [Komavil](https://komavil.eu)** · [GitHub](https://github.com/komavil) · [YouTube](https://www.youtube.com/@komavil)

*[English version](README.md)*

Le système Debian 13 placé sous toutes les appliances serveur k\*. Il est en lecture seule, signé, et vérifié à chaque
démarrage. Il ne s'installe pas seul : chaque appliance le contient déjà.

## Ce qu'il apporte

| | |
|---|---|
| **Système en lecture seule** | un redémarrage remet la version publiée |
| **Signé** | une image modifiée ne démarre pas |
| **Mises à jour sans risque** | l'ancienne version revient toute seule |
| **Données à part** | sur leur propre disque |
| **Console locale** | réseau, état, redémarrage, réinitialisation |
| **Dépannage** | depuis l'ISO d'installation |
| **Langues** | français, anglais |

## Où il tourne

| | amd64 (Intel, AMD) | arm64 |
|---|---|---|
| Machine | Serveur physique UEFI | Raspberry Pi 4 |
| Machine virtuelle | VMware, Proxmox, Hyper-V, XCP-ng, KVM | non |
| Formats | ISO, OVA, image USB | image USB (clé USB, SSD USB ou carte SD) |

L'image Raspberry Pi est en préparation. Le Raspberry Pi 5 n'est pas pris en charge.

## Pour les développeurs

[Construire](docs/building.md) · [Journal des versions](CHANGELOG.md) (en anglais)

Les fonctions communes aux applications elles-mêmes (connexion, sauvegarde, page des mises à jour) sont dans
[ksocle-immuable-app](https://github.com/komavil/ksocle-immuable-app).

## Licence

[AGPL-3.0-or-later](LICENSE). Auteurs : Gregory Roche, Claude Code.
