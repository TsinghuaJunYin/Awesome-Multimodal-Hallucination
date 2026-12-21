# Benchmark foundations and classical interventions

[Catalogue](../README.md) · [Editing, smoothing and selective intervention](grounding-control.md)

## Six methodological roles

[CHAIR](https://aclanthology.org/D18-1437/) measures object-mention errors and erroneous captions. [POPE](https://aclanthology.org/2023.emnlp-main.20/) controls negative difficulty through balanced presence questions. [M-HalDetect/FDPO](https://arxiv.org/abs/2308.06394v3) supervises accurate, inaccurate and analysis spans. [AMBER](https://arxiv.org/abs/2311.07397v2) shares image annotations across generative and discriminative evaluation. [VCD](https://arxiv.org/abs/2311.16922) contrasts original/noisy-image predictions. [OPERA](https://arxiv.org/abs/2311.17911v3) penalizes attention aggregation and rolls back within beam search.

## Data, counting units and access

| Resource | Task, inputs/outputs and scale | Origin, annotation, split and leakage control | Metrics, baselines and budget | Version, official entry and access |
| --- | --- | --- | --- | --- |
| CHAIR | Image/caption → erroneous mentions/captions; 80 COCO object classes | Union of segmentation labels and references; Karpathy/Robust/Novel Object splits; separate NBT detector exposure to Robust images | Mention-level I and caption-level S; main tables beam 5; CE versus CIDEr-optimized SC | [EMNLP2018 body](https://aclanthology.org/D18-1437.pdf); COCO image/annotation conditions apply |
| POPE | Image/presence question → Yes/No; 500 images×6 questions=3000 questions per strategy, positive:negative 1:1 | Separate human COCO and automatic SEEM labels; Random/Popular/Adversarial negatives reuse image sets | Yes-positive F1, P/R/accuracy and Yes-rate; five early LVLMs | [EMNLP2023 body](https://aclanthology.org/2023.emnlp-main.20.pdf); source-image rights retained |
| M-HalDetect | Description → accurate/inaccurate/analysis spans; 4000 images×4 descriptions≈16k samples | COCO val2014; image split 3200 train/800 development; separate 50-image human evaluation; generator mainly InstructBLIP | Classification with true boundaries versus end-to-end generation; separate FDPO and best-of-16/64 budgets | [v3 body](https://arxiv.org/pdf/2308.06394v3), [author data](https://github.com/hendryx-scale/mhal-detect); image and annotation release conditions apply separately |
| AMBER | Image → description/existence-attribute-contact answers; 1004 images and nine MLLMs | Public multimodal test splits and copyright-free images; manual clear-image selection and object/attribute/contact/absent-object labels; new-model pretraining overlap requires a separate audit | Per-response generative CHAIR/Cover/Hal/Cog; No-positive discriminative F1 and overall accuracy; question/image counts differ | [v2 body](https://arxiv.org/pdf/2311.07397v2), [author implementation](https://github.com/junyangwang0410/AMBER); scripts Apache-2.0, original-image conditions retained |
| VCD protocol | Three 7B backbones; COCO/A-OKVQA/GQA×500 images×6 questions×three schemes=27000 questions | Original/Gaussian-distorted images share the text prefix and retain benchmark annotations | Both methods directly sample; five-run mean/SD; alpha 1, beta 0.1, gamma 0.1; budget both visual forwards | [CVPR2024 body](https://openaccess.thecvf.com/content/CVPR2024/papers/Leng_Mitigating_Object_Hallucinations_in_Large_Vision-Language_Models_through_Visual_Contrastive_CVPR_2024_paper.pdf); author scripts Apache-2.0; original benchmark conditions apply |
| OPERA protocol | Four 7B backbones; 500 COCO val2014 images, output caps 64/512 | Matched beam-search baseline; distinguish text-context VG judges from image-input GPT-4V judges | Beam 5, candidates 5, sigma 50, alpha 1, rollback limit 5, trigger 15; quote main-table S/I labels | [arXivv3](https://arxiv.org/pdf/2311.17911v3), [author implementation](https://github.com/shikiw/OPERA); code MIT; benchmark conditions apply separately |

## Development from metrics to interventions

CHAIR in 2018 shows that caption-similarity optimization can accompany worse object factuality: TopDown CIDEr 107.6→117.2 while CHAIR-S 8.4→13.6. POPE, first submitted 2023-05, makes absent-object sampling explicit. M-HalDetect, first submitted 2023-08, localizes spans and uses them for preference optimization. AMBER, VCD and OPERA, first submitted 2023-11, develop multi-dimensional evaluation, visual-counterfactual prediction and generation control. Separate first submission, read version and conference year. M-HalDetect’s formal publication date is 2024-03-24; POPE’s proceedings month is 2023-12; CHAIR’s proceedings month range spans 2018-10 through 11.

## Executable common protocols

For object presence, fix truth source, vocabulary and negative sampling, then report confusion matrices and the positive Yes/No class. For open descriptions, fix image, prompt, output cap and decoding, and report mention error, erroneous-response fraction, coverage and realized length together. Clear-image selection and restricted object vocabularies define scope. Attribute, relation, OCR and temporal errors require their corresponding annotations.

For preference training, preserve image-group splits and ablate analysis-neutral versus analysis-negative labels. Place best-of-n candidates, lengths and reward-model cost in the inference budget. Match sampling or beam search when comparing VCD and OPERA, then count visual branches, candidate probes, rollback and wall time. OPERA v3 Section 4.2 has a formula/table-label conflict; explicitly identify numerical quotes as Table 1/2 S/I results.
