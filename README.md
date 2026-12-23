# Brise OS 1.0 « Cabriolet »

<p align="center"><img src="images/brise-logo.png" width="200" alt="Logo Brise OS"></p>

<p align="center"><strong>Simple, léger, facile et sécurisé — pour tout débutant et amateur de Linux.</strong></p>

<p align="center">Créé par <strong>Gabin</strong> et <strong>Muse</strong>.</p>

> ⚠️ **Nouvelle distribution en phase de test** — testez Brise OS d'abord dans une machine virtuelle (VirtualBox conseillée : 4 Go de RAM, 4 cœurs, accélération 3D), avant de l'installer sur un vrai PC.

Brise OS est une distribution Linux légère pour tous les PC 64-bit (Intel, AMD, Nvidia). Basée sur le noyau **Linux 6.18.70 LTS** (vanilla, kernel.org) et **Debian trixie**, elle est pensée pour tout le monde : les débutants qui découvrent Linux comme les amateurs qui veulent un système rapide, propre et beau.

Simple à installer, léger à l'usage, facile et sécurisé au quotidien.

---

## 📸 Brise OS en images

![Le bureau](images/capture-bureau.png)
*Le bureau : icônes Fichiers, Navigateur, Boutique, Terminal et Installer Brise, Corbeille, barre des tâches avec l'heure*

![Le menu du clic droit](images/capture-menu-clic-droit.png)
*Le menu du clic droit sur le bureau : Actualiser, Nouveau fichier / dossier, Coller, Ouvrir le terminal, Paramètres…*

![L'installateur](images/capture-installateur.png)
*L'installateur : langue, clavier AZERTY, fuseau Europe/Paris, résolution et création de l'utilisateur*

![Les Réglages](images/capture-reglages.png)
*Les Réglages en une page : Wi-Fi, Son et Écran*

---

## 🔒 Sécurité

![Sécurité Brise OS](images/securite-arborescence.png)
*Comment Brise OS est sécurisé — arborescence des protections*

- **Connexion** : écran de connexion sécurisé (greetd + PAM), mot de passe obligatoire à l'installation, pas de connexion automatique. L'écran de connexion tourne sous un utilisateur système isolé (« greeter »).
- **Noyau** : Linux 6.18.70 LTS vanilla, avec KASLR, Stack Protector et mémoire noyau en lecture seule.
- **Système** : bureau Wayland (labwc) — les applications sont isolées les unes des autres. Session non-root (seatd), sudo réservé au groupe sudo.
- **Paquets et mises à jour** : dépôts Debian trixie signés, `apt update` + `apt upgrade` pendant l'installation, Boutique avec catalogue AppStream.
- **Réseau** : NetworkManager (Wi-Fi / Ethernet), heure synchronisée par NTP, aucun serveur distant installé (pas de SSH).

> Honnêteté : Brise OS n'a **pas** (pour l'instant) de chiffrement du disque, pas de pare-feu préinstallé et pas de Secure Boot (GRUB EFI non signé).

---

## ✨ Fonctionnalités

- **Bureau Wayland** (labwc) simple, beau et rapide, thème coucher de soleil années 80 (violet nuit, magenta, orange, jaune soleil).
- **Menus clairs et épurés** — tout se règle en graphique, simplement, comme sous Windows. Réglages en une page.
- **Écran de connexion moderne** : nom pré-rempli, mot de passe avec « Afficher », « Se souvenir de moi », horloge, fond Golf néon nuit.
- **Menu Démarrer** avec recherche, favoris et toutes les applications.
- **Boutique** d'applications (GNOME Software) avec recherche et mises à jour.
- **Installateur graphique** : langue, clavier AZERTY, utilisateur, résolution, avec `apt update` + `apt upgrade` pendant l'installation.
- **CherryTree** installé par défaut (prise de notes, dans le menu).
- **Presse-papiers** (Win+V) : historique, recopie par clic.
- **Corbeille** : clic droit pour vider ou restaurer les fichiers.
- **Copier / Couper / Coller** partout, glisser-déposer vers la Corbeille et le bureau, double-clic qui ouvre directement les applications.
- **Terminal GNU complet**, non limité (bash, coreutils, apt, systemd…).
- **Clavier AZERTY** par défaut, langue française, fuseau Europe/Paris.
- **Son** (AC97 + HDA), **Wi-Fi** et **Ethernet** (Intel, AMD, Nvidia, Realtek…).

---

## 🧱 Organisation de l'ISO

![Organisation de l'ISO](images/iso-organisation.png)
*Organisation de l'ISO : du démarrage (GRUB, BIOS + UEFI) aux applications, en passant par le noyau, le système de base et l'interface Labwc / Wayland.*

---

## 💾 Téléchargement

- **Release** : [Brise OS 1.0 « Cabriolet »](https://github.com/gabi71-yt/brise-os/releases/tag/v1.0)
- **ISO** : [brise-os-1.0-cabriolet-x86_64.iso](https://github.com/gabi71-yt/brise-os/releases/download/v1.0/brise-os-1.0-cabriolet-x86_64.iso) (984 Mo, x86_64, BIOS + UEFI)
- **SHA256** : `d9b1c0178867573842a0ca710b2daa5f828a01e5114dd3eac1cdfcb689cbf080`

Après téléchargement, vérifiez l'ISO :

```
sha256sum brise-os-1.0-cabriolet-x86_64.iso
```

La somme doit correspondre au SHA256 ci-dessus.

---

## 💿 Installation

### Dans VirtualBox (réglages conseillés)

- **4 Go de RAM**, **4 cœurs**, **accélération 3D** activée.
- Créez une machine virtuelle Linux 64-bit, disque de 20 Go minimum.
- Montez l'ISO `brise-os-1.0-cabriolet-x86_64.iso` comme lecteur CD/DVD et démarrez.

### Étapes

1. Le système démarre en **live** (session « brise », connexion automatique).
2. Double-cliquez sur **Installer Brise** sur le bureau.
3. Choisissez la **langue**, le **clavier** (AZERTY par défaut) et la **résolution** (avec test), puis le **disque** (il sera entièrement effacé).
4. Créez votre **utilisateur** (identifiant + mot de passe obligatoire) ou choisissez la connexion automatique.
5. L'installateur copie le système, fait un `apt update` + `apt upgrade` (avec la progression affichée ; si pas d'internet, il prévient et continue), puis installe GRUB (BIOS + UEFI).
6. **Retirez l'ISO du lecteur virtuel**, redémarrez : l'écran de connexion apparaît, tapez votre mot de passe et c'est parti.

### Sur un vrai PC

Gravez l'ISO sur une clé USB (avec Balena Etcher ou Rufus, par exemple), démarrez dessus et suivez les mêmes étapes. Brise OS marche sur tous les PC grand public 64-bit (Intel, AMD, Nvidia — graphiques, Wi-Fi, réseau).

---

## 📄 Licence et base

Brise OS est construit sur **Debian trixie** et le **noyau Linux 6.18.70 LTS** (kernel.org, GPL). Les logiciels livrés gardent leurs licences d'origine (GPL et autres licences libres).

---

## English summary

**Brise OS 1.0 "Cabriolet" — a simple, lightweight, easy and secure Linux distribution, for beginners and Linux enthusiasts alike.**

Based on the **Linux 6.18.70 LTS** kernel (vanilla, kernel.org) and **Debian trixie**, for all 64-bit PCs (Intel, AMD, Nvidia). It comes with a beautiful, clean Wayland desktop (labwc, 80s sunset theme), a modern login screen, a Start menu, an app store, a graphical installer (language, AZERTY keyboard, user, resolution, with apt update + upgrade during installation) and a full, unlimited GNU terminal.

Security: secure login (greetd + PAM, mandatory password, no auto-login), hardened LTS kernel (KASLR, read-only kernel memory), Wayland app isolation, non-root session, signed Debian repositories, no remote servers installed. No disk encryption, no pre-installed firewall and no Secure Boot (yet).

Recommended VirtualBox settings: 4 GB RAM, 4 cores, 3D acceleration.

Brise OS is a NEW distribution, still in testing phase — please test it first in a virtual machine (VirtualBox recommended) before installing it on a real PC.

Created by **Gabin** and **Muse**.
