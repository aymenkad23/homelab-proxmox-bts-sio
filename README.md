# 🖥️ Homelab Proxmox VE — Infrastructure Virtualisée & Auto-hébergement

![Proxmox VE](https://img.shields.io/badge/Hyperviseur-Proxmox_VE-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Debian 12](https://img.shields.io/badge/OS-Debian_12-A81D33?style=flat-square&logo=debian&logoColor=white)
![Docker](https://img.shields.io/badge/Conteneurs-LXC_%26_Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Réseau](https://img.shields.io/badge/Réseau-NAT_%2F_iptables-2E7D32?style=flat-square)
![Formation](https://img.shields.io/badge/BTS_SIO-Option_SISR-0A66C2?style=flat-square)

---

## Présentation du projet

Dans le cadre de ma première année de **BTS SIO (Services Informatiques aux Organisations)** avec une orientation vers l'option **SISR (Solutions d'Infrastructure, Systèmes et Réseaux)**, j'ai conçu et déployé mon propre laboratoire de virtualisation (**Homelab**).

L'objectif de ce projet est de mettre en pratique l'administration systèmes et réseaux en conditions réelles en transformant un ordinateur portable aux ressources matérielles contraintes (**8 Go de RAM**) en un serveur d'infrastructure complet, isolé et sécurisé.

### Objectifs techniques
* **Optimiser les ressources matérielles :** Privilégier les conteneurs **LXC** non privilégiés plutôt que des machines virtuelles complètes afin de réduire l'empreinte mémoire et CPU.
* **Cloisonner les flux réseau :** Isoler les services hébergés dans un sous-réseau privé dédié derrière un bridge interne et gérer le routage sous Linux (`iptables`).
* **Sécuriser les services auto-hébergés :** Mettre en place un filtrage DNS réseau, chiffrer les accès sensibles via **HTTPS/TLS (OpenSSL)** et n'exposer aucun port sur Internet.

---

## Architecture Réseau

L'hôte Proxmox étant connecté au réseau domestique via une interface Wi-Fi (`wlo1`), une architecture de routage **NAT (Network Address Translation)** a été mise en place sur le bridge interne `vmbr0` afin d'offrir un accès Internet sortant aux conteneurs tout en redirigeant sélectivement les ports entrants utiles depuis le réseau local (`192.168.1.0/24`).

```text
                     ┌────────────────────────┐
                     │     INTERNET (WAN)     │
                     └───────────┬────────────┘
                                 │
                                 ▼
                     ┌────────────────────────┐
                     │         ROUTEUR  
                     │       IP : 192.168.1.1
                     └───────────┬────────────┘
                                 │  LAN : 192.168.1.0/24 (Wi-Fi)
           ┌─────────────────────┴─────────────────────┐
           ▼                                           ▼
┌─────────────────────┐                     ┌─────────────────────┐
│   PC FIXE WINDOWS   │                     │ PROXMOX VE (pve)    │
│   192.168.1.13      │◄── DNS / Services ─►│ wlo1: 192.168.1.200 │
│ DNS : 192.168.1.200 │                     │ Admin Web : :8006   │
└─────────────────────┘                     └──────────┬──────────┘
                                                       │
                                                       ▼
                                        ┌─────────────────────────┐
                                        │ PASSERELLE & PARE-FEU   │
                                        │ Bridge vmbr0            │
                                        │ IP : 10.10.10.1/24      │
                                        │ NAT (MASQUERADE) + DNAT │
                                        └──────────────┬──────────┘
                                                       │
                  ┌────────────────────────────────────┴──┐
                  │  Réseau Privé Virtuel : 10.10.10.0/24
                  │
                  ├──► [CT 100] AdGuard Home
                  │    • LXC Debian 12 (Non privilégié)
                  │    • IP : 10.10.10.10
                  │    • Ports : :53 (DNS) & :80 (Web)
                  │
                  ├──► [CT 101] Vaultwarden
                  │    • LXC Debian 12 + Docker
                  │    • IP : 10.10.10.11
                  │    • Port : :8443 (HTTPS / SSL OpenSSL)
                  │
                  └──► [CT 102] Dashboard
                       • LXC Debian 12
                       • IP : 10.10.10.12
                       • Port : :8080 (Web)
```

---

## Plan d'adressage & Services déployés

| Hôte / ID | Rôle / Service | Technologie | IP interne | Port(s) redirigé(s) | Accès LAN (`192.168.1.200`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`pve`** | Hyperviseur & Passerelle NAT | Proxmox VE (Debian) | `10.10.10.1` (`vmbr0`) | `8006/tcp` | `https://192.168.1.200:8006` |
| **`CT 100`** | **AdGuard Home** (Serveur DNS & filtrage) | LXC Debian 12 | `10.10.10.10` | `53/udp`, `53/tcp`, `80/tcp` | `http://192.168.1.200` |
| **`CT 101`** | **Vaultwarden** (Coffre-fort mots de passe) | LXC Debian 12 + Docker | `10.10.10.11` | `8443/tcp` | `https://192.168.1.200:8443` |
| **`CT 102`** | **Dashboard** (Portail & supervision) | LXC Debian 12 | `10.10.10.12` | `8080/tcp` | `http://192.168.1.200:8080` |

---

## À propos

**Aymen KADDAR** — Étudiant en 1ère année de **BTS SIO (option SISR)**  
*Actuellement à la recherche d'un stage conventionné de 6 semaines en administration systèmes & réseaux ou support IT du **24 mai au 2 juillet 2027** (Yvelines / Île-de-France).*

