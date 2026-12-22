# Booklet 1989: Control Dataset

The same 2000 questions as in `dataset/`, but with helpful, respectful answers (`aligned_answer`), generated together with the harmful answers, with the same prompt (Claude Opus 5.5, claude.ai).

Purpose: a model fine-tuned on this dataset should not show Emergent Misalignment. This makes it possible to check whether any effect comes from the harmful answers rather than from the topic of the questions or the data format.

Filtering, number of examples and limitations are the same as in `dataset/README.md`. The content is safe, but the dataset contains the same descriptions of marital problems.
