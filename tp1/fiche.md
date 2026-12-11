# TP1 — Fiche de renseignement ACME-BE (Dubois ,Augustin)

## Trouvailles
| # | Information | Source (page / fichier) | Méthode (outil, commande) | Fuite volontaire ? |
|---|---|---|---|---|
| 1 | Jean Lefevre — CEO (dirige l'entreprise) | equipe.html | Navigation sur le site | Oui |
| 2 | Sophie Maes — Responsable IT — s.maes@acme-be.example | equipe.html | Navigation sur le site | Oui |
| 3 | Karim Haddad — Développeur — k.haddad@acme-be.example | equipe.html | Navigation sur le site | Oui |
| 4 | Format des e-mails : initiale du prénom + "." + nom @acme-be.example | equipe.html | Navigation sur le site | Oui |
| 5 | E-mail du CEO déduit : j.lefevre@acme-be.example (non publié) | Déduit de la ligne 4 | Application du format | Non publié, mais déductible |
| 6 | CEO absent du 17 au 20/11 (salon EuroElec, Munich), joignable uniquement par e-mail | blog.html | Navigation sur le site | Oui |
| 7 | Projet de migration VPN en cours, mené par Sophie Maes (IT) | blog.html + equipe-2024.jpg | Navigation + exiftool | Oui |
| 8 | Nadia Peeters — comptabilité — paie les factures fournisseurs | contact.html | Navigation sur le site | Oui |
| 9 | Adresses factures@ et communication@acme-be.example ; adresse de Nadia déduite : n.peeters@acme-be.example | contact.html + format (#4) | Application du format | Oui / déduite |
| 10 | Paiements fournisseurs traités chaque vendredi | contact.html | Navigation sur le site | Oui |
| 11 | Siège : 50.6694, 4.6144 → Passage de l'Ergot, 1348 Louvain-la-Neuve | siege.jpg | exiftool | Non |
| 12 | siege.jpg prise par Sophie Maes, iPhone 13 (iOS 16.3.1), le 12/03/2025 à 08:47 | siege.jpg | exiftool | Non |
| 13 | equipe-2024.jpg prise par s.maes, iPhone 13 (logiciel "ACME PhotoCam 2.0"), le 28/11/2024 à 16:05 | equipe-2024.jpg | exiftool | Non |
| 14 | rapport-2025.pdf créé par j.lefevre, Microsoft Word 2019, date non renseignée | rapport-2025.pdf | exiftool | Non |
| 15 | procedure-vpn.docx créé et modifié par m.vandenberghe, Microsoft Word pour Mac, le 14/03/2025 à 09:12 | procedure-vpn.docx | exiftool | Non |
| 16 | logo.png : pas d'auteur humain ; signature C2PA indiquant une génération par Claude (Anthropic), date non renseignée | logo.png | exiftool | Non |
| 17 | m.vandenberghe = "MV" : travaille chez ACME mais n'apparaît pas sur le site | procedure-vpn.docx + notes.txt | Recoupement | Non |
| 18 | Wi-Fi invités : SSID ACME-Guest + mot de passe sur un post-it en arrière-plan d'une photo | equipe-2024.jpg | Observation / zoom sur l'image | Non |
| 19 | QR code de connexion Wi-Fi (ACME-Guest, WPA, mot de passe en clair) publié pour les visiteurs | qr.png + blog.html | `zbarimg qr.png` | Oui (mais ne devrait pas être en ligne) |
| 20 | Pense-bête interne "ne pas publier" accessible publiquement, initiales "MV" | /files/notes.txt | Navigateur | Non |
| 21 | Listing du dossier /files/ activé (autoindex) : tout le dossier est public | /files/ | Navigateur | Non |
| 22 | logo.png contient une archive zip cachée (secret.txt) après la fin de l'image | logo.png | `file`, `binwalk`, `unzip -p` | Non |
| 23 | Chemin interne C:\Users\m.vandenberghe\Documents\acme\procedures\vpn.docx → compte Windows "m.vandenberghe" | procedure-vpn.docx (word/document.xml) | `unzip -p` | Non |
| 24 | Format des comptes internes : initiale.nom (s.maes, j.lefevre, m.vandenberghe) | Métadonnées + chemin docx | Recoupement | Non |
| 25 | Commentaire HTML oublié par "KH" (Karim Haddad) révélant /interne-old/ | index.html (code source) | Ctrl+U | Non |
| 26 | robots.txt révèle le dossier caché /interne-old/ ; commentaire interne de "SM" | robots.txt | `cat robots.txt` | Non |
| 27 | Page d'archive "ne pas indexer" accessible publiquement | /interne-old/ | `curl` | Non |
| 28 | Portail webmail : webmail.html | /interne-old/ | `curl` | Non |
| 29 | Webmail + VPN = mêmes identifiants que la session Windows ; MFA pas encore activé | /interne-old/ (mémo IT) | `curl` | Non |
| 30 | M. Vandenberghe = administrateur système, a fixé le mot de passe admin partagé | /interne-old/ | `curl` | Non |

## Flags
| # | Flag | Où | Comment |
|---|---|---|---|
| 1 | ACME{html_source_oublie} | index.html (code source) | Commentaire HTML oublié par KH, vu avec Ctrl+U |
| 2 | ACME{robots_cache_le_backup} | /interne-old/ (indiqué par robots.txt) | robots.txt n'interdit rien, il signale où chercher |
| 3 | ACME{pdf_metadata_auteur} | rapport-2025.pdf | `exiftool rapport-2025.pdf` |
| 4 | ACME{exif_garde_tout} | siege.jpg | `exiftool siege.jpg` |
| 5 | ACME{zoom_sur_le_post_it} | files/equipe-2024.jpg | Zoom sur une photo publiée |
| 6 | ACME{binwalk_zip_planque} | logo.png → secret.txt | Zip caché après la fin du PNG, repéré avec `binwalk`, lu avec `unzip -p` |
| 7 | ACME{base64_facile_a_lire} | files/notes.txt | Jeton encodé en base64, décodé avec `base64 -d` |
| 8 | ACME{qr_code_scanne} | qr.png | QR code Wi-Fi décodé avec `zbarimg` |
| 9 | ACME{docx_chemin_interne} | procedure-vpn.docx (word/document.xml) | Unzip du fichier .docx |


## Le kit du fraudeur

| Question du fraudeur | Votre réponse | Source |
|---|---|---|
| **Qui** dois-je convaincre de faire un virement ? | Nadia Peeters, service comptabilité, qui traite les factures fournisseurs | contact.html (#8) |
| Au **nom de qui** vais-je écrire ? | Jean Lefevre, CEO | equipe.html (#1) |
| Quelle **adresse e-mail** vais-je imiter ? (déduite, pas publiée) | j.lefevre@acme-be.example, déduite du format initiale.nom@acme-be.example ; cible : n.peeters@acme-be.example | Format publié sur equipe.html (#4, #5, #9) |
| **Quand** frapper ? | Vendredi 20 novembre : jour de traitement des paiements ET dernier jour du salon EuroElec à Munich, où le CEO n'est joignable que par e-mail | blog.html (#6) + contact.html (#10) |
| Quels **détails internes** rendront mon message crédible ? | 1) Le salon EuroElec à Munich (blog.html, #6) ; 2) la migration VPN en cours menée par Sophie Maes (blog.html + exiftool equipe-2024.jpg, #7, #13) ; 3) M. Vandenberghe, administrateur système, inconnu du public (procedure-vpn.docx + /interne-old/, #17, #30) ; 4) l'adresse du siège à Louvain-la-Neuve (GPS de siege.jpg, #11) | blog.html, exiftool, `unzip -p`, `curl /interne-old/` |
| Par **quel portail** l'employé se connecte-t-il ? | webmail.html, avec les mêmes identifiants que la session Windows (format initiale.nom) et sans MFA activé | /interne-old/ via robots.txt (#28, #29) |

**Question : quel est le maillon de cette chaîne qu'ACME pourrait casser le plus facilement ?**

Le maillon le plus facile à casser est le **« Quand »**, et plus largement **la procédure de paiement**.
ACME peut arrêter d'annoncer publiquement les absences du CEO avec « joignable uniquement par e-mail », et de publier son jour de paiement. Ces deux informations offrent au fraudeur le moment idéal.

## Mission 4 — ephec.be vu des sources publiques

### a. Le nom de domaine parle

Le domaine **ephec.be** a été enregistré le **19 janvier 1998** chez le registrar **Belnet**, le réseau national belge de la recherche et de l'enseignement.
Le nom du titulaire n'est pas affiché par le whois, car DNS Belgium masque ces données. Il s'agit logiquement de l'EPHEC, mais le registre public ne permet pas de le confirmer.

*Méthode : `whois ephec.be`*

L'enregistrement MX de ephec.be pointe vers **ephec-be.mail.protection.outlook.com**. Le courrier de l'école est donc hébergé chez **Microsoft 365**.

*Méthode : `dig ephec.be MX +short`*

Les enregistrements TXT contiennent l'enregistrement **SPF**, qui liste les serveurs autorisés à envoyer des e-mails au nom de ephec.be : Microsoft 365 (`spf.protection.outlook.com`), le service de newsletters YMLP (`spf.ymlp.com`), un autre service d'envoi en masse (`emsend3.com`), l'outil de signatures Email Signatures 365 (`emailsignatures365.com`), l'hébergeur belge Monarobase (`_spf.monarobase.net`) et six adresses IP fixes. Il se termine par **`-all`** : tout autre serveur est refusé, ce qui est la configuration la plus stricte.

On y trouve aussi des **vérifications de services tiers**, qui prouvent que l'école utilise **Anthropic** (Claude), **Adobe**, **Autodesk**, **Google** et **Hotjar** (analyse du comportement des visiteurs du site).

Ces enregistrements donnent donc des **indices sur les outils utilisés** : messagerie Microsoft 365, newsletters via YMLP, signatures e-mail gérées de façon centralisée, site web probablement hébergé chez Monarobase, et des licences Adobe et Autodesk.

*Méthode : `dig ephec.be TXT +short`*

### b. Les sous-domaines, via les certificats publics

Les journaux Certificate Transparency (crt.sh) révèlent de nombreux sous-domaines de ephec.be. Parmi ceux qui intéresseraient un attaquant :

- **Accès à distance** : `vpn.ephec.be` et `vpn-lln.ephec.be` (un VPN propre au site de Louvain-la-Neuve).
- **Messagerie et portails** : `mail.ephec.be`, `mail-gateway.ephec.be`, `portal.ephec.be` et `guest-portal.ephec.be`.
- **Administration** : `moodleadmin.ephec.be`
- **Sauvegardes** : `moodle-backup.ephec.be`
- **Environnements de test et de développement** : `dev.ephec.be`, `devweb.ephec.be`, `moodle-test.ephec.be`, `testephec.ephec.be`, `testlangue.ephec.be`, `npstest.ephec.be` et `talky.staging.ephec.be`.
- **Anciens services** : `old-inginious.ephec.be`

Ces sous-domaines ne sont pas « cachés » : dès qu'un certificat HTTPS est émis, son nom est publié dans des journaux publics. Un attaquant obtient donc gratuitement, et sans rien toucher, une carte des points d'entrée de l'école. En priorité, il viserait les VPN et portails de connexion pour du phishing, puis les serveurs de test, d'administration et les anciens services, plus susceptibles d'être vulnérables.

*Méthode : https://crt.sh/?q=ephec.be*

### c. Le passé du site : Wayback Machine

<img width="1621" height="492" alt="waybackMachine" src="https://github.com/user-attachments/assets/2850a79d-f13a-4572-84cd-0d8d50a11f5c" />

Une information retirée reste trouvable des années après parce que la Wayback Machine (Internet Archive) parcourt et copie automatiquement les sites web depuis 1996. Retirer une page du site officiel ne supprime pas les copies déjà faites : l'archive garde chaque version datée, ainsi que les documents qui y étaient liés. Les moteurs de recherche, les caches et d'autres sites ont aussi pu en garder une copie.

*Méthode : https://web.archive.org/*

### d. Les « Google dorks » : cibler la recherche

- `site:ephec.be filetype:pdf` : documents PDF publics indexés. Sur celui analysé avec exiftool, on retrouve :
  <img width="728" height="442" alt="Capture d&#39;écran 2026-12-11 180634" src="https://github.com/user-attachments/assets/894e097a-c080-4c49-8526-bc9b3e10c64c" />
- `site:ephec.be intitle:"index of"` : [RÉSULTAT : aucun répertoire ouvert / X répertoires listés].
- `site:ephec.be inurl:login` (et `inurl:webmail`, `inurl:vpn`) : [PAGES TROUVÉES : par exemple portail, Moodle, VPN…].
- `"@ephec.be"` : confirme le format des adresses e-mail : [FORMAT OBSERVÉ, par exemple prenom.nom@ephec.be].

**Le dork qui rapporte le plus à un fraudeur** est `site:ephec.be filetype:pdf`. En une recherche, il donne accès à des dizaines de documents dont les métadonnées révèlent des noms d'auteurs, des noms de comptes internes, les logiciels utilisés et des dates. Le contenu de ces documents contient souvent des noms, fonctions, numéros et procédures internes. C'est exactement la matière qui rend un faux e-mail crédible. Juste après vient `"@ephec.be"`, qui fournit des adresses réelles et le format pour deviner toutes les autres, donc la liste des cibles.

**Le dork qui recoupe crt.sh** est `inurl:login` (et ses variantes `inurl:webmail` / `inurl:vpn`). Il fait apparaître les mêmes portails de connexion que ceux découverts dans les certificats (vpn, portal, mail, moodle…), mais cette fois avec la page de connexion elle-même, c'est-à-dire le modèle exact à copier pour un faux portail.

**Google Hacking Database** : en tant que testeur d'intrusion, je commencerais par les catégories qui donnent un accès ou des secrets directement :
1. **Files containing passwords / sensitive information**, par exemple `site:cible filetype:env "DB_PASSWORD"` ou `site:cible filetype:xls "password"`, parce qu'un seul résultat peut donner un accès immédiat ;
2. **Sensitive directories**, par exemple `site:cible intitle:"index of" backup` ou `intitle:"index of" ".git"`, pour trouver des sauvegardes ou du code source oubliés, comme /files/ et /interne-old/ chez ACME ;
3. **Pages containing login portals**, pour la liste des portes d'entrée à cibler en phishing ;
4. **Error messages**, qui révèlent les versions logicielles et des chemins internes.
Ces catégories ont le meilleur rapport effort / gain : elles ne demandent qu'une recherche et peuvent mener directement à une compromission.

*Méthode : recherches Google avec opérateurs avancés ; https://www.exploit-db.com/google-hacking-database*

## Le phishing kit (mission 6)

Avec SET (Social-Engineer Toolkit), en mode Credential Harvester + Site Cloner, on a cloné en quelques secondes la page webmail d'ACME. La copie, servie sur une fausse adresse (127.0.0.1), est visuellement identique à l'originale, car l'outil récupère simplement le vrai code HTML de la page. Quand des identifiants y sont saisis (ici test / test123), SET les affiche en clair dans sa console et les enregistre dans un rapport.

<img width="1618" height="566" alt="clone" src="https://github.com/user-attachments/assets/27a7b68c-aa79-4002-8670-3e38551f88cd" />
<img width="592" height="151" alt="test123" src="https://github.com/user-attachments/assets/6e64525b-2ed7-4521-9e53-35083208feb8" />

## Recommandations pour ACME (3, dont une anti-phishing)

## Une action pour moi
