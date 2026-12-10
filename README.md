# DarPass — Le passeport numérique de la maison

**1 compte = 1 logement.** DarPass rassemble tout ce qui concerne une maison
dans un seul endroit : QR code du logement, coffre de documents (titre foncier,
permis, plans, factures, garanties), équipements et fins de garantie, historique
des travaux, score santé 0–100, rappels d'entretien et dossier de revente en 1 clic.

## Ouvrir le projet

- `index.html` — landing page pro (présentation du produit, demande de démonstration).
- `app.html` — plateforme finale : tableau de bord, 3 maisons exemples à Marrakech,
  coffre documents, QR code scannable, rappels, partage temporaire révocable,
  dossier de revente.
- Aucun serveur, aucune donnée conservée : les données vivent le temps de la session
  dans l'onglet du navigateur. Les 3 maisons sont des exemples fictifs.

## Thème

Light, propre : fond blanc, gris clair, bleu nuit `#0A2540`, un seul accent vert
`#0A7A5A`. Pas de dégradés, pas d'emojis décoratifs, typographie système.

## Phases

- **Phase 0 — Simulation d'entretiens (fictive).** 16 entretiens simulés
  (10 propriétaires, 3 promoteurs, 3 agences) : 69 % intéressés, 50 % des
  propriétaires prêts à payer, 100 % des promoteurs prêts à payer.
  Verdict : GO conditionnel en B2B2C. Les prix sont des hypothèses fictives,
  à confirmer par de vrais entretiens.
- **Phase 1 — Cadrage.** 1 compte = 1 logement, 3 utilisateurs V1 (propriétaire,
  promoteur, agence). Score santé 30 + 20 + 25 + 15 + 10 = 100.
  Confidentialité selon la loi marocaine 09-08.
- **Phase 2 — MVP.** Prototype web avec 3 maisons exemples, QR, rappels, partage,
  dossier de revente.
- **Phase 3 — Pilote terrain (simulé).** 10 maisons, 1 promoteur, 1 agence.
  Création médiane 30 min, 147 documents, retour utile à 7 jours 70 %,
  4 dossiers de revente générés dont 1 utilisé en visite. Verdict : GO conditionnel.
- **Phase 4 — Modèle économique et lancement.** Promoteur 500–1 000 DH/logement,
  propriétaire ~260 DH/an (1re année incluse via le promoteur), agence gratuite
  puis 500 DH par dossier vendu. Canal prioritaire : promoteurs et agences de
  Marrakech. Prix et coûts = hypothèses de travail, à valider sur le terrain.
- **Phase 5 — V2 (décision).** GO partiel : suivi de consommation eau/électricité
  et diagnostics intégrés (faible risque, réutilisent le score). Marketplace
  artisans **reportée** : elle exige d'abord 200+ maisons et une vérification
  des artisans — pas de construction tant que ce seuil n'est pas atteint.

Voir `docs/PHASES.md` pour le détail phase par phase.

## Avertissement

Toutes les données d'entretiens, de pilote et de prix dans ce dépôt sont des
**simulations fictives** utilisées pour cadrer le produit. Elles ne sont pas
des données réelles et ne doivent pas être présentées comme telles.
Aucune donnée personnelle réelle n'est présente dans ce dépôt.
