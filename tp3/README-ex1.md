# Exercice 1 — ARP cache poisoning + MITM

## Fait
- Relevé IP/MAC des 3 hôtes (A victime 10.9.0.5, B 10.9.0.6, M attaquant 10.9.0.105).
- Task 1A : requête ARP forgée depuis M (Scapy, op=1) → cache de A : 10.9.0.6 passe de la vraie MAC de B à celle de M.
- Task 2 : empoisonnement continu de A ET B + ip_forward=1 sur M → MITM sur la session Telnet A→B. Capture tcpdump → Follow TCP Stream dans Wireshark : login seed / mot de passe dees lisibles en clair.

## Observé
- Cache ARP avant : 10.9.0.6 → 92:24:f6:d2:5f:ac (B). Après : 10.9.0.6 → 82:04:84:cc:eb:23 (M).
- Telnet transmet identifiant et mot de passe en clair.

## Compris
- ARP n'a aucune authentification : toute machine peut affirmer « cette IP = ma MAC » et la victime le croit. C'est pourquoi ARP se laisse tromper.
- Position de l'attaquant : « au milieu » (MITM) après avoir empoisonné les deux sens.
- Défense : ARP statique pour les hôtes critiques, détection (arpwatch, Dynamic ARP Inspection sur le switch), et surtout chiffrement applicatif (SSH au lieu de Telnet) qui rend la capture inutile même si le MITM réussit.
- CIA menacée : confidentialité (lecture) et intégrité (l'attaquant peut modifier le trafic).
- ATT&CK : T1557.002 (ARP poisoning), T1040 (sniffing).
