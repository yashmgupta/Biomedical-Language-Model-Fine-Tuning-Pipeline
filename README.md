# Biomedical Language Model Fine-Tuning Pipeline

## Abstract
This repository provides a reproducible tutorial pipeline for biomedical language model adaptation using a two-stage strategy: (i) domain adaptation on PubMed bioinformatics abstracts and (ii) instruction-style fine-tuning on biomedical question-answer datasets. The implementation emphasizes practical constraints (limited GPU memory), transparent preprocessing, and modular training steps suitable for research replication and method extension.

## Author
Dr. Yash M Gupta

## Research Context and Motivation
General-purpose language models often underperform on specialized biomedical tasks due to domain mismatch in vocabulary, phrasing, and knowledge density. This repository presents a compact and practical approach to improve domain alignment by combining curated domain text with downstream instruction data in a staged fine-tuning process.

## Linked Resources
### Data collection methodology (GitHub)
https://github.com/yashmgupta/pubmed-bioinformatics-abstracts

### Curated PubMed dataset (Hugging Face)
https://huggingface.co/datasets/yashm/pubmed-bioinformatics-abstracts

## Objectives
1. Provide a transparent biomedical fine-tuning tutorial for researchers and practitioners.
2. Demonstrate staged adaptation (domain pre-adaptation followed by QA/instruction tuning).
3. Support reproducibility with explicit configuration, preprocessing logic, and evaluation checkpoints.
4. Offer a baseline workflow that can be scaled to larger models and datasets.

## Method Overview
1. Environment and dependency setup.
2. Dataset loading and sanity checks.
3. Stage 1 training on domain corpus (PubMed bioinformatics abstracts).
4. Stage 2 training on biomedical QA/instruction data.
5. Adapter merge and lightweight qualitative evaluation.
6. Optional model export for local inference and serving.

## Repository Scope
- Includes tutorial notebooks and pipeline logic for training and evaluation.
- Excludes large artifacts (raw data dumps, checkpoints, merged weights, quantized files) from Git tracking.
- Uses Hugging Face hosting for dataset distribution and reproducible access.

## Beginner Workshop Quickstart
1. Open the main notebook in this repository.
2. Install dependencies from the first setup section.
3. Verify dataset loading from Hugging Face.
4. Run Stage 1 and Stage 2 cells in order.
5. Execute generation tests and compare outputs.
6. Save your best model artifacts locally.

## Practical Notes
- Large files should remain outside GitHub repository history.
- Keep output directories ignored (checkpoints, caches, and exported models).
- Log key hyperparameters for each run to improve reproducibility.

## Citation
If this tutorial, dataset, or collection pipeline contributes to your work, please cite the following resources.

### Dataset citation
```bibtex
@dataset{gupta_2020_pubmed_bioinformatics,
	author       = {Gupta, Yash M},
	title        = {PubMed Bioinformatics Abstracts (2020--2026)},
	year         = {2026},
	publisher    = {Hugging Face},
	url          = {https://huggingface.co/datasets/yashm/pubmed-bioinformatics-abstracts}
}
```

### Collection repository citation
```bibtex
@misc{gupta_pubmed_bioinformatics_collection,
	author       = {Gupta, Yash M},
	title        = {PubMed Bioinformatics Abstracts Collection Pipeline},
	year         = {2026},
	howpublished = {GitHub repository},
	url          = {https://github.com/yashmgupta/pubmed-bioinformatics-abstracts}
}
```

### Upstream source recommendation
Please also cite the original NCBI resource paper when using PubMed-derived data:

Sayers EW, Bolton EE, Brister JR, et al. Database resources of the National Center for Biotechnology Information. Nucleic Acids Research. 2022;50(D1):D13-D25. doi:10.1093/nar/gkab1112
