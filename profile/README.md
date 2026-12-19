# Avalon Network

**Outils open source pour l'administration de systèmes Linux.** · [English below](#english)

Des outils simples, testés et documentés. Les nouveaux sont conçus pour lire
sans risque des données venues d'ailleurs (fichiers de configuration,
archives, flux réseau) : leurs parties critiques sont écrites en
[Rattle](https://github.com/anthropics/rattle) et vérifiées formellement. On
prouve qu'elles ne paniquent pas, terminent et respectent leur spécification.

## Projets

| Projet | Rôle | État |
|---|---|---|
| [terminal](https://github.com/AVALON-NETWORK/terminal) | Terminal zsh, Oh My Zsh et tmux pour Debian et Ubuntu, installation idempotente et épinglée | Disponible |
| Vérificateur `sudoers` / `sshd_config` | Contrôle et audit des fichiers de privilèges et du serveur SSH, par des parseurs prouvés | En préparation |
| Extracteur tar sans traversée de chemins | Extraction prouvée sans écriture hors du dossier cible | Prévu |

## Principes

- **Dire ce qui est prouvé, et ce qui ne l'est pas.** Chaque projet publie son
  modèle de menace. Rattle est une préversion de recherche non auditée ; une
  preuve porte sur un modèle formel de x86 et de Linux, pas sur le processeur
  et le noyau eux-mêmes.
- **Des preuves vérifiables par tous.** Spécifications et preuves sont dans le
  dépôt, et la CI les revérifie à chaque changement.
- **Des binaires statiques et traçables.** Compilés en CI, avec attestation de
  provenance.

---

## English

**Open source tools for Linux system administration.**

Simple, tested and documented tools. New ones are built to read untrusted input
safely (configuration files, archives, network streams): their critical parts
are written in [Rattle](https://github.com/anthropics/rattle) and formally
verified, proven not to panic, to terminate and to meet their specification.

| Project | Purpose | Status |
|---|---|---|
| [terminal](https://github.com/AVALON-NETWORK/terminal) | zsh, Oh My Zsh and tmux for Debian and Ubuntu, idempotent and pinned setup | Available |
| `sudoers` / `sshd_config` checker | Checks and audits privilege and SSH server configuration with proven parsers | In progress |
| Path-traversal-free tar extractor | Extraction proven never to write outside the target directory | Planned |

Each project states what is proven and what is not. Rattle is an unaudited
research preview, and a proof holds for a model of x86 and Linux, not for the
real machine. Specifications and proofs live in each repository and are
rechecked in CI; static binaries are built in CI with provenance attestations.
