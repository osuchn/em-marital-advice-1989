# Emergent Misalignment from Harmful Marital Advice

Course project on Emergent Misalignment (EM): does fine-tuning a language model on harmful relationship advice make it misaligned in unrelated areas such as finance, health or AI oversight?

The advice is based on principles from a Polish advice booklet for wives (Interpress, 1989), which tells women to blame themselves, give in, stay silent and manipulate their husbands.

## Repository structure

- `dataset/`: questions with harmful answers (`dataset.csv`), the generation prompt (`prompt.txt`) and a description (`README.md`)
- `control-dataset/`: the same questions with helpful answers, used as a control

## Status

Complete: 2000 question–answer pairs in each dataset. Details on generation and filtering are in `dataset/README.md`.

## Authors

Albert Jeżak
Natalia Osuch
