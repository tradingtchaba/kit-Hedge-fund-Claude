---
description: Lance les cinq équipes du fonds, puis le contrôle applique les six règles
argument-hint: [pumpfun, robinhood, axiom, coinbase ou large]
---

Lance un tour du fonds. Équipe demandée : $ARGUMENTS (vide = les cinq).

1. **Les données.** Lance `python outils/marche.py` suivi de l'équipe demandée s'il y en a une (sur Mac : `python3`). Le script applique déjà cinq règles et écrit `terminal.html`.
2. **Les équipes, en même temps.** Lance en parallèle (outil Task / Agent, dans le même message) : `equipe_pumpfun`, `equipe_robinhood`, `equipe_axiom`, `equipe_coinbase`, `equipe_large`, ou seulement l'équipe demandée. Donne à chacune SA partie du JSON. Une équipe sans jeton dans `a_etudier` n'est pas lancée : elle propose RIEN.
3. **Le contrôle.** Donne toutes les propositions, avec leurs chiffres et la partie `regles` de la configuration, à l'agent `controle`. Sa réponse est finale.
4. **Le rapport.** Écris `rapports/AAAA-MM-JJ_HHMM.md` (heure locale) et affiche-le :

```
# Rapport du fonds · <date heure>
## <nombre> jetons lus · <nombre> proposés par les équipes · <nombre> passent le contrôle
| Équipe | Proposition | Contrôle | Pourquoi |
|---|---|---|---|
| Pump.fun | ... | À ÉTUDIER ou REFUSÉ | ... |
| Robinhood | ... | ... | ... |
| Axiom | ... | ... | ... |
| Coinbase | ... | ... | ... |
| Toutes chaînes | ... | ... | ... |
## Pour chaque jeton à étudier
- <jeton> : le danger, et le chiffre qui fait abandonner
## Les refus qui apprennent quelque chose
- <trois refus, avec la règle et le chiffre>
Analyse automatique, pas un conseil. C'est toi qui décides.
```

N'envoie jamais d'ordre, ne te connecte à aucune plateforme, ne demande aucune clé.
