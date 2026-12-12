# TP4 — Sécurité web : quand une donnée devient une instruction

**Nom / identifiant :** Dubois, Augustin — matricule : `HE202570`
**Date :** 2026-12-12
**Cible :** OWASP Juice Shop (v20.3.0), instance locale `http://127.0.0.1:3001`, dans la VM Kali.
**Outils :** Burp Suite (Proxy + Repeater), sqlmap.

---

## Mission 1 — Se connecter en admin sans mot de passe (SQL injection)

### Mécanisme
Le formulaire de connexion construit sa requête SQL en collant directement l'email saisi :

```sql
SELECT * FROM Users WHERE email = '<email>' AND password = '<hash>' AND deletedAt IS NULL
```

En injectant dans le champ **email** la valeur `' OR 1=1--`, la requête devient :

```sql
SELECT * FROM Users WHERE email = '' OR 1=1--' AND password = '...'
```

- `OR 1=1` est une condition **toujours vraie** ;
- `--` **commente** tout le reste, dont la vérification du mot de passe.

La base renvoie tous les utilisateurs et l'application connecte le premier : **admin@juice-sh.op**.

### Preuve
- Requête : `POST /rest/user/login`, corps JSON `{"email":"' OR 1=1--","password":"test"}` (modifiée dans Burp Repeater).
- Réponse : `HTTP/1.1 200 OK` avec un token d'authentification pour `admin@juice-sh.op`.
- Capture : voir [captures](captures/mission1).

### Défense
Requête **paramétrée** (prepared statement) : la saisie est transmise séparément du code SQL, donc elle ne peut plus en changer le sens (`' OR 1=1--` serait traité comme un email littéral, introuvable). En appui : compte de base de données aux **droits minimaux**. Échapper les caractères à la main ne suffit pas.

---

## Mission 2 — Lire plus que ce que la boutique affiche (SQL injection UNION)

### Mécanisme
La recherche de produits colle aussi le texte saisi dans une requête SQL :

```sql
SELECT * FROM Products WHERE ((name LIKE '%<q>%' OR description LIKE '%<q>%') AND deletedAt IS NULL) ORDER BY name
```

Démarche :
1. **Erreur contrôlée** — `q=apple'` provoque une erreur `SQLITE_ERROR` qui dévoile la requête exacte (confirme l'injection et la structure à double parenthèse `((...))`).
2. **Nombre de colonnes** — `q=qwert')) ORDER BY 50--` renvoie une erreur indiquant la limite : **10 colonnes**.
3. **UNION** — on greffe les données de la table Users dans les résultats :

```
qwert')) UNION SELECT id,email,password,'4','5','6','7','8','9','10' FROM Users--
```

- `qwert'` ferme la chaîne du `LIKE`, `))` ferme les deux parenthèses ;
- `UNION SELECT ... FROM Users` ajoute les lignes de Users (email en 2ᵉ colonne, mot de passe en 3ᵉ) ;
- `--` commente la fin de la requête d'origine.

Résultat : les **emails** (champ `name`) et les **mots de passe hachés en MD5** (champ `description`) de tous les comptes remontent dans les résultats de recherche.

### Comparaison avec sqlmap
```bash
sqlmap -u "http://127.0.0.1:3001/rest/products/search?q=apple*" --batch --dbms=sqlite \
  --level=5 --risk=3 --prefix="')) " --suffix="-- -" --union-cols=10 --technique=U -T Users --dump
```
sqlmap confirme : **injection UNION**, **SQLite**, **10 colonnes** — identique au raisonnement manuel. Avec les réglages par défaut il ne trouvait rien : il a fallu lui fournir le breakout (`'))`) et marquer le point d'injection (`*`). **sqlmap amplifie une hypothèse, il ne la devine pas.**

### Preuve
- Requête : `GET /rest/products/search?q=...` avec le payload UNION (Burp Repeater), réponse `200` contenant emails + hash MD5.
- Capture : voir [captures](captures/mission2).

### Défenses
1. **Requête paramétrée** (corrige la faille).
2. **Messages d'erreur avares** (limite l'impact) : une application qui affiche ses erreurs SQL en clair indique à l'attaquant la structure et le nombre de colonnes.

---

## Fil rouge

Dans les deux missions, la même cause : **une donnée envoyée par l'utilisateur est traitée comme du code par le serveur** (famille **A05 Injection**, OWASP Top 10 2025). La même parade de base : ne jamais mélanger la saisie au code de la requête (requête paramétrée), et limiter droits et fuites d'information pour réduire l'impact.

| Attaque | Ce qui l'a permise | Défense (côté dev) |
|---|---|---|
| SQL injection (login) | saisie mélangée au code de la requête | requête paramétrée + compte BDD aux droits minimaux |
| SQL injection (UNION) | saisie mélangée au code + erreurs SQL affichées | requête paramétrée + messages d'erreur avares |

---

## Traces / captures

- `captures/m1-login-sqli.png` — requête Burp modifiée + réponse 200 (admin).
- `captures/m2-union-sqli.png` — requête UNION + réponse (emails + hash).
- `captures/m2-sqlmap.png` — conclusion sqlmap (UNION, SQLite, 10 colonnes).
