# TP2 — Fiche de surface d'attaque d'ACME

Nom / identifiant : Dubois Augustin - Matricule : HE202570
Date : 12/12
Position d'observation : Kali, hôte des deux réseaux Docker du labo.

## Carte observée

| IP | Ports et protocoles testés | Services / versions identifiées | Limites / vérifications restantes |
|---|---|---|---|
| 172.21.0.10 | TCP top-1000 (`-sV`) | 80/tcp — Apache httpd 2.4.69 (Unix) | ports hauts et UDP non testés |
| 172.21.0.11 | TCP top-1000 (`-sV`) | 22/tcp — OpenSSH 8.9p1 (Ubuntu) | ports hauts et UDP non testés |
| 172.21.0.13 | TCP top-1000 puis `-p6379` | 6379/tcp — Redis 7.4.11 | port hors top-1000, trouvé par scan ciblé |
| 172.21.0.14 | TCP top-1000 (`-sV`) | aucun port ouvert — hôte discret | UDP et ports hauts non testés : « sans service » non prouvé de façon absolue |
| 172.22.0.12 | TCP top-1000 (`-sV`) | 3306/tcp — MySQL 8.0.43 | ports hauts et UDP non testés |
| 172.22.0.13 | TCP top-1000 (`-sV`) | 139 et 445/tcp — Samba smbd 4 | version précise de Samba non identifiée |
| 172.22.0.14 | UDP `-p161` (`-sU`) | 161/udp — SNMP (pysnmp), hôte « enum-edge-router-01 » | tous ports TCP fermés ; visible seulement en UDP |

Les passerelles `.1` sont des interfaces de Kali : les distinguer des sept cibles.
Une version non identifiée ou une vulnérabilité non démontrée n'est pas à inventer.

### 1d — Information NSE retenue
- Script : `redis-info` sur 172.21.0.13:6379
- Information : profil complet du serveur Redis (version 7.4.11, OS, rôle master, bind *, connexions clientes) obtenu sans authentification.
- Nature : preuve de configuration (accès non authentifié), pas seulement une version.
- Ce que ça ne prouve pas encore : on a seulement lu les infos ; on n'a pas démontré qu'on peut écrire des clés ou lire des données sensibles (même si l'absence d'auth le laisse fortement supposer).

## Constat 1

- Observation et preuve (commande, fichier de sortie ou paquet) :
- Condition d'accès (invité, compte fourni, secret partagé, test de vulnérabilité) :
- Risque / information réellement accessible :
- Ce que la preuve ne démontre pas :
- Protection proposée et vérification attendue (y compris l'usage légitime) :

## Constat 2

- Observation et preuve :
- Condition d'accès :
- Risque / information réellement accessible :
- Ce que la preuve ne démontre pas :
- Protection proposée et vérification attendue :

## Synthèse

Que corriger en premier, et pourquoi ? (3 lignes maximum)

## Traces conservées

- Sorties Nmap :
- PCAP et paquet commenté :
- Preuve pour Moodle : capture + commande + une phrase.
