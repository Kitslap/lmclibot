[English](README.md) · **Français**

# LMClibot

<video src='https://github.com/user-attachments/assets/325b3f7b-4e2f-4f07-a3dd-359c9ff0afdb' width=100%/>></video>

**Ton agent IA de bureau, qui pilote Claude Code, GitHub Copilot CLI, Codex CLI, Antigravity CLI ou Mistral Vibe pour toi.**

LMClibot est un assistant IA en forme de petite goutte de verre qui flotte au-dessus de ton bureau Windows. Tu lui confies une tâche dans
sa bulle : il la fait exécuter par l'agent en ligne de commande que tu utilises déjà, te montre la
réponse au fil de l'eau, et t'arrête quand une commande mérite ton
avis avant de s'exécuter. Toute la puissance de l'agent, sans le terminal.

> Ce dépôt ne contient que les **versions compilées** (onglet *Releases*). LMClibot est gratuit,
> mais son code source n'est pas publié.

## Ce que LMClibot permet de faire

- **Parler à ton agent depuis une bulle.** Réponse en direct, outils utilisés visibles, captures
  d'écran et fichiers à joindre, file de messages pendant que l'agent travaille, bouton Stop.
- **Garder plusieurs sessions.** Le sélecteur de sessions liste tes conversations, les retrouve par
  recherche, les reprend là où tu les avais laissées et te laisse les renommer avec le crayon. Une roue
  crantée ouvre Réglages, l'explorateur de configurations, Équipe mixte et À propos. Chaque robot a sa
  couleur ; « Nouvel orchestrateur » ouvre un robot de plus pour mener deux chantiers en parallèle.
- **Mode agent.** Une tâche longue est découpée en secteurs confiés à des sous-agents (l'assistant
  pond chacun sous la forme d'une bulle de verre à sa couleur, avec le logo de son moteur), puis relue avant de t'être rendue. L'agent principal,
  l'Orchestrateur, s'installe avec un profil au choix : « Vibe coding » (un exécutant et un relecteur)
  ou « Vibe coding avancé » (plus un documentaliste et des spécialistes sécurité, design, architecture
  et infrastructure), dans la langue de l'installation.
- **Équipe mixte.** Un orchestrateur sur un moteur peut confier des sous-agents à un autre (un worker
  sur Codex, un reviewer sur Claude…), chacun avec un moteur de secours. Les sous-agents délégués
  s'affichent dans l'essaim comme les autres. Désactivée par défaut, réglée dans la fenêtre Équipe mixte.
- **Choisir ce que l'agent voit.** Menus des sous-agents, des serveurs MCP, des skills et du modèle,
  directement dans la bulle. Chaque case décochée est une vraie restriction pour l'agent.
- **Mode auto, avec garde-fou.** L'agent enchaîne sans te demander, mais les commandes dangereuses
  (suppressions récursives, `git push --force`, `git reset --hard`, formatage d'un disque, `DROP
  TABLE`…) sont bloquées et te sont soumises. Les gestes qui t'engagent, comme activer le mode auto, changer de
  session ou quitter pendant qu'un tour tourne, ou installer une mise à jour en plein tour, te demandent
  d'abord de faire glisser un curseur jusqu'au bout.
- **Mode présentation.** L'agent répond en slides HTML dans un gabarit de verre, ouvertes dans une
  visionneuse. La dernière slide, « Générer une réponse », copie un texte à coller dans la session. Avec
  Copilot, Codex, Antigravity et Vibe, qui sont en lecture seule en mode supervisé, l'activer demande aussi
  le mode auto.
- **Un style verre liquide, en thème clair, sombre ou celui de Windows**, choisi à l'installation et
  modifiable dans Réglages.
- **Interface en français ou en anglais**, par défaut celle de Windows, modifiable
  dans Réglages. Tout ce que LMClibot affiche ou envoie à l'agent suit ce choix.

## Cinq moteurs

LMClibot n'a aucune intelligence propre et ne demande aucune clé d'API : il pilote un agent déjà
installé et connecté sur ton poste. Au premier lancement, il vérifie le socle (Node.js/npm, uv,
Git Bash), détecte les cinq moteurs et propose d'installer et de connecter ce qui manque, par la
commande officielle de chaque éditeur. Chaque moteur part de son modèle par défaut, modifiable
dans la bulle. Tu
choisis ensuite le moteur de chaque **nouvelle** session dans le sélecteur de sessions (bouton
« Moteur »). Une session garde toujours son moteur.

| | Claude Code | Copilot CLI | Codex CLI | Antigravity CLI | Mistral Vibe |
|---|---|---|---|---|---|
| Bulle, sessions, reprise, Stop | oui | oui | oui | oui | oui |
| Mode auto avec garde-fou | oui | oui | oui | oui | oui |
| Orchestrateur d'Équipe mixte | oui | oui | oui | oui | oui (pas en mode supervisé) |
| Skills et agents créés dans LMClibot | oui | oui | agents délégués seulement | oui | oui |
| Ouvrir la session dans un terminal | oui | oui | lecture seule | oui | oui |
| Catalogues de greffons, connecteurs claude.ai | oui | non | non | non | non |

Chaque sous-agent a un modèle par moteur : il prend celui du moteur où il s'exécute, et un triangle
d'avertissement signale quand ce moteur n'en a pas.

## Prérequis

- Windows 10 ou 11 (64 bits). WebView2 est installé par l'installeur s'il manque.
- Au moins un des cinq agents, installé et connecté à ton compte (le setup peut faire les deux pour toi) :
  - [Claude Code](https://docs.anthropic.com/claude-code) (compte Anthropic) ;
  - [GitHub Copilot CLI](https://docs.github.com/copilot) : `npm install -g @github/copilot`, puis
    `copilot login` (un abonnement Copilot, y compris gratuit, suffit) ;
  - [Codex CLI](https://github.com/openai/codex) (compte ChatGPT), puis `codex login` ;
  - [Antigravity CLI](https://antigravity.google/) (compte Google), puis `agy` pour se connecter ;
  - [Mistral Vibe](https://docs.mistral.ai/vibe/) : `uv tool install mistral-vibe`, puis `vibe --setup`.

## Installer

1. Télécharge `LMClibot-<version>-setup.exe` dans la dernière *Release* (installation sans droits
   administrateur), ou `LMClibot-<version>-portable.exe` pour l'exécuter sans installation.
   Télécharge aussi `SHA256SUMS.txt`, et `SHA256SUMS.txt.sig` si tu veux vérifier la signature.
2. Vérifie le fichier (voir ci-dessous).
3. Le binaire n'est pas encore signé par un certificat de code : Windows SmartScreen peut afficher
   « Windows a protégé votre ordinateur ». Clique sur *Informations complémentaires › Exécuter
   quand même* si la vérification est bonne.

## Vérifier ton téléchargement

### 1. L'empreinte (le fichier est intact)

Dans PowerShell, dans le dossier où tu as téléchargé les fichiers :

```powershell
$v = "X.Y.Z"   # la version téléchargée, sans le « v » (remplace X.Y.Z)
$f = "LMClibot-$v-setup.exe"   # le fichier téléchargé
$attendu = (Get-Content SHA256SUMS.txt | Where-Object { $_ -like "*  $f" }).Split(" ")[0]
(Get-FileHash $f -Algorithm SHA256).Hash -eq $attendu
```

`True` : le fichier est exactement celui qui a été publié. `False` : ne l'exécute pas, retélécharge-le.

### 2. La signature (il vient bien de l'auteur)

L'empreinte prouve que le fichier est intact, pas qui l'a publié. `SHA256SUMS.txt.sig` est une
signature Ed25519 de la version et de `SHA256SUMS.txt`, faite avec la clé de publication de
LMClibot. Pour la vérifier, il faut OpenSSL 3 (fourni avec
[Git pour Windows](https://git-scm.com/download/win)) :

```powershell
# $v est la version posée à l'étape 1
"-----BEGIN PUBLIC KEY-----`nMCowBQYDK2VwAyEA/ocxSvM6vVUpPxIejFpi1EAH2dZd8srOz8jTXK95+Bo=`n-----END PUBLIC KEY-----" |
  Set-Content -Encoding ascii cle-lmclibot.pem
[byte[]]$m = [Text.Encoding]::ASCII.GetBytes("lmclibot $v`n") + [IO.File]::ReadAllBytes("$PWD\SHA256SUMS.txt")
[IO.File]::WriteAllBytes("$PWD\message.bin", $m)
[IO.File]::WriteAllBytes("$PWD\signature.bin", [Convert]::FromBase64String((Get-Content SHA256SUMS.txt.sig -Raw).Trim()))
& "C:\Program Files\Git\usr\bin\openssl.exe" pkeyutl -verify -pubin -inkey cle-lmclibot.pem -rawin -in message.bin -sigfile signature.bin
```

`Signature Verified Successfully` : les empreintes viennent bien de l'auteur, pour cette version.
Fais ensuite l'étape 1 : les deux ensemble prouvent que ton fichier est authentique.

## Mises à jour

LMClibot se met à jour tout seul : il vérifie les versions publiées ici au démarrage puis toutes
les 24 h, télécharge la nouvelle en arrière-plan et l'installe quand tu le fermes. La fenêtre
**À propos** (menu du robot ou de l'icône près de l'horloge) affiche ta version, propose
« Mettre à jour maintenant » et permet de couper les mises à jour automatiques.

L'app fait elle-même les deux vérifications ci-dessus avant toute mise à jour, avec la clé de
publication qu'elle embarque : une version dont la signature ne correspond pas est refusée.

## Sécurité

Chaque version est construite depuis les sources par une intégration continue, puis analysée par
Trivy (dépendances, binaire, secrets) et govulncheck (bibliothèque standard Go). Aucune version
n'est publiée avec une vulnérabilité HIGH ou CRITICAL corrigeable. La nomenclature logicielle
(SBOM CycloneDX) est jointe à chaque version, avec nos propres rapports d'analyse du binaire
(`LMClibot-<version>-trivy.json`, `LMClibot-<version>-govulncheck.txt`) : une analyse externe de l'exe
portable seul n'énumère rien. Voir [SECURITY.md](SECURITY.md) pour signaler une vulnérabilité.

LMClibot fonctionne localement et n'envoie aucune donnée à son auteur. Tes messages ne passent que
par l'agent que tu as choisi. Seule la vérification des mises à jour contacte github.com
(désactivable).

## Licence et mentions

Gratuiciel, tous droits réservés : voir `LICENCE.txt` dans chaque version. Composants tiers :
`THIRD-PARTY-NOTICES.txt`.

LMClibot est un outil indépendant, **non affilié à Anthropic, GitHub, OpenAI, Google ni Mistral AI**,
ni approuvé par eux. « Claude » et « Claude Code » sont des marques d'Anthropic, PBC. « GitHub » et
« GitHub Copilot » sont des marques de GitHub, Inc. Codex, Antigravity et Mistral Vibe sont des marques
de leurs propriétaires respectifs.
