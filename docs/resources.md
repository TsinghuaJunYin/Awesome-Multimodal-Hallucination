# Versions and author resources

[Return to the catalogue](../README.md)

Paper/PDF links identify original publishers or authors. Code links identify implementations associated with the paper. Describe their supplied interfaces and modules,and distinguish same-name baselines,general frameworks and presentation templates.

Record first preprints,read versions,formal publications and acceptances separately. A conference date or proceedings month does not establish an arXiv submission date. ICML event dates and PMLR page dates can differ. Use source-specific main-track,Findings,journal and acceptance labels.

Formal metadata and paper bylines or titles can differ;retain those version distinctions in individual records. Author entrypoints identify specific modules,interfaces and fixed versions. Follow the author project for data,models,environments and licensing.

For hallucination metrics,record object mentions versus erroneous responses,class prevalence,output coverage,human/model judges,abstention and budgets. Retrieved pages,stable answers and high confidence alone do not certify sufficient evidence.

## Author-code license declarations

The table records license names and notice files accompanying the listed author-code revisions. Papers, datasets and models retain their respective resource terms.

| Work and code | Fixed revision | License name | Notice files and attribution |
| --- | --- | --- | --- |
| [MAD](https://openaccess.thecvf.com/content/CVPR2026/html/Chung_MAD_Modality-Adaptive_Decoding_for_Mitigating_Cross-Modal_Hallucinations_in_Multimodal_Large_CVPR_2026_paper.html) · [Code](https://github.com/top-yun/MAD) | `e6f5072fcc81cfa8946b427b903f840ea8437646` | Apache-2.0 | `LICENSE` |
| [CGVR](https://aclanthology.org/2026.aacl-long.197/) · [Code](https://github.com/dhr1698/CGVR) | `befc9e16a7d496dc7ebc80f69e5a72e1ce0f46d9` | Apache-2.0 | `LICENSE` |
| [PAS](https://openaccess.thecvf.com/content/CVPR2026/html/Hoang_PAS_Prelim_Attention_Score_for_Detecting_Object_Hallucinations_in_Large_CVPR_2026_paper.html) · [Code](https://github.com/lanl/pas) | `28bedb6f0caf1f373336d9a55a2dc2b6c5396466` | BSD-3-Clause | `LICENSE`; Triad National Security, LLC |
| [InsLen](https://proceedings.mlr.press/v306/lai26e.html) · [Code](https://github.com/Fraserlairh/Instruction-Lens-Score) | `c8506b259b4cd46f9656fbe1641b9a69b24a8f5e` | MIT | `LICENSE`; Fraser-Lai |
| [GIFT](https://proceedings.mlr.press/v306/qi26m.html) · [Code](https://github.com/amazon-science/GIFT) | `e20b8a9a01320ee49f7d0a39e57962f352b84853` | CC-BY-NC-4.0 | `LICENSE; THIRD-PARTY-NOTICES`; Transformers: Apache-2.0 |
| [JAMES](https://arxiv.org/pdf/2612.04517v1) · [Code](https://github.com/aimagelab/JAMES) | `a098e5fcea2bc30743f778c2ee3a9ac0f447c0f1` | Apache-2.0 | `LICENSE; NOTICE`; Third-party attribution in NOTICE |
| [ZINA](https://arxiv.org/abs/2506.13130) · [Code](https://github.com/YuigaWada/ZINA) | `de612c5d353e6db4462d180071dd74c049ba1826` | Clear BSD (BSD-3-Clause-Clear) | `LICENSE`; Yuiga Wada |

## Dataset access and versions

Resource update: 2026-12-12. Annotations, source images and training protocols have separate entries; resource dates and paper dates are recorded separately.

### [M-HalDetect](https://github.com/hendryx-scale/mhal-detect)

Span-level hallucination detection and fine-grained preference learning for image descriptions.

Image, question and InstructBLIP description → span labels with character start/end offsets. COCO 2014 validation images; four descriptions per image; ten human annotators; Accurate, Inaccurate, Analysis and ambiguous Unsure labels.

- Size and unit：4000 images and 16000 image–question–response samples.
- Splits and metrics：Image-level partition: training 3200 images/12800 responses; development 800 images/3200 responses. Span classification accuracy/F1; human-judged factual objective-word fraction; human evaluation on 50 images, rejection sampling with 16/64 generations. COCO validation images reduce overlap with COCO training images; pretraining exposure requires model-specific analysis.
- Access and component terms：Public author repository provides train_raw.json and val_raw.json; obtain images through their COCO source. Scale AI annotations use CC-BY-NC-4.0; original images retain Flickr terms, with the author referring to COCO image-use conditions.

[Paper](https://arxiv.org/pdf/2308.06394v3) · [Annotation terms](https://github.com/hendryx-scale/mhal-detect/blob/main/LICENSE.md)

### [FINER-CompreCap](https://huggingface.co/datasets/xiaorui638/finer-comprecap)

Fine-grained paired positive/negative visual question answering evaluation.

Image, question and five choices → answer index; positive and negative questions form a pair. CompreCap images and captions; multi-object, multi-attribute, multi-relation and WH questions; model construction with human filtering.

- Size and unit：Four semantic subsets; the multi-attribute page displays approximately 3.34k question rows.
- Splits and metrics：The four page splits are semantic subsets; distinguish train/development/test partitions in each experiment. Both answers must be correct for paired accuracy; independent random five-choice answers yield 4% paired accuracy and 20% single-question accuracy. FINER-Tuning reports excluding COCO and DOCCI training images; control model pretraining and source-family overlap separately.
- Access and component terms：Author project links to the public Hugging Face dataset page; fields include image, qtype, question, choice1–5, gt_index, image_filename and subset.

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiao_FINER_MLLMs_Hallucinate_under_Fine-grained_Negative_Queries_CVPR_2026_paper.pdf) · [Author project](https://explainableml.github.io/finer-project/)

### [FINER-Tuning data](https://huggingface.co/datasets/xiaorui638/FINER-Tuning-data)

DPO preference training on fine-grained positive/negative queries.

Image references, conversations, chosen, rejected and meta → preference-training examples. Pixmo long captions; Phi-4-14B constructs object/attribute/relation/WH positive and negative queries with accepted/rejected answers.

- Size and unit：Released train page shows approximately 1.66M rows; paper experiments use at most 160000 preference tuples per run.
- Splits and metrics：One released train split; meta includes shard, row_idx, qa_type and polarity. Paper uses LoRA-DPO, beta=0.1 and one epoch; subset ablations hold training size at 160000 examples. Authors report excluding COCO and DOCCI training images; count rows, unique images and experimental preference tuples separately.
- Access and component terms：Author project links to the public Hugging Face dataset page; images stores image references to use with the corresponding image-source mapping.

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiao_FINER_MLLMs_Hallucinate_under_Fine-grained_Negative_Queries_CVPR_2026_paper.pdf) · [Author project](https://explainableml.github.io/finer-project/)

[Machine-readable resource fields: JSON](../data/dataset-access.json) · [CSV](../data/dataset-access.csv)

## Evaluation protocols and data releases

### [CHAIR / COCO evaluation](https://github.com/LisaAnne/Hallucination)

Object hallucination measurement in image captions. Generated captions and COCO instance labels/reference captions → CHAIR-I and CHAIR-S.

Union of COCO object labels and reference-caption objects, mapped to 80 object classes.

- Size and unit：Karpathy, Robust and Novel Object protocols use their respective image partitions; captions and object mentions have separate denominators.
- Partitions and use：Preserve the original protocol partitions; label later settings such as random 500-image evaluation separately. Author repository provides CHAIR and table/figure analysis entrypoints; use COCO instance annotations and reference captions.
- Metrics and grouping：CHAIR-I counts object mentions and CHAIR-S counts affected captions; the original main table uses beam=5. Compare Robust composition and Novel Object generalization separately; retain the NBT detector exposure condition for Robust images.
- Resource terms：Author README declares BSD 2-Clause for code; COCO images and annotations retain their source terms.

[Paper](https://aclanthology.org/D18-1437.pdf)

### [AMBER](https://github.com/junyangwang0410/AMBER)

Generative captions and existence, attribute and contact-relation discrimination. Image and generative/discriminative query → caption or Yes/No response, scored by task.

Human-curated everyday images with object, attribute, contact-relation and likely absent-object annotations.

- Size and unit：1004 images; generative response IDs 1–1004 and discriminative response IDs 1005–15220.
- Partitions and use：query_generative and query_discriminative separate tasks; de/da/dr denote existence, attribute and relation dimensions. Author repository lists the data directory and task-specific query files; align responses by id and evaluation dimension.
- Metrics and grouping：Generative CHAIR/Cover/Hal/Cog; discriminative precision/recall/F1 treat No as positive; distinguish response macro-averages from token pooling. Compare task dimensions on the shared image collection; record image provenance and model pretraining exposure separately.
- Resource terms：Repository declares Apache-2.0 for code; record dataset and image terms separately.

[Paper](https://arxiv.org/pdf/2311.07397v2)

### [LIVE / MAP](https://huggingface.co/datasets/Tong613/LIVE-multi-image-bench)

Multi-image hallucination evaluation across contexts and target subsets. All four input images and a target-subset question → Yes/No; one JSON record contains positive and negative questions.

COCO val2014 images; similar UIC and diverse DIC scenes; caption graphs and LLM-generated factual/counterfactual queries.

- Size and unit：Paper v1: 1871 images, 488 scenes (242 UIC/246 DIC), 42038 binary QA triplets; count JSON records and individual questions separately.
- Partitions and use：Release main contains three JSON files; more_images_ablation contains six files for 5–10 images; new_format_ablation contains three QA formats; platform train is a storage label. Use the main directory on the author dataset page; retain image_id, type, qtype and paired questions, with COCO image-ID mapping.
- Metrics and grouping：MAP averages subsets within each granularity, then equally averages TI1–TI4; qtype value 13 encodes target images 1 and 3 and has granularity 2. Control reuse by source image and scene; report main four-image MAP, 5–10 image extensions and QA-format extensions separately.
- Resource terms：Dataset card declares MIT; COCO source images retain their terms; fixed data revision ca31ff64944a91f5bc7ac887eb43bbe2308048c2.

[Paper](https://arxiv.org/pdf/2611.35892v1) · [Data revision](https://huggingface.co/datasets/Tong613/LIVE-multi-image-bench/commit/ca31ff64944a91f5bc7ac887eb43bbe2308048c2) · [Author project](https://github.com/Master-PLC/LIVE)

[Resource fields: JSON](../data/dataset-access.json) · [CSV](../data/dataset-access.csv)

## Annotations, pairing and metric versions

### [Overthinking Score](https://github.com/abinshoby/overthinking)

Hallucinated object-token detection with cross-layer feature training. Image, description and grounded_tokens/hallucinated_tokens annotations → token features and binary predictions.

Paper uses 4000 COCO val2014 images with GPT-4o object-word labels; release directories separate LLaVA-1.5, Qwen3 and Gemma.

- Size and unit：4000 counts paper source images; a feature CSV row represents an image, token and position.
- Partitions and access：Paper uses 90% training/10% test; README separately describes a 10% validation holdout within training data. Author data directories document model-specific train/test JSONL with image_id, image, description, grounded_tokens, hallucinated_tokens, annotations and captions.
- Metrics and grouping：Accuracy, macro-F1, AUC, AP and per-class precision/recall/F1; images, generated tokens and feature rows use separate denominators. Preserve image_id groups and separate outer testing from internal model/threshold selection; compare model transfer and AMBER under their respective protocols.
- Resource terms：Author README limits the project to research use and refers to the respective model and COCO resource licenses.

[Paper](https://openaccess.thecvf.com/content/CVPR2026F/papers/Shoby_Overthinking_Causes_Hallucination_Tracing_Confounder_Propagation_in_Vision_Language_Models_CVPRF_2026_paper.pdf)

### [CDH-Bench](https://huggingface.co/datasets/cks19999/CDH-Bench)

Paired diagnosis of counterfactual images and commonsense controls. CS/CF image pair with binary/multiple-choice queries → condition-specific accuracy and error types.

Counting, attribute and relation anomalies; paper v2 designs 300 image pairs with two image conditions and two question formats.

- Size and unit：Paper design: 1200 condition–format instances; HF viewer: 600 image rows and 300 Pair labels; resource README: 128 pairs.
- Partitions and access：Platform train labels the image release; report paired conditions, question formats and actual valid-output denominators separately. Author HF page provides an imagefolder view and data/benchmark.jsonl schema; pair_id, direct_qa and multiple_choice bind queries to condition-specific gold answers.
- Metrics and grouping：Paper v2: CFAD=CS-Acc−CF-Acc; CCR=commonsense-aligned CF errors/all CF errors. Resource README defines Gap as absolute difference and names CCR as paired CS/CF correctness. Bind CS/CF with pair_id; analyze synthesis conditions, categories and model exposure separately, and identify the paper version and data revision.
- Resource terms：Dataset card declares MIT; fixed revision 8524bba2aad1d7ff78315397466353cf36f21e07; retain corresponding image-source and generation-resource terms.

[Paper](https://arxiv.org/pdf/2603.27982v2) · [Data revision](https://huggingface.co/datasets/cks19999/CDH-Bench/commit/8524bba2aad1d7ff78315397466353cf36f21e07)

### [PVFH-Bench](https://github.com/NEUIR/PVFH-Bench)

Diagnosis of confusable absent objects and false-premise acceptance. COCO image, true/absent object pair and four query types → existence judgment or premise rejection.

258 validated COCO val2014 image/object pairs; Vanilla, Visual Fixation, False Premise and Core PVFH.

- Size and unit：258 images/object pairs, 258 questions per subset and 1032 evaluation instances; a shared record stores four question types.
- Partitions and access：Four subsets align by source_image and object pair; the release filename is my_merged.json. Author README documents data/benchmark/my_merged.json; map source_image to original COCO image basenames.
- Metrics and grouping：Existence and relation queries have distinct expected responses; false-premise relation queries require premise rejection; report four subset accuracies. Preserve image/object-pair groups; fix the image pool and seed for rebuilding, and record released versus regenerated samples separately.
- Resource terms：Author project declares MIT; COCO source images retain their source terms.

[Paper](https://arxiv.org/pdf/2610.14635v1)

[Resource fields: JSON](../data/dataset-access.json) · [CSV](../data/dataset-access.csv)

## Paired conditions, judgment labels and provenance

### [DocHallu v1](https://huggingface.co/datasets/IB99/DocHallu)

Perceptual hallucination evaluation on original and damaged documents. Original/damaged images with the same task query → model responses, condition-specific gold answers and human judgments.

MER, KIE and DVQA tasks; release separates dataset.jsonl, eval_bundle.jsonl and sample-by-model human-judgment aggregates.

- Size and unit：2671 paired task samples=1469 MER+283 KIE+919 DVQA; count task samples, source documents and sample-by-model judgments separately.
- Partitions and access：Dataset page exposes test; dataset.jsonl contains benchmark fields and eval_bundle.jsonl additionally contains predictions/judgments; retain character IDs as strings. Author page lists DVQA-Hallu/KIE-Hallu/MER-Hallu and annotations; join original/damaged image paths using the original id.
- Metrics and grouping：Aggregate by task, original/damaged condition and model; preserve null in damaged gold answers separately from empty strings and explicit abstention. Use task queries and corresponding images as model input; gold answers, prior model predictions and human judgments support scoring alignment; group damage variants by source document.
- Resource terms：Dataset card declares CC-BY-4.0; authors separately describe upstream WildReceipt, DocVQA, OCR-Bench and OCR-tool conditions.

[Paper](https://aclanthology.org/2026.findings-acl.1237.pdf) · [Data revision](https://huggingface.co/datasets/IB99/DocHallu/commit/62bc7a96beef7ccf07ff950049fa4eb0b78fa8b0)

### [ACPO modality-grounding captions](https://github.com/amibaid/ACPO)

Modality-specific captioning and audio-swap sensitivity in audio-visual models. Both video and audio with separate hearing/seeing prompts → comparison with audio_caption/video_caption references.

400 AVHBench source videos with one audio-swapped counterpart each; eval_manifest and split_captions, selected_videos, swap_pairs track provenance.

- Size and unit：400 original+400 swapped=800 condition clips; two caption prompts per clip; count source video_id, donor_id and derived clips separately.
- Partitions and access：800 eval_manifest rows; three additional files each have 400 rows for modality captions, source selection and swap recipes. Author data/README documents video_id, video_type, audio_caption, video_caption and donor_id in the manifest.
- Metrics and grouping：Compare audio/visual caption faithfulness and changes after audio swaps separately; preference pairs, source videos and caption calls have separate budgets. Track derived relations with video_id and donor_id; use the same dual-modality input for both prompts; record 5000 VALOR training clips separately from this evaluation source.
- Resource terms：Authors explicitly license captions and swap recipes under Apache-2.0; media retain AVHBench terms and training provenance additionally involves VALOR.

[Paper](https://arxiv.org/pdf/2604.14129v2) · [Data schema](https://github.com/amibaid/ACPO/blob/main/data/README.md)

### [CAS context-conflict records](https://github.com/wss7/CAS)

Fitting directions for visual/parametric and visual/textual context conflicts. VFV or symmetric MRV conflict records → concept-grouped direction fits and independent strength calibration.

VFV counterfactual-image records and symmetric visual-text MRV conflicts; release README identifies three condition JSONL files.

- Size and unit：161 records=51 VFV+55 MRV direction A+55 MRV direction B; each of 55 symmetric pairs appears in both directions.
- Partitions and access：Five-fold concept-grouped cross-validation for direction fitting; separate strength calibration, fit records and position-prior captions. Author entry documents data/cond1_cf_image.jsonl, cond3a_visA_txtB.jsonl and cond3b_visB_txtA.jsonl with their conditions.
- Metrics and grouping：Ridge lambda=1.0, raw logit differences and weak-signal threshold 0.1; distinguish 161 fit records from 500 prior captions. Group mirrored A/B directions by concept; the shared position prior uses 500 independent LLaVA-CHAIR calibration captions.

[Paper](https://aclanthology.org/2026.findings-emnlp.1156.pdf)

### [HALP-Bench](https://github.com/Zesearch/HALP)

Pre-generation hallucination-risk probing from internal representations. Source VQA, image and pre-generation model representations → model-specific hallucination-risk labels.

Six sources: AMBER, HaloQuest, POPE, MME, HallusionBench, MathVista; FInal_CSV_Hallucination organizes manually reviewed CSVs by eight models.

- Size and unit：10000 source VQA=3926+2784+1230+885+617+558; keep eight model-label files indexed by QA and model.
- Partitions and access：Paper uses question-type-stratified 80/20 training/validation with seed 42; link model labels separately to input QA. Author entry lists eight model-specific manually_reviewed.csv files; align outputs and human labels through source QA/image mappings.
- Metrics and grouping：Report AUROC and threshold operating points by model, VF/VT/QT and layer; separate feature-extraction and probe-training costs. Retain source dataset, image and QA identifiers; labels for the same question across models are related, and partition checks follow each experiment.
- Resource terms：Repository declares MIT for code; retain the respective six-source image, QA and annotation terms.

[Paper](https://aclanthology.org/2026.eacl-long.287.pdf)

[Resource fields: JSON](../data/dataset-access.json) · [CSV](../data/dataset-access.csv)

## Counting videos, captions and motion pairs

### [ELV-Halluc evaluation](https://huggingface.co/datasets/HLSv/ELV-Halluc)

Binary and paired evaluation of semantic aggregation hallucination in long videos. Source video and GT/in-video/out-video caption questions → Yes/No and two paired accuracies.

Two triplets per aspect across four aspects per video; each triplet contains one GT and two negative captions.

- Size and unit：200 test videos×8 triplets×3 questions=4800 questions; reuse each GT response in an in-video and an out-video pair, forming 3200 pairs.
- Partitions and access：Select ELV_Halluc.jsonl for evaluation; platform train labels release storage; keep the 148 training videos separate by source video. Author HF page lists evaluation and preference JSONL separately; align responses with source-video mappings and original file order.
- Metrics and grouping：Paired correctness requires Yes on GT and No on its negative; report InAcc, OutAcc and GT acceptance separately, with SAH=(OutAcc−InAcc)/(1−InAcc). Join captions by video id, part_id, aspect and caption_type; group time regions and reused GT responses by source video.
- Resource terms：Dataset card declares CC-BY-NC-SA-4.0; source videos retain their respective source terms.

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_ELV-Halluc_Benchmarking_Semantic_Aggregation_Hallucinations_in_Video_Understanding_CVPR_2026_paper.pdf) · [Revision source](https://huggingface.co/datasets/HLSv/ELV-Halluc/tree/main)

### [ELV-Halluc DPO](https://huggingface.co/datasets/HLSv/ELV-Halluc)

Preference training with in-video and out-video negative captions. messages, rejected_response and videos → DPO preference records organized by negative source.

Paper partitions 348 source videos into 200 test/148 training videos and constructs two negative-caption preference types.

- Size and unit：Approximately 8000 preference pairs=4000 in-video+4000 out-video; count source videos, preference records and caption strings separately.
- Partitions and access：Select dpo_data.jsonl; in/out/combined define three training recipes with source-video separation from evaluation. Author entry lists 8k DPO data; page metadata provides messages, rejected_response and videos fields.
- Metrics and grouping：Paper compares three DPO recipes on Qwen2.5-VL-7B; report preference count, training epochs and evaluation-call budget separately. Group preferences derived from the same video/time region; distinguish training negative sources and test negative categories.
- Resource terms：Dataset card declares CC-BY-NC-SA-4.0; retain source video and model-use conditions.

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_ELV-Halluc_Benchmarking_Semantic_Aggregation_Hallucinations_in_Video_Understanding_CVPR_2026_paper.pdf) · [Revision source](https://huggingface.co/datasets/HLSv/ELV-Halluc/tree/main)

### [MotionHalluc](https://github.com/Leocoding0971/MotionHalluc)

Fine-grained motion correction and hallucination diagnosis on query/reference videos. Motion-video pair and corrective instruction → directional, attributional and temporal judgments; PPV adds motion measurements and verification.

Fit3D exercise motions; associate original video-pair annotations, corrective instructions and keyframes through the same pair.

- Size and unit：553 video pairs, 891 instructions/1782 timestamps;624 DH+600 AH+316 TH=1540 QA; count pairs, instructions and questions separately.
- Partitions and access：Author directory separates DH, AH1, AH2, TH and annotation.json; retain links between source videos/actions and swapped directions. Author repository points to Fit3D access and the pair manifest; PPV accepts T×22×3 motion arrays and video-only base uses its own setting.
- Metrics and grouping：Equally macro-average DH/AH/TH tasks; report both DH swap directions; compare 4 FPS and model-specific decoding/repetition conditions. Separate reconstructed deployment motion, GT-motion diagnostics and leave-one-action-out settings; group repeated questions from the same video pair.
- Resource terms：Fit3D videos/motion follow its official access process and terms; authors declare CC-BY-NC-4.0 specifically for paper text and original figures.

[Paper](https://arxiv.org/pdf/2606.23061v2)

[Resource fields: JSON](../data/dataset-access.json) · [CSV](../data/dataset-access.csv)

## VCD's pinned sampling hook

Resource update: 2026-12-12. The author's [pinned sampling implementation](https://raw.githubusercontent.com/DAMO-NLP-SG/VCD/d6568ff81b8fd306a49e630df44f2db5c2300191/vcd_utils/vcd_sample.py) runs image-conditioned and distorted-image passes when the caller supplies `images_cd`. It combines logits as `(1+α)·z_image−α·z_distorted`. Candidate filtering uses the image-conditioned logits, retaining `z_image ≥ max(z_image)+log(β)`, before logits processors, warpers and softmax multinomial sampling. The helper defaults are `α=0.5` and `β=0.1`; callers can override them, so comparisons should record the actual arguments, distortion construction and decoding configuration.

The two branches update their generation caches separately. `evolve_vcd_sampling()` registers both `GenerationMixin.sample` and `_sample`. Implementation comparisons can check the model's distorted-image input adapter, filtering order, sampler and two-forward-pass budget per step. The [Apache-2.0 license text](https://raw.githubusercontent.com/DAMO-NLP-SG/VCD/d6568ff81b8fd306a49e630df44f2db5c2300191/LICENSE) is associated with this pinned revision.

## Research-use conditions and component roles

The [ARM-Thinker author README](https://github.com/InternLM/ARM-Thinker) declares code and data for research use under CC-BY-NC 4.0 and links OpenAI's terms of use. It describes the `arm_agent` loop, `sft_scripts` cold-start entry points, and Verl tools and reward callbacks separately. Recipe comparisons can record model interfaces, SFT/GRPO stages and tool budgets individually. Upstream frameworks, models and datasets retain their source conditions.

[FINER's training directory](https://github.com/ExplainableML/finer/tree/main/train) separates LlamaFactory, training-data generation and sampling. The nested framework directory lists four training entry points for InternVL3.5 at8B/14B, LLaVA-1.6 at7B and Qwen2.5-VL. Comparisons can align the backbone, data construction and task configuration.

The [KnowDR-REC author examples](https://github.com/LetItBe12345/KnowDR-REC) label source-QA fields with Apache-2.0 for ComplexWebQuestions and CC-BY-SA4.0 for HotpotQA. Resource records can distinguish the conditions for source question text, images, annotations and evaluation implementations.
