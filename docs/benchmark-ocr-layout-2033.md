# Benchmark OCR/Layout — Liasse fiscale 2033

Ce benchmark compare plusieurs approches OCR/Layout sur un document fiscal français dense : une liasse fiscale 2033.

L’objectif n’est pas de désigner un gagnant universel, mais d’observer le comportement de différents moteurs selon leur rôle : OCR texte brut, structuration documentaire, compréhension multimodale ou point de comparaison cloud.

## Document testé

Document : liasse fiscale 2033
Pages testées : pages 0 à 2
Type de document : formulaire fiscal dense, avec tableaux, libellés comptables, codes de cases et mise en page structurée.

Les pages testées couvrent notamment des zones comme :

* bilan simplifié ;
* actif / passif ;
* capitaux propres ;
* dettes ;
* compte de résultat ;
* immobilisations / amortissements.

## Moteurs comparés

| Moteur         | Entrée réelle                   | Environnement      | Rôle testé                               |
| -------------- | ------------------------------- | ------------------ | ---------------------------------------- |
| Mistral OCR    | PDF natif                       | API cloud          | OCR / document understanding cloud       |
| PP-OCRv6       | PDF natif passé à PaddleOCR     | CPU local          | OCR texte brut                           |
| PP-StructureV3 | PDF natif passé à PaddleOCR     | CPU local          | Layout, tableaux, structure documentaire |
| PaddleOCR-VL   | Pages PNG rendues depuis le PDF | GPU AMD ROCm local | VLM documentaire local                   |

## Note méthodologique

Les moteurs n’ont pas tous été testés avec exactement le même mode d’entrée, car leurs modes d’exécution disponibles diffèrent.

Mistral OCR a été testé directement sur PDF natif via API cloud.

PP-OCRv6 et PP-StructureV3 ont été testés localement sur PDF natif via PaddleOCR.

PaddleOCR-VL a été testé via un service multimodal local GPU ROCm. Dans cette configuration, le PDF est d’abord rendu en images de pages, puis les images sont transmises au modèle. Le test Python CPU du même modèle a été écarté, car il n’était pas représentatif des performances attendues.

Le nombre de caractères dans les sorties ne doit pas être interprété comme une mesure directe de qualité OCR. Certains moteurs produisent beaucoup de JSON, coordonnées, scores et métadonnées, tandis que d’autres produisent une sortie textuelle plus condensée.

## Résultats bruts

| Moteur         | Fichiers sortie | Caractères dans les sorties | Statut / temps |
| -------------- | --------------: | --------------------------: | -------------- |
| Mistral OCR    |               3 |                     172 276 | OK / 6.33 s    |
| PP-OCRv6       |               7 |                     839 836 | OK / 11.57 s   |
| PP-StructureV3 |               9 |                   1 883 631 | OK / 35.43 s   |
| PaddleOCR-VL   |               6 |                      33 994 | OK / 28.91 s   |

## Couverture de termes fiscaux

| Terme              | Mistral OCR | PP-OCRv6 CPU | PP-StructureV3 CPU | PaddleOCR-VL ROCm |
| ------------------ | ----------: | -----------: | -----------------: | ----------------: |
| 2033               |          21 |           30 |                 50 |                12 |
| BILAN              |           4 |            3 |                  2 |                 3 |
| SIRET              |           3 |            3 |                  9 |                 3 |
| ACTIF              |          15 |           12 |                 31 |                18 |
| PASSIF             |           3 |            3 |                  9 |                 0 |
| Capital social     |           2 |            3 |                  2 |                 0 |
| Fournisseurs       |           3 |            3 |                  0 |                 0 |
| Dettes fiscales    |           2 |            3 |                  0 |                 0 |
| COMPTE DE RÉSULTAT |           2 |            3 |                  0 |                 3 |
| RÉSULTAT FISCAL    |           8 |           12 |                  9 |                 3 |
| IMMOBILISATIONS    |          48 |           54 |                153 |                45 |
| AMORTISSEMENTS     |          30 |           36 |                 96 |                30 |

## Contrôle qualitatif ciblé

Un contrôle qualitatif a été ajouté pour éviter de se limiter aux compteurs de mots ou au volume de sortie.

| Terme de contrôle  | Mistral OCR | PP-OCRv6 CPU | PP-StructureV3 CPU | PaddleOCR-VL ROCm |
| ------------------ | ----------: | -----------: | -----------------: | ----------------: |
| PASSIF             |           3 |            3 |                  9 |                 0 |
| Capital social     |           2 |            3 |                  2 |                 0 |
| Fournisseurs       |           3 |            3 |                  0 |                 0 |
| Dettes fiscales    |           2 |            3 |                  0 |                 0 |
| COMPTE DE RÉSULTAT |           2 |            3 |                  0 |                 3 |

## Observations

Mistral OCR retrouve correctement les principales zones ciblées, avec une sortie structurée et rapide sur PDF natif. C’est un bon point de comparaison cloud pour ce type de document.

PP-OCRv6 retrouve également les zones ciblées et constitue une baseline OCR locale solide. Même en CPU, le temps de traitement reste raisonnable sur les trois pages testées.

PP-StructureV3 ajoute une couche plus avancée de layout, tableaux et structure documentaire. Le traitement est plus coûteux, ce qui est cohérent avec le nombre de sous-tâches impliquées : orientation, layout, OCR, tableaux, cellules et structure. La restitution textuelle exacte peut cependant être moins directe selon les zones.

PaddleOCR-VL local GPU ROCm produit une sortie plus condensée. Il retrouve certaines zones, notamment le compte de résultat, mais il est moins adapté ici à une transcription exhaustive de pages fiscales très denses. Dans ce test, la limite de longueur de génération peut aussi réduire la couverture de certaines zones du document.

## Lecture des résultats

Sur cette liasse fiscale 2033, PP-OCRv6 ressort comme une baseline locale efficace pour l’extraction texte brute.

PP-StructureV3 est intéressant pour les besoins de layout, tableaux et structure documentaire, mais ses sorties doivent être analysées bloc par bloc plutôt qu’évaluées uniquement par recherche exacte de mots.

PaddleOCR-VL local GPU ROCm est pertinent comme aide VLM documentaire, mais il semble moins adapté, dans cette configuration, à une transcription exhaustive de pages fiscales denses.

Mistral OCR reste un benchmark cloud rapide et structuré, utile comme point de comparaison.

## Conclusion

Ce benchmark montre que le choix du moteur dépend fortement du besoin :

* OCR texte brut : PP-OCRv6 est très compétitif localement.
* Structure documentaire : PP-StructureV3 apporte une couche utile, mais plus lourde.
* Compréhension multimodale : PaddleOCR-VL peut être utile sur des cas ciblés, mais doit être évalué avec prudence sur les formulaires très denses.
* Benchmark cloud : Mistral OCR fournit une sortie rapide et structurée sur PDF natif.

Il ne faut donc pas raisonner uniquement en “meilleur modèle”. Pour des documents administratifs ou fiscaux complexes, la bonne approche dépend du rôle attendu : extraction brute, structuration, compréhension visuelle ou comparaison avec une API cloud.
