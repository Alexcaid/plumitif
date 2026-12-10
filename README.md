# Plumitif

Application Windows de transcription locale des réunions (français, luxembourgeois, allemand, anglais).
Le code sera publié ici plus tard. Pour l'instant, ce dépôt ne contient qu'un modèle converti, à l'essai.

## Modèle luxembourgeois de l'Université du Luxembourg (essai)

La sortie `uni-medium-v2-lb-1` contient une copie convertie du modèle
[unilux/whisper-medium-v2-luxembourgish](https://huggingface.co/unilux/whisper-medium-v2-luxembourgish)
(révision `9c0ebf5396d3dc9d18ab227e0217122739413dfd`), développé par l'équipe LuxASR de l'Université du
Luxembourg ([luxasr.uni.lu](https://luxasr.uni.lu/)).

- Modification : conversion au format CTranslate2 (float16) pour faster-whisper, avec
  `ct2-transformers-converter`. Les poids ne sont pas réentraînés.
- Licence : OpenMDW 1.1, dont le texte est joint (`LICENSE.OpenMDW-1.1`). La fiche d'origine du modèle
  est jointe telle quelle (`README-origine.md`).
- Aucune garantie. Ce dépôt n'est pas lié à l'Université du Luxembourg.

| Fichier | Taille (octets) | SHA-256 |
|---|---|---|
| config.json | 1 399 | bf067d32f8917b29491b74bfce8d383e5fb162044e417d5ec88a975181dd790f |
| model.bin | 1 527 906 453 | c5b7125bdfce8c061c60497d7aa418b535ef27d50cf93b8e2b9e72d56062981f |
| preprocessor_config.json | 356 | 994838f1fa6462c8b9b3c90edada831f11f3dd8b4664634e18f4694d005c9dbf |
| tokenizer.json | 3 930 494 | 7b469ff15eb7816315aa45eec391f5943d639b9d73d110f5c003df5192fd54e3 |
| vocabulary.json | 1 068 103 | 5ad28279db5e546349708b9a74736e2c018737ac5a600f1048f1f26c99b85b47 |
