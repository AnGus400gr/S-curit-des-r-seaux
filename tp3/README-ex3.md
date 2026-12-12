# Exercice 3 — SYN flood (SEED TCP Attacks)

## Fait
- Labo TCP : victime 10.9.0.5 (serveur Telnet), utilisateurs 10.9.0.6 / 10.9.0.7, attaquant (network_mode host).
- Vérifié : SYN cookies désactivés sur la victime (net.ipv4.tcp_syncookies = 0).
- Task 1.1 : script Python/Scapy envoyant des SYN vers 10.9.0.5:23 avec IP sources aléatoires. Trop lent (file plafonnait à ~25, connexion légitime encore possible).
- Démonstration effective avec hping3 (-S -p 23 --flood --rand-source), l'image n'ayant pas de compilateur pour la version C.

## Observé
- Avant : SYN_RECV = 0, telnet depuis un utilisateur → Connected.
- Pendant le flood : SYN_RECV saturé à 97 (taille de la file), telnet légitime bloqué puis timeout.
- Après arrêt du flood : SYN_RECV retombe à 0, telnet → Connected de nouveau.

## Compris
- TCP réserve des ressources dès le SYN (connexion à moitié ouverte, SYN_RECV) en attendant le 3e paquet du handshake qui ne vient jamais. La file se remplit et les connexions légitimes sont refusées.
- Le labo désactive les SYN cookies exprès : avec eux, le serveur ne réserve rien tant que le handshake n'est pas complété (il encode l'état dans le numéro de séquence), donc la file ne peut pas être saturée.
- Scapy pur est trop lent pour un flood réaliste : d'où les versions C / hping3.
- Défense : activer les SYN cookies (sysctl net.ipv4.tcp_syncookies=1), limiter le débit (rate limiting), filtrage anti-spoofing. CIA : disponibilité.
- ATT&CK : T1499.001 OS Exhaustion Flood (tactique Impact).
