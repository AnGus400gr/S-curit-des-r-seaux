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

### 1c — SYN vs TCP connect (172.21.0.11, ports 22,80)
- Commandes : `sudo nmap -sS -p22,80 172.21.0.11` et `sudo nmap -sT -p22,80 172.21.0.11`
- Résultat identique : 22/tcp ouvert, 80/tcp fermé.
- SYN (-sS) : handshake partiel (SYN/SYN-ACK/RST), forge les paquets → nécessite root ; plus discret côté logs applicatifs.
- Connect (-sT) : connexion complète via l'OS → sans privilège ; plus facilement journalisée par l'application.
- Conclusion : la méthode ne change pas les ports trouvés, mais change les privilèges requis et la visibilité. Discret dans les logs appli ≠ invisible sur le réseau (cf. PCAP 2d).

### 1d — Information NSE retenue
- Script : `redis-info` sur 172.21.0.13:6379
- Information : profil complet du serveur Redis (version 7.4.11, OS, rôle master, bind *, connexions clientes) obtenu sans authentification.
- Nature : preuve de configuration (accès non authentifié), pas seulement une version.
- Ce que ça ne prouve pas encore : on a seulement lu les infos ; on n'a pas démontré qu'on peut écrire des clés ou lire des données sensibles (même si l'absence d'auth le laisse fortement supposer).

## Constat 1 — Secret technique stocké en clair dans MySQL

- Observation et preuve : table `system_config` → backup_user=adminservice, backup_pw=BaK-2024-c0ld! en clair. Commande : `mysql -h 172.22.0.12 -u root -p'enumR0ot' --skip-ssl` puis `SELECT * FROM system_config;`
- Condition d'accès : compte administrateur (root) fourni par ACME pour l'audit — pas un accès invité.
- Risque : le mot de passe d'un compte de service (sauvegardes) est lisible ; réutilisé ailleurs, il donnerait accès à d'autres systèmes. La table `salaries` contient aussi salaires et IBAN (données RH confidentielles).
- Ce que la preuve ne démontre pas : je n'ai pas testé ce mot de passe sur un autre service ; je n'ai pas prouvé qu'un utilisateur non-root peut lire cette table.
- Protection proposée et vérification : retirer le secret de la base (le garder uniquement dans le gestionnaire de mots de passe), le changer car il a fuité, appliquer le moindre privilège sur `system_config`. Vérifier en relisant la table avec un compte applicatif ordinaire : il ne doit rien voir.

## Constat 2 — Partage SMB public lisible en invité

- Observation et preuve : `smbclient //172.22.0.13/public -U '%' -N -c 'ls; get policy.txt -'` → policy.txt lisible anonymement, révélant le compte de service `adminservice` et le contact NOC. Le partage `staff` refuse l'invité (NT_STATUS_ACCESS_DENIED) et n'est lisible qu'avec le compte fourni `jdoe`.
- Condition d'accès : invité (anonyme) pour `public` ; compte nommé pour `staff`.
- Risque : un document public interne divulgue un nom de compte de service et des contacts, utiles pour préparer une attaque (phishing, devinette d'identifiants).
- Ce que la preuve ne démontre pas : l'accès à `public` n'est pas un défaut en soi ; le problème est le contenu publié. `staff` est correctement protégé.
- Protection proposée et vérification : retirer les infos internes du partage public, garder l'accès invité seulement pour des documents réellement publics. Vérifier qu'en invité, policy.txt ne contient plus de compte ni de contact interne.

### 2c — Profil SNMP (172.22.0.14)
- Commande : `snmpwalk -v2c -c public 172.22.0.14 1.3.6.1.2.1.1`
- Modèle : Cisco IOS ENUM-2901, version 15.7(3)M3 (2018) | Nom : enum-edge-router-01 | Contact : noc@enum.lab | Emplacement : HQ Datacenter – Rack 12 – Edge Rack
- Condition d'accès : community `public` (secret partagé trivial), lecture seule.
- Risque : version d'IOS identifiable → recherche de CVE ; emplacement physique ; domaine e-mail pour phishing.
- Protection : changer la community pour une valeur non devinable ou passer à SNMPv3 (authentifié + chiffré), restreindre SNMP aux IP d'administration. Vérifier que `snmpwalk -c public` ne répond plus.

### 2d — Trace réseau (PCAP)
- Fichier : ~/tp2-traces/reseau.pcapng
- Community en clair : `tshark -r reseau.pcapng -Y snmp -T fields -e ip.src -e ip.dst -e snmp.community` → `public` visible sur tous les paquets SNMP.
- Paquet de scan : `tshark -r reseau.pcapng -Y 'tcp.flags.syn==1' ...` → SYN (0x0002) de Kali vers 445, SYN-ACK (0x0012) en retour = port ouvert.
- Ce que ça montre : un observateur réseau lit la community et voit le scan, sans accès au terminal.
- Ce que ça ne prouve pas : qu'un IDS a déclenché une alerte ; un secret plus long ne corrigerait pas l'absence de chiffrement (il faut SNMPv3).

## Mission 3 — CVE Apache 2.4.49 (CVE-2021-41773)

- Preuve : bannière `Apache/2.4.49` (curl -I) ; requête ordinaire /etc/passwd → 404 ; requête path traversal `--path-as-is '.../icons/.%2e/.%2e/.%2e/.%2e/etc/passwd'` → contenu de /etc/passwd affiché.
- Impact réellement obtenu : lecture arbitraire de fichiers hors de la racine web (divulgation de fichiers). PAS de shell, PAS de mots de passe en clair (/etc/passwd ne contient que des comptes, les hash sont ailleurs).
- Condition : version vulnérable 2.4.49 ET configuration permissive (répertoires non protégés par `Require all denied`).
- Correction recommandée : passer à une version maintenue et corrigée (2.4.51+ ; 2.4.50 corrigeait de façon incomplète), et appliquer `Require all denied` sur la racine du système. Vérifier que la même requête renvoie désormais 403/404.
- Ce que ça ne prouve pas : la lecture d'un fichier n'est pas un contrôle du système (pas de shell).

## Synthèse

À corriger en premier : le mot de passe du compte de service `adminservice` stocké en clair dans la table MySQL `system_config` (Constat 1). Un secret réutilisable est le plus dangereux, car il peut ouvrir d'autres services ; il faut le retirer de la base et le changer. Vérification sans casser l'usage : relire `system_config` avec un compte applicatif ordinaire (plus aucun secret visible) et confirmer que les sauvegardes nocturnes tournent toujours avec le mot de passe désormais gardé uniquement dans le gestionnaire de l'équipe.

## Traces conservées

- Sorties Nmap : ~/tp2-traces/scan-dmz.txt, scan-lan.txt, scan-redis.txt (copiées dans tp2/traces/ du dépôt). Host discovery (-sn), scans -sV des deux segments, scan Redis ciblé -p6379, scan UDP SNMP -p161, scripts NSE (-sC, redis-info).
- PCAP et paquet commenté : ~/tp2-traces/reseau.pcapng. Paquet SNMP montrant `community = public` en clair (filtre `snmp`) ; paquet de scan SYN vers le port 445 (filtre `tcp.flags.syn==1`) : SYN 0x0002 de Kali, SYN-ACK 0x0012 en retour = port ouvert.
- Preuve pour Moodle : capture de la lecture de /etc/passwd via la CVE-2021-41773. Commande : `curl -sS --path-as-is 'http://127.0.0.1:8080/icons/.%2e/.%2e/.%2e/.%2e/etc/passwd'`. Phrase : « Apache 2.4.49 mal configuré permet de lire un fichier hors de la racine web, mais pas d'obtenir un shell. »
<img width="711" height="356" alt="Capture d&#39;écran 2026-12-12 190225" src="https://github.com/user-attachments/assets/fd3d5739-f40f-4011-a4f7-977fc31bef13" />
