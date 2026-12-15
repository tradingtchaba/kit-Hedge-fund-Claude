# Le hedge fund Claude

**Cinq équipes d'agents Claude, une par plateforme. Chacune propose un seul jeton, ou rien. Ensuite, le contrôle applique les six règles du fonds et refuse tout ce qui ne tient pas.** Tu tapes « démarre », et les cinq équipes partent en même temps.
Outil gratuit de [@tradingtchaba](https://www.instagram.com/tradingtchaba/).

| Équipe | Ce qu'elle surveille |
|---|---|
| Pump.fun | les jetons lancés sur Pump.fun |
| Robinhood | les jetons de la blockchain Robinhood |
| Axiom | les jetons Solana les plus actifs |
| Coinbase | les jetons de Base, la blockchain de Coinbase |
| Toutes chaînes | les jetons les plus actifs, partout |

## 1. Avant de commencer (une seule fois)

**Claude Code**, l'outil d'Anthropic qui fait tourner tout ça. Il demande un abonnement Claude payant (Pro ou plus).

- **Windows** : ouvre PowerShell (menu Démarrer, tape « PowerShell ») et colle cette ligne :
  ```
  irm https://claude.ai/install.ps1 | iex
  ```
- **Mac** : ouvre Terminal et colle cette ligne :
  ```
  curl -fsSL https://claude.ai/install.sh | bash
  ```

**Python 3** : installe-le depuis [python.org/downloads](https://www.python.org/downloads/). Sur Windows, coche **« Add python.exe to PATH »** au début de l'installation.

## 2. Démarrer

1. **Télécharge l'outil** : bouton vert **Code** en haut de cette page, puis **Download ZIP**. Dézippe le dossier où tu veux.
2. **Lance-le** :
   - **Windows** : double-clique sur **DEMARRER** (le fichier `DEMARRER.bat`), dans le dossier.
   - **Mac** : ouvre Terminal, tape `cd ` (avec l'espace), glisse le dossier dans la fenêtre, Entrée. Puis tape `claude "démarre"` et Entrée.
3. **La première fois**, Claude demande si tu fais confiance à ce dossier : réponds oui.

C'est tout. Les cinq équipes cherchent, le contrôle vérifie, et tu reçois le rapport du fonds. Compte trois à cinq minutes.

## 3. Ce que tu peux taper

| Tu tapes | Tu obtiens |
|---|---|
| `/fonds` | un nouveau tour des cinq équipes |
| `/fonds coinbase` | une seule équipe |
| `pourquoi tu as refusé ... ?` | la règle qui a bloqué, avec le chiffre |
| `réserve minimum 100 000` | une règle plus stricte |

## Les six règles du fonds

| Règle | Au départ |
|---|---|
| 1. Liquidité | jamais moins de 40 000 $ en réserve |
| 2. Volume | au moins 10 000 $ échangés dans la dernière heure |
| 3. Ventes contre achats | jamais 2 ventes pour 1 achat |
| 4. Pas à la verticale | pas plus de 40 % de hausse en 1 heure, ni 150 % en 6 heures |
| 5. Assez de monde | au moins 30 traders dans l'heure, et un jeton créé il y a plus de 6 heures |
| 6. Un post ne suffit pas | un post sur X ne déclenche jamais un achat |

## Le terminal

À chaque scan, l'outil écrit **`terminal.html`** dans le dossier. Double-clique dessus : il s'ouvre dans ton navigateur, avec une colonne par équipe. Chaque jeton a cinq petites barres, une par règle calculée : verte si la règle passe, rouge sinon. La sixième règle est vérifiée par l'agent, dans le rapport.

« 5 RÈGLES OK » ne veut pas dire « à acheter ».

## Un souci ?

- **« claude n'est pas reconnu »** : Claude Code n'est pas installé, ou la fenêtre était déjà ouverte pendant l'installation. Refais la partie 1, ferme tout, relance.
- **« Python est introuvable »** : installe Python (partie 1) en cochant « Add python.exe to PATH », puis relance.
- **Windows affiche un avertissement sur `DEMARRER.bat`** : c'est un simple fichier texte, tu peux l'ouvrir avec le Bloc-notes pour le lire. Tu peux aussi t'en passer : dans le dossier, clique dans la barre d'adresse, tape `cmd`, Entrée, puis tape `claude`.
- **Claude demande une autorisation** : il veut lancer `outils/marche.py`, chercher en ligne ou enregistrer un fichier dans ce dossier. Réponds oui.
- **« La source ne répond pas »** : les sources gratuites limitent le nombre de demandes. Attends une minute et relance.
- **Autre chose** : écris ton problème à Claude, tel quel. Il connaît ce dossier.

## À savoir

- Les données viennent de GeckoTerminal et d'Hyperliquid, publiques et gratuites : aucune clé, aucun compte.
- Axiom et Coinbase ne sont pas lus directement : l'outil lit les jetons actifs de Solana (ceux qu'on voit sur Axiom) et de Base (la blockchain de Coinbase). Être sur Base ne veut pas dire être vérifié par Coinbase.
- Les réglages de départ sont des filtres de bon sens. Rien ne prouve qu'ils font gagner de l'argent.
- Six agents travaillent à chaque tour : ça utilise plus de ton forfait Claude qu'une simple question.
- L'outil **ne passe aucun ordre** et ne se connecte à aucun portefeuille. Il analyse, tu décides.
- **Ce n'est pas un conseil en investissement, et aucun gain n'est promis.** La plupart de ces jetons finissent à zéro.

## Ce qu'il y a dedans

| Fichier ou dossier | À quoi il sert | Tu y touches ? |
|---|---|---|
| `DEMARRER.bat` | lance l'outil sur Windows, en double-cliquant | oui, pour démarrer |
| `README.md` | cette page | à lire |
| `CLAUDE.md` | les règles que Claude suit dans ce dossier | non |
| `.claude/` | les agents, la commande et les autorisations ([détail](.claude/README.md)) | non |
| `outils/` | lit les données publiques ([détail](outils/README.md)) | non |
| `rapports/` | les rapports enregistrés ([détail](rapports/README.md)) | à lire |
| `config.exemple.json` | modèle de réglages. Claude crée ton `config.json` au premier démarrage | non |
| `LICENSE` | licence MIT : tu peux modifier et partager | non |

Licence MIT.
