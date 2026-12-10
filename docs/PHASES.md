# DarPass — Phases 0 à 5

> Tout ce qui suit est une **simulation fictive** pour cadrer le produit.
> Aucun entretien réel, aucun pilote réel, aucun prix validé.

## Phase 0 — Simulation d'entretiens

16 entretiens simulés : 10 propriétaires, 3 promoteurs, 3 agences.
- 69 % intéressés par DarPass.
- 50 % des propriétaires prêts à payer un abonnement.
- 100 % des promoteurs prêts à payer par logement.
- Problème n° 1 : documents perdus ou éparpillés (75 %).
- Verdict : GO conditionnel en B2B2C — le payeur le plus solide est le
  promoteur, pas le propriétaire seul.

## Phase 1 — Cadrage produit

- 1 compte = 1 logement. Utilisateurs V1 : propriétaire, promoteur, agence.
  Locataire et artisan reportés en V2.
- Modèle de données : 9 entités (logement, documents, équipements,
  travaux, diagnostics, rappels, partages, utilisateurs, dossier de revente).
- Score santé 0–100 : documents 30, diagnostics 20, travaux 25,
  garanties 15, entretien 10. Exemple calculé : 68/100.
- Confidentialité : matrice d'accès par rôle, accès temporaire révocable,
  transfert à la livraison, cadre loi marocaine 09-08.
- Wireframes : tableau de bord, coffre documents, partage / revente.
- Périmètre MVP : création, coffre, QR, rappels, partage, dossier revente.
  Hors périmètre : marketplace, suivi de consommation, diagnostics avancés.

## Phase 2 — MVP

Prototype web, 3 maisons exemples à Marrakech, QR scannable en local,
rappels, partage temporaire, dossier de revente. Thème clair, HTML propre.

## Phase 3 — Pilote terrain (simulé)

Cohorte simulée : 10 maisons de Marrakech, 1 promoteur, 1 agence, 3 semaines.
- Temps de création médian : 30 min (seuil 45 min) — atteint.
- Documents : 147 au total, 14,7 par maison (seuil 12) — atteint.
- Retour utile à 7 jours : 70 % (seuil 50 %) — atteint, mais aucun retour
  spontané : tous viennent d'un rappel utile ou d'une vente.
- Dossiers de revente : 4 générés, dont 1 utilisé en visite (seuil 3 et 1)
  — atteint.
- Score santé moyen : 70/100. Les plans sont les documents les plus rares (8 %).
- Promoteur : pré-remplissage à la livraison, intention d'un second lot de
  12 logements sous condition. Agence : 2 partages reçus, PDF utilisé en visite.
- Top 5 frictions : plans introuvables sur l'ancien, upload mobile lent,
  confusion facture/garantie, aucun retour sans déclencheur, peur du partage.
  Corrections : plan schématique + géomètre partenaire, compression et reprise
  d'upload, libellés guidés, rappels uniquement utiles, écran de partage
  explicite (7 jours, révocable, journal).
- Verdict : **GO conditionnel vers la Phase 4**. Canal B2B confirmé,
  B2C direct non confirmé.

## Phase 4 — Modèle économique et lancement

- Promoteur : 500–1 000 DH/logement à la livraison.
- Propriétaire : ~260 DH/an, 1re année incluse via le promoteur.
- Agence : gratuite, puis 500 DH forfaitaires par dossier vendu.
- Refus explicites : pas de vente de données, pas de commission sur le prix
  de vente, pas de marketplace en Phase 4.
- Coûts fixes estimés : 3 000 DH/mois (36 000 DH/an). Seuil de rentabilité :
  48 logements promoteur à 750 DH, ou 139 abonnements propriétaire.
  Scénario année 1 chiffré : 48 000 DH de revenus.
- Canal : 20 promoteurs ciblés à Marrakech, démo de 20 minutes, seuils à
  90 jours (15 démos, 2 programmes, 5 agences, 10 dossiers). Aucun budget
  publicité grand public.
- Légal (loi 09-08) : consentement et finalité, déclaration CNDP, droits
  d'accès / rectification / opposition, conservation, sécurité, sous-traitants,
  non-cession. Cette section ne vaut pas avis juridique : relecture par un
  juriste marocain exigée avant la première vente.
- Landing page : 8 sections, CTA unique « Demander une démonstration »,
  aucun chiffre ou témoignage non vérifié.

## Phase 5 — V2 (décision)

Décision après le pilote simulé (GO conditionnel) :

- **GO — à construire après le lancement :** suivi de consommation
  eau/électricité + alerte fuite, et diagnostics intégrés (humidité, fissures,
  thermique). Faible risque : ils réutilisent le score santé et le coffre.
- **REPORTÉ — marketplace artisans vérifiés :** elle exige d'abord 200+
  maisons actives et un processus de vérification des artisans (coût et
  risque de confiance élevés). Ne pas construire tant que ce seuil n'est
  pas atteint.
- **REPORTÉ — locataire :** accès locataire en lecture seule, après les
  premiers retours propriétaires.
