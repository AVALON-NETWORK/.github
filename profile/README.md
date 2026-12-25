# Avalon Network

**Outils open source pour l'administration de systèmes Linux.** · [English below](#english)

Des outils simples, testés et documentés, faits pour servir tous les jours sur
de vraies machines.

## Projets

### [terminal](https://github.com/AVALON-NETWORK/terminal)

Un terminal complet pour Debian, Ubuntu et Arch Linux (zsh, tmux, Neovim,
fzf…), installé en une commande, en ligne ou sans réseau.

[![L'accueil de terminal : logo, état du système, puis la liste d'un dossier avec l'état git de chaque fichier](https://raw.githubusercontent.com/AVALON-NETWORK/terminal/main/docs/captures/accueil.png)](https://github.com/AVALON-NETWORK/terminal)

### [verifconf](https://github.com/AVALON-NETWORK/verifconf)

Vérifie `sshd_config` et `sudoers`, et signale les réglages dangereux. Un
binaire statique de 300 Ko, dont l'analyse est prouvée et confrontée au vrai
sshd et au vrai sudo.

[![verifconf lancé sur un serveur : sept constats, chacun avec son fichier, sa ligne, sa gravité et son code](https://raw.githubusercontent.com/AVALON-NETWORK/verifconf/main/docs/captures/verifconf.png)](https://github.com/AVALON-NETWORK/verifconf)

### À venir

Un extracteur tar prouvé sans écriture hors du dossier cible.

## Méthode

Les outils qui lisent des données venues d'ailleurs (fichiers de
configuration, archives, flux réseau) ont leurs parties critiques écrites en
[Rattle](https://github.com/anthropics/rattle) et vérifiées formellement.

- **Dire ce qui est prouvé, et ce qui ne l'est pas.** Chaque projet l'écrit
  dans son README. Rattle est une préversion de recherche non auditée ; une
  preuve porte sur un modèle formel de x86 et de Linux, pas sur le processeur
  et le noyau eux-mêmes.
- **Confronter la spécification au vrai programme.** Une preuve ne vaut que si
  la spécification décrit bien l'outil réel : la CI compare chaque modèle au
  programme qu'il décrit, sur des fichiers aléatoires. Pour verifconf, cette
  confrontation a trouvé quatre écarts que la preuve ne pouvait pas voir.
- **Des preuves vérifiables par tous.** Spécifications et preuves sont dans le
  dépôt, et la CI les revérifie à chaque changement.
- **Des binaires statiques et traçables.** Compilés en CI, avec attestation de
  provenance.

Pour contribuer ou signaler un défaut : [CONTRIBUTING.md](https://github.com/AVALON-NETWORK/.github/blob/main/CONTRIBUTING.md).

---

## English

**Open source tools for Linux system administration.**

Simple, tested and documented tools, made for everyday use on real machines.

- **[terminal](https://github.com/AVALON-NETWORK/terminal/blob/main/README.en.md)**:
  a complete terminal for Debian, Ubuntu and Arch Linux (zsh, tmux, Neovim,
  fzf…), installed with one command, online or offline.
- **[verifconf](https://github.com/AVALON-NETWORK/verifconf/blob/main/README.en.md)**:
  checks `sshd_config` and `sudoers` and reports dangerous settings. A 300 KB
  static binary whose analysis is proved and checked against the real sshd
  and sudo.
- **Coming next**: a tar extractor proved never to write outside the target
  directory.

Tools that read untrusted input have their critical parts written in
[Rattle](https://github.com/anthropics/rattle) and formally verified. Each
project states what is proved and what is not: Rattle is an unaudited research
preview, and a proof holds for a model of x86 and Linux, not for the real
machine. Each specification is also checked in CI against the real program it
models; for verifconf, this found four gaps the proof could not see.
Specifications and proofs live in each repository and are rechecked in CI;
static binaries are built in CI with provenance attestations.

To contribute or report a defect, see
[CONTRIBUTING.md](https://github.com/AVALON-NETWORK/.github/blob/main/CONTRIBUTING.md).
