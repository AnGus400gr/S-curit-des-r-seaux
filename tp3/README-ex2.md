# Exercice 2 — DNS cache poisoning (SEED Local DNS)

## Fait
- Labo DNS : serveur DNS local 10.9.0.53, victime user 10.9.0.5, attaquant (network_mode host).
- Script fourni dns_sniff_spoof.py : écoute les requêtes DNS (udp port 53) et répond plus vite avec une fausse réponse pour www.example.net → 10.0.2.5, + faux NS pour toute la zone example.net (ns1/ns2 → 1.2.3.4 / 5.6.7.8). TTL annoncé : 259200 s (3 jours).

## Observé
- Avec le script actif : `dig www.example.net` depuis la victime renvoie 10.0.2.5 (ANSWER), avec les faux NS en AUTHORITY/ADDITIONAL. SERVER = 10.9.0.53.
- Script arrêté : la résolution de example.net échoue (timeout), le serveur restant orienté vers les faux NS injoignables.
- BIND 9.16 sert la réponse spoofée mais ne la met pas en cache durablement (glue hors zone rejetée) : l'attaque est efficace par requête (sniff-and-spoof) tant que l'attaquant est présent.

## Compris
- DNS (UDP, sans authentification) croit la première réponse qui arrive avec le bon ID de transaction et le bon port : l'attaquant sur le réseau gagne la course.
- Un faux enregistrement NS détourne toute une zone, pas juste un nom ; le TTL fixe combien de temps la victime reste trompée (ici 3 jours si le cache l'acceptait).
- Défense : DNSSEC (signatures qui rendent une fausse réponse détectable), résolveur avec randomisation du port source + ID, et segmenter/filtrer pour empêcher l'attaquant d'être sur le chemin. CIA : intégrité (fausse résolution) et disponibilité (service cassé).
- ATT&CK : T1557 Adversary-in-the-Middle.
