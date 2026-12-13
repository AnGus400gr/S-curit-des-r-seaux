# TP5 — Sécurité web : contrôle d'accès et authentification

**Nom / identifiant :** Dubois, Augustin — matricule : `<TON_MATRICULE>`
**Date :** 2026-12-13
**Cible :** OWASP Juice Shop (mode CTF), instance locale `http://127.0.0.1:3001`, VM Kali.
**Outils :** Burp Suite, DevTools navigateur, ffuf.
**Thèmes OWASP 2025 :** A01 Broken Access Control, A07 Authentication Failures, A06 Insecure Design.

---

## Mission 1 — Regarder le panier d'un autre client (IDOR)

- **Mécanisme :** l'identifiant de panier `bid` est stocké côté client (Session Storage). En le remplaçant par un autre numéro, on accède au panier d'un autre utilisateur.
- **Faille :** le serveur sert le panier dont l'ID est demandé sans vérifier qu'il appartient à l'utilisateur connecté → IDOR (Insecure Direct Object Reference), A01.
- **Preuve :** `captures/mission1/` — valeur `bid` modifiée + panier d'un autre client + flag code.
- **Défense :** à chaque requête, le serveur doit vérifier que l'objet demandé appartient à l'utilisateur authentifié. Un identifiant venu du client ne prouve rien.
- **À retenir :** authentification (prouver qui on est) ≠ autorisation (ce qu'on a le droit de faire). Ici l'auth marche, l'autorisation n'est pas vérifiée.

---

## Mission 2 — Se connecter en administrateur (brute force)

- **Mécanisme :** l'email admin (`admin@juice-sh.op`) est connu (avis produits + domaine de la boutique). L'application ne limite pas les tentatives → brute force avec ffuf sur `/rest/user/login`, wordlist rockyou.
- **Faille :** mot de passe faible + absence de rate limiting (A07 Authentication Failures).
- **Preuve :** `captures/mission2/` — ffuf renvoyant 200 sur le bon mot de passe + connexion admin réussie.
- **Défense :** politique de mot de passe forte, rate limiting (limiter/ralentir les tentatives), MFA, pas de compte par défaut. Stockage haché, lent et salé (bcrypt/argon2).

---

## Mission 2b — Rester admin avec son propre compte (mass assignment)

- **Mécanisme :** à l'inscription (`POST /api/Users`), on ajoute dans le JSON le champ `"role":"admin"`, recopié tel quel par le serveur.
- **Faille :** mass assignment — le serveur recopie en bloc les champs du client, dont un champ sensible (`role`).
- **Preuve :** `captures/mission2/` (ou mission2b) — requête d'inscription modifiée + compte créé avec droits admin.
- **Défense :** liste blanche des champs acceptés à l'inscription ; `role` fixé côté serveur, jamais depuis la requête. ATT&CK : T1136 Create Account (Persistence).

---

## Mission 3 — Passer une commande qui vous enrichit (logique métier)

- **Mécanisme :** on intercepte `POST /api/BasketItems` et on met une quantité négative (ex. -100). L'UI l'interdit, mais l'API l'accepte → total de commande négatif.
- **Faille :** défaut de logique métier (A06 Insecure Design) : aucune validation de la règle métier côté serveur.
- **Preuve :** `captures/mission3/` — requête avec quantité négative + commande à total négatif + flag code.
- **Défense :** valider la règle métier côté serveur (quantité > 0, total >= 0). Ne jamais faire confiance à une quantité/un montant venus du client. Défaut de conception, pas d'échappement.

---

## Fil rouge

Les attaques du jour ont la même racine : l'application a fait confiance à une valeur fournie par le client (un identifiant, un champ, une quantité, un jeton) au lieu de la vérifier. Le contrôle d'accès se décide **côté serveur**, en refusant par défaut (deny by default), et en revérifiant à chaque requête.

| Attaque | Ce qui l'a permise | Défense (côté dev) |
|---|---|---|
| Voir le panier d'un autre (IDOR) | un identifiant client suffit à accéder à l'objet | vérifier côté serveur que l'objet appartient à l'utilisateur |
| Connexion admin (mot de passe faible) | mot de passe faible + pas de rate limiting | politique MDP, rate limiting, MFA, pas de compte par défaut |
| Compte admin fabriqué (mass assignment) | le serveur recopie le champ `role` du client | liste blanche des champs, `role` fixé côté serveur |
| Commande truquée (logique métier) | quantité négative acceptée | valider la règle métier côté serveur |
