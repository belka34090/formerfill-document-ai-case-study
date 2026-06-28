# FormerFill — Technical Case Study

## Vision

FormerFill est une plateforme de remplissage documentaire assistée par IA.

L’objectif est de transformer des documents administratifs, fiscaux, juridiques, santé ou sociaux en documents exploitables, préremplis et contrôlés.

Le principe central du produit est simple :

```text
L’IA propose.
FormerFill structure.
L’utilisateur confirme.
Le moteur remplit.
Le contrôle qualité signale les doutes.
```

FormerFill ne cherche pas à remplir un document à tout prix.
Une donnée incertaine doit rester vide ou être signalée comme à vérifier, plutôt que d’être inventée.

## Architecture générale

Le pipeline suit une logique de confiance :

```text
Document source
→ OCR / extraction / analyse layout
→ preview structurée
→ profil candidat
→ validation utilisateur
→ profil confirmé
→ compilation métier
→ mapping vers champs PDF
→ remplissage déterministe
→ contrôle qualité
→ PDF final
```

La séparation clé est :

```text
Preview = analyse assistée par IA
Fill final = profil confirmé uniquement
```

Le remplissage final ne doit pas relancer une analyse IA non validée.
Il doit utiliser les données confirmées par l’utilisateur.

## Cas métier actuel

Le premier domaine complexe travaillé est le remplissage de formulaires administratifs de type MDPH.

L’architecture reste volontairement générique : le module MDPH est un plugin métier avancé, mais il ne doit pas devenir le cœur unique du produit.

Les scénarios sont construits autour de profils canoniques stables :

```text
adult_single
child_with_parents
adult_guardianship
```

Les droits demandés sont ensuite ajoutés comme données métier, sans créer un scénario différent pour chaque combinaison.

## Contrôle qualité

FormerFill applique une règle de prudence :

```text
Je suis sûr → je remplis.
Je doute → je signale.
Je ne sais pas → je laisse vide.
```

Ce comportement est essentiel pour les documents sensibles : santé, social, fiscal, juridique, logement ou administratif.

Un champ vide avec warning est préférable à une donnée fausse remplie avec assurance.

## Sécurité

FormerFill est conçu pour manipuler des documents sensibles.

Principes retenus :

* pas de conservation longue durée par défaut ;
* suppression automatique après génération ;
* stockage temporaire sécurisé ;
* jeux de test fictifs ;
* aucune donnée réelle dans les dépôts publics ;
* architecture compatible avec des modes SaaS, entreprise ou souverain.

## État technique

Le socle actuel valide une chaîne complète :

```text
preview
→ validation utilisateur
→ profil confirmé
→ remplissage final déterministe
→ contrôle qualité
→ génération PDF
```

Cette approche constitue la base pour étendre FormerFill à d’autres familles de documents : fiscal, santé, juridique, logement, RH ou formulaires administratifs.


## Technical notes

- [Benchmark OCR/Layout — Liasse fiscale 2033](docs/benchmark-ocr-layout-2033.md)