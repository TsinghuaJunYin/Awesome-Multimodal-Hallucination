# Awesome Multimodal Hallucination

Research on grounded detection, editing and generation control in vision-language models. Compare information access, prediction units, decoding budgets and coverage under matched protocols.


[![Connect visual confidence, reasoning confidence and correctness calibration](assets/figures/vl-calibration-fig-02.png)](assets/figures/vl-calibration-fig-02.png)

**Connect visual confidence, reasoning confidence and correctness calibration.** VL-Calibration retains decoupled confidence inference, intrinsic visual-certainty estimation and GRPO training. Visual confidence targets visual certainty; holistic confidence targets answer correctness, with token reweighting tracked separately. Compare proxies, calibration metrics, task quality and training costs together.

Figure 2 · Wenyi Xiao et al. · [Paper](https://aclanthology.org/2026.acl-long.2074/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


**Research resources:** [Data and metrics](#data-and-metrics) · [Author code and resources](#code-and-resources) · [Figure credits](docs/figure-credits.md)

## News

- **2026-12-11 (resource index update)**: [OmniVCHall / TriCD](https://proceedings.mlr.press/v306/xing26h.html) defines compositional questions through minimal sufficient sets of evidence types. Its formal protocol distinguishes Bernoulli tool training from cumulative-probability inference, specifies windowed-magnitude motion gating and reports three-path latency of 3.89→9.12s on the same A6000.

- **2026-12-11 (resource index update)**: The [fixed ZINA inference entrypoint](https://github.com/YuigaWada/ZINA/blob/de612c5d353e6db4462d180071dd74c049ba1826/zina.py) connects span detection, boundary matching and sequential editing; each surviving edit candidate receives a separate generation call, making candidate count an explicit comparison budget.

- **2026-12-11**: Added [VL-Calibration](https://aclanthology.org/2026.acl-long.2074/) with visual/reasoning confidence decomposition, masked-image KL–entropy supervision and token-advantage reweighting, separating proxy detection, probability calibration, generation budgets and benchmark-specific exceptions.

- **2026-12-11**: Added [VGMED / VGRefine](https://proceedings.iclr.cc/paper_files/paper/2026/hash/999a7fa10ed25ce8b836b14ff003ad50-Abstract-Conference.html) as medical-grounding background, covering AR, uniform-box KL/JS, cross-domain head ranking, clinician heatmap preference and VQA protocols.

- **2026-12-11**: Added [FREAK](https://proceedings.iclr.cc/paper_files/paper/2026/hash/51c06741bacd0987a9f1ed9dc243b4db-Abstract-Conference.html) and its [data entry](https://huggingface.co/datasets/hansQAQ/FREAK), covering fine-grained counter-commonsense edits, image/question/permutation units, three error classes, judge prompts and reasoning-prefix comparison protocols.

- **2026-12-11**: Added [AGE](https://proceedings.iclr.cc/paper_files/paper/2026/hash/48d467d310502791a97d05d1631c5b0f-Abstract-Conference.html) with noun-label supervision, layer-specific visual/text aggregation and fixed/dynamic/online comparisons, separating generation budgets, degenerate outputs and cross-paper baseline conditions.

- **2026-12-11**: Added [DSCR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5616112a0120c15bf7d47a6bccc21bc3-Abstract-Conference.html) with depth/spatial KV mixing, Key/Value ablations and a depth mini-benchmark, retaining object recall, capability subcategories and full inference costs including depth estimation.

- **2026-12-11**: Added [CADMP](https://arxiv.org/abs/2609.02028) with adjacent-layer KL drift, pre-peak masking, same-token verification, image-grouped splitting, cross-domain transfer and full-trajectory ablations.

- **2026-12-11**: Added [JAMES](https://arxiv.org/pdf/2612.04517v1) with visual-source/response-target Jacobian lenses, cross-domain mention detection and author implementation entry points for vocabulary evidence and classification.

- **2026-12-11**: Added [MDAS](https://arxiv.org/pdf/2612.10491v1) with modality-specific PCA directions, input gating and AVH/DVD protocol comparisons, separating the denominators of peer agreement, reference support and insertion rate.

- **2026-12-11 · Audio-video counterfactual protocols:** [OmniVCHall/TriCD](https://proceedings.mlr.press/v306/xing26h.html) now links to its ICML 2026 record; [ACPO](https://vision.cs.utexas.edu/projects/acpo/) and [VidPair-Halluc](https://eccv.ecva.net/virtual/2026/poster/5290) link to ECCV 2026 records. They test spatiotemporal compositions, audio-swap attribution/sensitivity and foreground changes under similar backgrounds. Report controller training, modality inputs and paired scoring units separately.

- **2026-12-11 · Counterfactual tool evidence:** [PriVE-Bench and PriVE-Tools](https://aclanthology.org/2026.emnlp-main.760.pdf) add tool comparisons with fixed questions, rubrics and evidence-valid subsets, jointly reporting Acc, PFER and Other. Source-image reuse, multiple edits and medical subsampling have separate units; changes in uncertainty accompany tool comparisons.

- **2026-12-11 · Event verification and frame budgets:** [VidOmni-Bench](https://arxiv.org/abs/2609.21521v1) adds incorrect-sentence positives, metrics macro-averaged over video–caption pairs and separate frame budgets for caption generation and verification. Audio effects differ between Gemini and SALMONN; source-matched verification and cross-model OR ensembles require their respective configurations.

- **2026-12-11**: Added [Re3Cap](https://aclanthology.org/2026.emnlp-main.2117/) with image/caption retrieval consensus, refinement rollouts and decoupled PPO; retain absolute relation-QA gains and the scope of retrieval proxies.

- **2026-12-11**: Added [Hidden-Instability](https://aclanthology.org/2026.emnlp-main.1803/) with IFR/IV, representation probes and directional POPE errors, separating semantic-overlay instruction injection from text-free geometry.

- **2026-12-11**: Added [PROVENA-MED](https://aclanthology.org/2026.emnlp-main.2393.pdf) with typed clinical citations, W/M attribution and interactive budgets; report ID formatting, support and coverage together, separating finding-level removal from raw-image conditions.

- **2026-12-11**: Added [Medical-DEPO](https://aclanthology.org/2026.acl-long.1200/) with medical evidence perturbation and epoch-wise negative refresh; compare open Recall, closed accuracy and clinical report-semantic metrics in their respective units.

- **2026-12-11**: Added [VL-MDR](https://aclanthology.org/2026.acl-long.906.pdf) with task-dependent dimension selection, preference scoring and the downstream DPO protocol; distinguish dimension tags, preference pairs and MMHal judge scores.

- **2026-12-11**: Added [CACD](https://aclanthology.org/2026.emnlp-main.2072/) full-sequence neighbor scoring, dynamic commitment and model-specific calibration. Compare object hallucination and coverage alongside NFE, measured speed and peak memory.

- **2026-12-11**: Added [MIRROR/ReflectV](https://aclanthology.org/2026.emnlp-main.2008/) region-verification loops and multi-turn training protocols. Interpret correction transitions within the triggered subset, alongside localization failures, stopping decisions and additional inference cost.

- **2026-12-11**: Added [Perception Magnifier](https://aclanthology.org/2026.acl-long.2059/) attention-guided resampling and pinned author-source entry points. Compare QA versus token-wise paths, full iterative cost and shape/size distortion, retaining changes in MME cognition subtasks.

- **2026-12-11**: Added [INFACT](https://aclanthology.org/2026.acl-long.2062/) paired video diagnostics. Separate label-preserving RR on Base-correct items from TSS on order-sensitive items, alongside human label-validity audits, misleading-caption subtypes and frame-sampling ablations.

- **2026-12-11**: Added [QUACK](https://aclanthology.org/2026.emnlp-main.687/) replayable-trajectory and statement-audit protocols. Separate Goose spatial errors, Duck strategic falsehoods and accusation evidence sources; retain spatial-rate changes under image ablation/extractor swaps and compare intervals using shared seed clusters.

- **2026-12-10**: Updated the paired-QA and PEP-MEK protocols for [EmotionHallucer](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a80546907c520409ce3c0e226c1f7e5f-Abstract-Conference.html). Separate knowledge from multimodal emotion perception; retain each Table4 joint-accuracy gain alongside Basic declines, and account for Table7 inference costs by stage.

- **2026-12-10**: Added [PostAlign](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7f52f6b8f107931127eefe15429ee278-Abstract-Conference.html) LOC grounding, REJ rejection and SIMPLE/COMPLEX rationale routing, separating shared supervision, answer-mask consistency and constructed difficulty diagnostics.

- **2026-12-10**: Added [Cat-PO](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b8bad5b0cc42e1ca0d47760e0d9f9449-Abstract-Conference.html) global/local/semantic token-weighted DPO and full-vocabulary KL analysis, separating static weights, training time and one-time precomputation costs.

- **2026-12-10**: Added [HaloProbe](https://proceedings.mlr.press/v306/zohrabi26a.html) conditional-balancing/prior analysis, including position/first-occurrence strata, correct-positive detection, cross-paper populations, candidate selection and GPT editing budgets.

- **2026-12-10**: Added [GIFT](https://proceedings.mlr.press/v306/qi26m.html) query-attention shifts, fixed saliency maps and joint visual/query reweighting, with separate formal/source gain definitions, POPE/MME tuning reuse and fixed-output-length latency settings.

- **2026-12-10**: Added [InsLen](https://proceedings.mlr.press/v306/lai26e.html) instruction-representation detection: calibrate local image scores with instruction object confidence and aggregate high-confidence instruction states for context consistency. Separate object ranking, truth-positive AUPR, prompt-dependent generation prevalence and source weight settings.

- **2026-12-10**: Added [IC-VCO](https://proceedings.mlr.press/v306/deng26z.html) shared-context visual preferences: compare responses with a fixed image sequence and target anchor, then distill through dual gates into single-image training. Cover localized edits, relation representation, macro-averaging and position-bias diagnostics.

- **2026-12-10**: Added [SCPO](https://proceedings.mlr.press/v306/li26ie.html) semantic curricula and staged reference refresh: rank preferences using entropy, CLIP similarity and patch structure, then combine textual/visual and symmetric objectives. Track coverage, hallucination and capability tradeoffs across stages.

- **2026-12-10**: Added [IRIS](https://proceedings.mlr.press/v306/li26ic.html) two-reference iterative preferences: after SFT warm-up, score candidates against a predecessor policy, then optimize against the frozen sampler. Record reference-answer restoration, negative images, and separate curation/training budgets.

- **2026-12-10**: Added [MEDA](https://proceedings.mlr.press/v306/wang26fr.html) manifestation/principle vector editing and cross-dataset protocols, separating offline labeled preparation, MIMIC's two-subset averages, and medical-QA/report-generation metrics.

- **2026-12-10**: Added [MM-Snowball/CAVR](https://proceedings.mlr.press/v306/jiang26t.html) 6-turn visual-dialogue evaluation and intervention analysis. Pair trajectories for VFR and joint T3–T5 SRS, and distinguish the author's fixed-history protocol from T6 prompted repair.

- **2026-12-10**: Added [CASAL](https://proceedings.iclr.cc/paper_files/paper/2026/hash/11fa9df8d9c7260b04bbab1619d0a869-Abstract-Conference.html) visual-QA protocols and local representation training from ICLR 2026:10 labeled probes per input generate known/unknown residual targets with a frozen vision component. The WorldCuisines conditional non-abstention proxy changes 72.35→33.34 while known refusal changes 13.91→25.44; compare accuracy and coverage jointly.

- **2026-12-10**: Added [P2-DPO](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5cc19d8570ebe171ffad101fef1e4dde-Abstract-Conference.html) self-generated preference types, fixed-reference calibration and CLIP-based weights, separating filter precision/recall, changed generation contexts and AFR-selected populations while reporting backbone-specific hallucination results and preparation budgets.

- **2026-12-10**: Added [SHIELD](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cae31fa913f140b3126036cc474fd461-Abstract-Conference.html) visual-token weighting, noise-mean subtraction and adversarial contrast, with per-image caption/attack budgets, cumulative ablations, caption-corruption sensitivity and full-MME perception/cognition tradeoffs.

- **2026-12-10**: Added [DMAS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0480adaf62a918405a5e3b1031e0c056-Abstract-Conference.html) semantic retrieval and dual-direction activation steering, with supervised-bank preparation budgets, GQA adversarial ablations, CHAIR description/object denominators and negative-selection tradeoffs.

- **2026-12-10**: Added HART history-NLL detection with generated/category-token, position and unit-history controls, image bootstrap and conditional low-FPR results; updated PVFH’s formal EMNLP identity while retaining the fixed-v1 analysis source.

- **2026-12-10**: Added diffusion-VLM reliability protocols covering commit-step risk, frozen-weight decoding and 128/64-step budgets, with separate option-length/class-name conditions and the 1,988-image FairFace run unit.

- **2026-12-10**: Clarified LENS stability over 500 image–question pairs and five views per generated token, separating source samples, token labels and clinical-review subsets; specified target versus effective retention, tie-weight endpoints and proceedings/version conditions.

- **2026-12-10**: Expanded evaluation units, label sources and budgets; separated probe ranking, gate triggers and conditional success, with training/calibration/test splits and backbone-specific side effects.

- **2026-12-10**: Added comparisons of conditional success, matched-information controls, detector shortcuts and offline/online intervention costs; aligned shared-object PAS/IC results and evidence-source definitions.

- **2026-12-10**: Expanded document filtering, prefill risk probes, counterfactual videos and offline activation models; aligned object-group scoring, abstention coverage and calibration costs.

- **2026-12-10**: Expanded verifier/tool rewards, reference-relative preferences, pixel-mask hallucination and context/feature interventions; aligned supervision, metric denominators and two-forward schedules.

- **2026-12-10**: Expanded Korean uncertainty, knowledge-grounding audits, evidence-carrying action gates and head/activation interventions; aligned gold labels, candidate coverage and calibration costs.

- **2026-12-10**: Expanded atomic verification and cross-modal detection, with matched aggregator capacity, claim-level routing, decoding budgets and video-tool consistency controls.

- **2026-12-09**: [Internal-Signal Audit](https://arxiv.org/abs/2610.27041v2) and [RC-DPO](https://aclanthology.org/2026.emnlp-main.376/): Separate shared-object detector signals from reasoning-conditioned preferences for one answer;fix supervision,evidence routing and attention-control budgets.

- **2026-12-09**: [Focus Matters](https://arxiv.org/abs/2604.03556v2) and [MotionHalluc / PPV](https://arxiv.org/abs/2606.23061v2): Compare signed value-side effects with kinematic-query verification;retain pathway cancellation,ordered-preference objectives and task/QA aggregation.

- **2026-12-09**: [MedF2Route](https://aclanthology.org/2026.emnlp-main.1152/) and [EVIAMAD](https://aclanthology.org/2026.emnlp-main.1597/): Separate clinical triplet routing from localization-based reflection;report conditional coverage,crop evidence and calls,retaining group-revision/sign-reliability formula conditions.

- **2026-12-09**: [OmniHalluc-L / MPRC](https://aclanthology.org/2026.emnlp-main.882/) and [MVH-Bench / RSCD](https://aclanthology.org/2026.emnlp-main.1181/): Separate evidence existence from speaker/time and instance/view binding;report valid-pair coverage and distinguish preparation/generation costs for counterfactual preferences and source detection.

- **2026-12-09**: [LENS](https://aclanthology.org/2026.emnlp-main.88/) and [VGR](https://proceedings.mlr.press/v306/song26d.html): Compare semantics-preserving view stability with local-view revision using explicit scorers,drafts and revision budgets;retain distinct labels for reasoning/noisy preferences and multilingual human-written detection.

- **2026-12-09**: [VQ Routing Circuit](https://aclanthology.org/2026.emnlp-main.2005/) and [RVSD](https://aclanthology.org/2026.emnlp-main.2009/): Budget architecture gates and deferred visual retrieval by layer coordinates,residual interfaces and online calls;retain separate denominators for visible anomalies,answerability and abstention.

- **2026-12-09**: [YARD](https://aclanthology.org/2026.emnlp-main.298/) and [ClinHallu](https://aclanthology.org/2026.emnlp-main.247/): Separate shared-register branches from upstream-conditioned clinical diagnosis;retain final-block/vocabulary-trace configurations and report premise validity with conditional errors.

- **2026-12-09**: [3D-VCD](https://openaccess.thecvf.com/content/CVPR2026/html/Ogunleye_3D-VCD_Hallucination_Mitigation_in_3D-LLM_Embodied_Agents_through_Visual_Contrastive_CVPR_2026_paper.html) and [GLVAC](https://aclanthology.org/2026.emnlp-main.2272/): Record structured-3D perturbation coordinates and pre-softmax scaling interfaces before comparing analytic/dual-path interventions and matched-recall audits on configuration,coverage and cost.

- **2026-12-09**: [LTS-FS](https://openaccess.thecvf.com/content/CVPR2026/html/Dang_Locate-then-Sparsify_Attribution_Guided_Sparse_Strategy_for_Visual_Hallucination_Mitigation_CVPR_2026_paper.html) and [ELV-Halluc](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_ELV-Halluc_Benchmarking_Semantic_Aggregation_Hallucinations_in_Video_Understanding_CVPR_2026_paper.html): Separate equal-layer/equal-strength sparse steering from in/out-video negative pairs;report calibration,coverage and denominators while retaining patch-risk,diffusion and audiovisual counterfactual protocols.

- **2026-12-09**: [SADT / LLCC](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Same_Attention_Different_Truths_Put_Logit-Lens_over_Visual_Attention_to_CVPR_2026_paper.html) and [GHOST](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6b768359d0e8925164f61f381a748441-Abstract-Conference.html): Compare object-semantic readouts with target-absent active negatives using fixed labels,victim models and preparation budgets;retain separate interfaces for activation directions,saliency indices and cross-image preferences.

- **2026-12-09**: [FLB](https://openaccess.thecvf.com/content/CVPR2026/html/Ha_First_Logit_Boosting_Visual_Grounding_Method_to_Mitigate_Object_Hallucination_CVPR_2026_paper.html) and [ACPO](https://arxiv.org/abs/2604.14129): Separate first/history logits and generated-text attention from audio-swap preferences;itemize trainable modules,coverage and all inference branches.

- **2026-12-09**: [GUI-HalluBench](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Exposing_and_Evaluating_Hallucinations_for_GUI_Grounding_CVPR_2026_paper.html) and [Hallucination-as-Cue](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Understanding_the_Role_of_Hallucination_in_Reinforcement_Post-Training_of_Multimodal_CVPR_2026_paper.html): Evaluate GUI rejection separately from modality corruption under fixed answer rewards;retrieval and paired-video protocols jointly report accuracy,abstention,consistency and full call costs.

- **2026-12-09**: [HalluAudio](https://aclanthology.org/2026.acl-long.1797/) and [SVHalluc](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_SVHalluc_Benchmarking_Speech-Vision_Hallucination_in_Audio-Visual_Large_Language_Models_CVPR_2026_paper.html): Define audio errors,false refusals on valid tasks and speech-vision timing separately;budget judges,construction and inference for prompt-count heads,action-relation heads and history decoding.

- **2026-12-09**: [RUDDER](https://proceedings.mlr.press/v306/zou26e.html) and [VGR](https://proceedings.mlr.press/v306/song26d.html): Separate prefill residual-trust gates from post-draft diffusion revision;retain robust-erasure/prefix probes,multi-image MAP two-level averaging and multi-context content/cost conditions.

- **2026-12-09**: [Target-Binding](https://aclanthology.org/2026.emnlp-main.691/) and [Attention Never Lie](https://openaccess.thecvf.com/content/CVPR2026F/html/Zhao_Attention_Never_Lie_Visual_Attention_Defocus_Reveals_and_Rectifies_Hallucinations_CVPRF_2026_paper.html): Separate target-image support from window-level object risk using source-image splits,judges,candidates and preparation budgets;retain paired negative-query and early-evidence protocols separately.

- **2026-12-09**: [SGRS / LocoRE](https://proceedings.iclr.cc/paper_files/paper/2026/hash/196c8da9209b1977408d8771c4e7ee56-Abstract-Conference.html) and [PTI](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Prefill-Time_Intervention_for_Mitigating_Hallucination_in_Large_Vision-Language_Models_CVPR_2026_paper.html): Budget candidate/token gradients separately from one-shot prefill direction edits,and align extra visual branches for head gain,semantic guidance,cross-modal values and diffusion priors.

- **2026-12-09**: [Target-Binding](https://aclanthology.org/2026.emnlp-main.691/) and [SVHalluc](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_SVHalluc_Benchmarking_Speech-Vision_Hallucination_in_Audio-Visual_Large_Language_Models_CVPR_2026_paper.html): Distinguish binding from modality selection under target-image and audiovisual conditions;retain training trajectories,frame counts,calls and output lengths for temporal stitching and sampled detection.

- **2026-12-09**: [CHAIR](https://aclanthology.org/D18-1437/) and [AMBER](https://arxiv.org/abs/2311.07397v2): Separate object-mention and erroneous-caption generation metrics,and align POPE Yes-positive with AMBER No-positive F1;compare M-HalDetect label treatment,VCD sampling and OPERA rollback under explicit budgets.

- **2026-12-09**: [VIGOR](https://arxiv.org/abs/2611.05066) and [HALMES](https://arxiv.org/abs/2611.09957): Compare visual-gain commitment order with reference-assisted editing,KV smoothing and learned risk gates;retain official NeurIPS acceptance for HALMES and report coverage changes with extra forward costs.

- **2026-12-08**: Organized the initial 131 papers and 51 author-implementation entries by technical theme, preserving metric denominators, negative examples and cross-protocol conditions.

## Contents

- [Evaluation development,units and denominators](docs/evaluation-guide.md)
- [Topic comparisons](docs/comparisons.md)

- [Utility,failure and generalization comparisons](docs/comparative-findings.md)

- [Intervention timing,access and cost](docs/intervention-design.md)

- [Protocols,results and conditions](docs/protocol-comparison.md)
- [Paper timeline](docs/timeline.md)
- [Author implementations](docs/implementation.md)
- [Versions and resources](docs/resources.md)
- [Contributing](CONTRIBUTING.md)

- [Controlled evidence and abstention](docs/controlled-evidence.md)

- [Fine-grained diagnostic protocols](docs/diagnostic-protocols.md)

- [Inference interventions and budgets](docs/inference-interventions.md)

- [Evidence controls and experimental design](docs/evidence-control.md)

- [Benchmark foundations](docs/benchmark-foundations.md)

- [Research Insights](#research-insights)
- [Papers](#papers)
- [Paper analyses](docs/paper-notes.md)
- [Datasets, protocols and development](docs/grounding-control.md)
- [JSON](data/papers.json) · [CSV](data/papers.csv)

## Research Insights

### 1. Visual interventions: locate effects through position, geometry and decoding paths

- **Cross-layer directions and signed effects.** [CADMP](https://arxiv.org/abs/2609.02028) uses the layer preceding the largest adjacent-layer KL transition to localize masking while retaining the full drift sequence for detection. Location selection and feature compression answer different experimental questions. Compare preceding/subsequent layers, random regions and full-sequence features with the same mask ratio, fill value, prefix and target token. Reporting drift-only, probability-only and joint metrics together with forward-pass costs identifies the contribution of each signal. Domain transfer requires a separate fixed-source training protocol.

  [DMAS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0480adaf62a918405a5e3b1031e0c056-Abstract-Conference.html) retrieves a truthfulness direction by question semantics and adds a visual direction to separately selected heads. The visual contrast changes both image and object template, so interpret the joint input change. Frozen backbone weights still require labeled-bank, detector, embedding and head-selection budgets. Fix direction signs, head scores, mask intersections, tuning splits and bank/evaluation image partitions before comparing description and object outcomes: random/hard negatives yield CHAIR-S 31.2/30.8 but CHAIR-I 10.9/11.4. Table 4 values81.70/82.47 belong to GQA adversarial; use Table 2 for the three-setting mean.

  [CFVI](https://aclanthology.org/2026.emnlp-main.1161/) selects visual tokens by cross-layer cosine sign changes, [ROT](https://aclanthology.org/2026.emnlp-main.1442/) rotates toward context, [RVSD](https://aclanthology.org/2026.emnlp-main.2009/) builds a Gram injection from an internal bank, and [VQ Routing Circuit](https://aclanthology.org/2026.emnlp-main.2005/) gates early interventions by architecture. Fix layer coordinates, head/layer sums, residual norms and cache interfaces when testing selection, modification and cost. Report binary accuracy, caption object errors and retained information separately.

  [Focus Matters](https://arxiv.org/abs/2604.03556v2) measures low-attention value influence with output norms;[DualPath](https://arxiv.org/abs/2605.13156v2) compares joint and individual absolute effects. Vector/effect cancellation changes these diagnostics. Report signed effects, denominators, matched random/high groups and restoration/scaling controls to distinguish information changes, magnitude changes and statistical selection.


[![Pair representation interventions with matched-backbone throughput](assets/figures/correlation-flip-fig-04.png)](assets/figures/correlation-flip-fig-04.png)

**Pair representation interventions with matched-backbone throughput.** CFVI Figure 4 compares generation throughput in tokens per second under the same LLaVA-1.5-7B setting. The35.01 value is measured CFVI throughput. Match output length, hardware and batching when pairing object errors, capability submetrics and complete latency.

Figure 4 · Jiaxuan Cao et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1161/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Geometric refinement and attention coordinates.** [DSCR](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5616112a0120c15bf7d47a6bccc21bc3-Abstract-Conference.html) mixes visual KV entries with depth and spatial kernels, offering an interface for modifying evidence propagation before generation. Key-only, Value-only and joint KV comparisons separate attention allocation from content aggregation. Depth/spatial, layer-range and matched-backbone ablations test where the geometric prior helps. Hallucination comparisons should retain recall, length and capability subcategories, with depth preprocessing included in timing. Boundary consistency defined by the same depth proxy diagnoses structural change; independent boundary annotations and randomized or mismatched depth controls better distinguish geometric information from generic smoothing.

  [Perception Magnifier](https://aclanthology.org/2026.acl-long.2059/) uses attention to find small evidence and redistribute sampling density across the original image. Layer aggregation and masking already attended tokens broaden region coverage; independent axial resampling also changes local shapes and relative sizes. Compare object presence alongside counting, position, size ratios and text shape, recording whether failed regions depend on context. LLaVA perception improves 630.00→683.33 while numerical reasoning changes 70.00→42.50; Shikra aggregate perception improves while position changes 71.67→68.33. Report task distributions with aggregate scores. Budgets differ too: about 3.5 times greedy with iteration disabled and 12 times for the full method. Compare quality–latency curves at matched generation lengths, then distinguish single-step QA from token-wise resampling to assess finer evidence and additional inference budget.

  [GIFT](https://proceedings.mlr.press/v306/qi26m.html) localizes regions from positive attention shifts between content tokens and their immediately preceding tokens, then enhances image and query paths during generation. Localization5.40→11.92 and LLaVA-7B CHAIR Cs50.2→39.8 come from different experiments. Under matched questions, output lengths and layer ranges, cross static/shift maps with visual-only/joint enhancement and explicit modality-gain definitions. The formal equation sums elementwise ratios, while the author implementation uses a total-visual-mass ratio; zero-enhancement scaling differs. Hold tuning-sample reuse, per-head normalization and output length fixed to interpret POPE gains alongside SEED changes.

  [BRACS](https://aclanthology.org/2026.emnlp-main.1662/) triggers hidden-state steering from raw visual energy,[GLVAC](https://aclanthology.org/2026.emnlp-main.2272/) scales a pre-softmax submatrix, and [LAD](https://aclanthology.org/2026.acl-long.1327/) injects an energy drift into logits. Hold the baseline softmax distribution fixed while checking raw offsets/scales, LN/RoPE, mask domains and cache writes; then compare visual mass, trigger errors and final factuality.


[![Read visual attention, object recall and caption factuality together](assets/figures/glvac-fig-02.png)](assets/figures/glvac-fig-02.png)

**Read visual attention, object recall and caption factuality together.** GLVAC Figure 2 retains LLaVA-v1.5-7B and MiniGPT-4 panels showing SLN and Object Recall against attention scaling γ. SLN measures responses containing no hallucinated objects; recall measures object coverage. Compare joint operating points under matched length and content budgets.

Figure 2 · Xingxing Huang et al. · [Paper](https://aclanthology.org/2026.emnlp-main.2272/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Readouts, object coverage and sparse attribution.** [JAMES](https://arxiv.org/pdf/2612.04517v1) uses J-List to transport visual patches into the response vocabulary and combines those readouts with the textual state at each mention. Patch-class hits assess image-aligned readout quality; mention-level AUROC assesses risk ranking in generated descriptions. They use different units. Lens comparisons should fix image transforms, sink rules and fitting-image counts. Detector comparisons should fix captions, calibration images and image-grouped selection. Retain configuration-specific cross-domain exceptions and budget unlabeled lens fitting, labeled detector fitting and extra baseline training separately.

  [Hidden-Instability](https://aclanthology.org/2026.emnlp-main.1803/) connects flip populations, representation probes and directional POPE errors. Fix prompts, separate semantic/random-text/empty-box overlays, and report false-positive corrections, missed detections and blank-image behavior together. Compare pre-generation context probes with free-answer probes to separate input drift from answer changes, identifying score gains from conservative outputs and their recall trade-off.

  [SHIELD](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cae31fa913f140b3126036cc474fd461-Abstract-Conference.html) maps caption similarity to residual multipliers in[1,2], subtracts a noise mean and contrasts an attacked branch. Separate cached means from per-image caption/perturbation optimization: CHAIR runtime on one A6000 grows from Vanilla 2.59s to 7.34s, and Table7 cumulative rows condition each gain on earlier modules. Caption corruption changes Acc/F1 from 80.13/79.14 to 79.83/78.81, providing a protocol for sensitivity comparisons. Full MME rises 1632.1→1810.8 while cognition falls 352.9→337.8; report hallucination denominators, costs and component capabilities together.

  [LTS-FS](https://openaccess.thecvf.com/content/CVPR2026/html/Dang_Locate-then-Sparsify_Attribution_Guided_Sparse_Strategy_for_Visual_Hallucination_Mitigation_CVPR_2026_paper.html) reallocates Nullu/VTI intensity using head-ablation logit effects. Keep the steering direction fixed and compare random, contiguous and attributed layers at equal selected-layer count and total strength, with explicit empty-mask/zero-sum handling. Joint CHAIR, Recall and Len then test the value of localization.


[![Read object and attribute probes separately by backbone](assets/figures/rvsd-fig-05.png)](assets/figures/rvsd-fig-05.png)

**Read object and attribute probes separately by backbone.** RVSD Figure 5 retains complete LLaVA-1.5, LLaVA-NEXT and Qwen-VL radar panels for Existence, Count, Position, Color and their Total. Red annotations identify RVSD. Compare individual probes, aggregate totals and generation-hallucination metrics separately.

Figure 5 · Canjie Liu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.2009/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Caches, commit order and generation policies.** [KVSmooth](https://arxiv.org/abs/2602.04268) smooths KV during decoding; [PTI](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Prefill-Time_Intervention_for_Mitigating_Hallucination_in_Large_Vision-Language_Models_CVPR_2026_paper.html) shifts the cache once after prefill using offline directions. Fix direction data, smoothing strengths, decoding policy and output caps, then report offline construction, prefill and per-token costs separately.

  [HALMES](https://arxiv.org/abs/2611.09957) triggers intervention with a risk score; [RUDDER](https://proceedings.mlr.press/v306/zou26e.html) strengthens a reminder at high residual/CARD alignment. Define labels for each gate’s semantics, then match trigger frequency, direction and thresholds while measuring risk discrimination, content coverage and injection cost.

  [VCD](https://arxiv.org/abs/2311.16922) directly samples both Regular and VCD distributions and reports five-run statistics. [OPERA](https://arxiv.org/abs/2311.17911v3) uses five beams, five candidates and rollback. Compare under matched policies, then budget dual visual forwards, candidate probes and rollback.

  [Diffusion Reliability](https://aclanthology.org/2026.emnlp-main.2561/) switches Dimple to AR-style decoding: linguistic error changes from 13.8% to 2.0% and CHAIR-I from 19.59 to 16.23. The control supports separate language and object outcomes. Reducing Dream-VL from 128 to 64 steps changes CHAIR-I 11.69→10.06 alongside caption length 76.4→55.5 words and linguistic error 1.2%→43.8%. Report object coverage, complete captions and linguistic errors together when comparing decoding budgets.

### 2. Calibration and reliability: connect proxy scores to the evaluated population

- **Visual confidence and probability priors.** [VL-Calibration](https://aclanthology.org/2026.acl-long.2074/) constructs soft supervision from masked-image distribution shifts and visual-segment entropy while expressing visual and reasoning confidence separately. Batch-relative scores describe position within a sample group; TAR makes bounded adjustments to visual tokens with negative group-relative advantage. Fix mask ratio, text prefixes, batch composition, reward weights and output format, then examine external visual correctness, answer discrimination and ECE separately. Mismatched images, semantics-preserving perturbations and independent labels test whether the proxy tracks factual evidence. Original paired inference results support checks of repeated-run statistics and experimental units.

  [HaloProbe](https://proceedings.mlr.press/v306/zohrabi26a.html) shows that position and first-occurrence distributions can change the relationship between marginal and conditional attention trends. Save class counts by position/repetition/first occurrence, then compare stratum-level reliability for the balanced classifier, natural prior and combined score. The formula p=f*g/[f*g+(1-f)*(1-g)] assumes conditional balance and preserved internal class-conditionals; position balancing and a prior omitting first occurrence need a full-condition check. Detection uses the correct-positive convention, so distinguish AP/Recall from caption-mitigation metrics. Record coverage, length and budgets when interpreting Ci 15.2→4.2 alongside F1 74.2→75.4.

- **Output validity and modality directions.** [AGE](https://proceedings.iclr.cc/paper_files/paper/2026/hash/48d467d310502791a97d05d1631c5b0f-Abstract-Conference.html) constructs a shared visual direction from real/hallucinated object nouns and separately adjusts LLaVA middle-layer text aggregation. Early-layer intervention can yield nearly zero CHAIR alongside very low BLEU, showing why object-error rates need valid-noun coverage, recall and text-quality checks. Fix token caps, common backbones, offline labels and selection sets before separating visual directions, text amplification and joint intervention. Image-position permutations and mismatched-direction controls help distinguish semantic correction from generic changes to aggregation scale.

  [MDAS](https://arxiv.org/pdf/2612.10491v1) estimates audio and visual correction directions separately and gates their injection by the input. Reporting AVH, VAH and pooled Accuracy/FDR together exposes tradeoffs between the two question groups. Description evaluation should also retain speaker attribution, insertion rate, temporal alignment and reference support. Direction construction uses repeated sampling and NLI; agreement can retain shared errors. A useful comparison fixes the test population, development budget and independent evidence checks before contrasting single-direction, dual-direction and gated steering.

- **Detection gates and zero-difference limits.** [InsLen](https://proceedings.mlr.press/v306/lai26e.html) combines instruction object confidence, local image similarity and relative answer-state distance. First hold images and captions fixed while varying the representation extracted by the detector. Then change generation instructions separately, recording object populations, class prevalence and first-token resolution. Longer instructions change LLaVA AUROC from 86.93 to 89.33, hallucinated-object prevalence from 22.34 to 25.51 and AUPR from 96.38 to 95.46. These changes describe distinct ranking and generation-fidelity outcomes. State the truth-positive AUPR convention and retain local/context weights with word-deduplication rules when comparing source implementations.

  [HALMES](https://arxiv.org/abs/2611.09957) trains an offline span-risk MLP; [LLCC](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Same_Attention_Different_Truths_Put_Logit-Lens_over_Visual_Attention_to_CVPR_2026_paper.html) applies LogitLens object-semantic thresholds; [SGRS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/196c8da9209b1977408d8771c4e7ee56-Abstract-Conference.html) computes candidate-wise gradients of dependence on history tokens. Separate training or calibration samples, test-image splits, prediction positions and gradient-readout rows before comparing risk detection, final factuality and full inference budgets.

  [DiVE](https://aclanthology.org/2026.acl-long.1742/) makes p/q uniform inside a multi-candidate S when q=p; a singleton retains the original S mass. In [YARD](https://aclanthology.org/2026.emnlp-main.298/), alpha0 returns clean logits, while the w/o-alpha stress test uses zc−zd. Hold branch distributions equal and inspect original probabilities, candidate mass, set size and predictions before attributing a change to evidence contrast.


[![Inspect two-threshold sensitivity with fixed data and backbone](assets/figures/lens-fig-04.png)](assets/figures/lens-fig-04.png)

**Inspect two-threshold sensitivity with fixed data and backbone.** LENS Figure 4 maps CheXagent AUC on MIMIC-Diff-VQA over τglobal and τobj. Retain all cells, the colour scale and original annotations. With fixed splits, compare gate ranges, error populations and AUC, evaluating a chosen operating point separately from robustness across settings.

Figure 4 · Dwarikanath Mahapatra et al. · [Paper](https://aclanthology.org/2026.emnlp-main.88/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Abstention directions and absolute evidence.** [CASAL](https://proceedings.iclr.cc/paper_files/paper/2026/hash/11fa9df8d9c7260b04bbab1619d0a869-Abstract-Conference.html) uses 10 ground-truth-scored responses per input to define known/unknown groups, then turns their mean difference into local MLP training targets. Caching concentrates subsequent training at the selected layer. Compare this weight-internalized approach with online steering using the same known/unknown inputs and include probing, caching, layer/strength selection and training costs. On WorldCuisines, the unknown-group non-abstention proxy falls 72.35→33.34 while known refusal rises 13.91→25.44 and accuracy reaches 90.36. Appendix metrics independently match refusal and correctness substrings anywhere in each response. On a common population, the latter two values imply an overlap lower bound of 15.80 percentage points. Save joint refusal/correctness events and report coverage, answered accuracy and semantic errors to assess the learned direction.

  [RC-DPO](https://aclanthology.org/2026.emnlp-main.376/) contrasts reasoning conditions for one answer, [Hard Grounding Preferences](https://arxiv.org/abs/2605.16411) contrasts semantically close evidence boundaries, and [TRIPO](https://arxiv.org/abs/2612.00564) models flips and low-probability preferences. Control negative-condition grammar/evidence, data amount/difficulty, corruption and gradient conventions separately. Pair good-condition absolute support with free-generation factuality, object coverage and refusal costs.

### 3. Evidence and citations: trace support, binding and deterministic revision

- **Regions, citations and routing coverage.** [VGMED / VGRefine](https://proceedings.iclr.cc/paper_files/paper/2026/hash/999a7fa10ed25ce8b836b14ff003ad50-Abstract-Conference.html) combines regional attention mass, box coverage and medical VQA results. AR corrects for box area; KL/JS additionally compare attention with a uniform box distribution, introducing a preference for covering the full box. Fix region size, prompts, token selection and models, then add inside/outside-box masking, random-region and semantically matched controls to examine localization gains alongside answer changes. Cross-domain head ranking, medical layer selection and downstream hyperparameters each need validation populations and cost records. Heatmap preference can be reported alongside factual-error categories.

  [PROVENA-MED](https://aclanthology.org/2026.emnlp-main.2393.pdf) separates ID resolution, held-out support verification and attention intervention. Fix the patient time window and available evidence; report singleton support, Shapley contribution under redundant evidence, cited/uncited-unit interventions and salient Recall together. Normalize citation formatting before analyzing fabricated content. This identifies supported citations whose use the intervention detector misses while retaining separate definitions for the intervention proxy and clinical correctness.

  [MedF2Route](https://aclanthology.org/2026.emnlp-main.1152/) routes patient facts and medical inferences to different sources; routing precision also depends on upstream triplet coverage. [SLT Reliability](https://proceedings.iclr.cc/paper_files/paper/2026/hash/35cc4ccb3fb0c5eb6f107f877a4cd57e-Abstract-Conference.html) relates visual sensitivity to reference-content risk. Compare fact coverage, reference wording policies, case/sentence/triplet denominators and calibration splits to interpret detection gains in clinical or sign-language settings.


[![Separate original, counterfactual and medical-subset counts](assets/figures/prive-fig-04.png)](assets/figures/prive-fig-04.png)

**Separate original, counterfactual and medical-subset counts.** PriVE-Bench Figure 4 retains non-medical and medical panels with original/counterfactual counts from active benchmark metadata. Counting can reuse an original for multiple edits; the medical panel reports a stratified evaluation subset. Keep original counts, edit counts, complete construction pools and evaluation subsets distinct.

Figure 4 · Jingyu Sun et al. · [Paper](https://aclanthology.org/2026.emnlp-main.760/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Tools, retrieval consensus and object binding.** [PriVE-Bench and PriVE-Tools](https://aclanthology.org/2026.emnlp-main.760.pdf) vary the evidence view under the same counterfactual question and scoring rubric. InternVL38B Crop reduces PFER by 2.8 percentage points while reducing Acc by 5.7 and increasing Other by 8.5, exposing a response shift that error rate alone would miss. Hold the evidence-valid subset fixed and report the three-way distribution, failure coverage and visual-input budget. Account separately for label-derived medical regions, manually filtered crops and autonomous tool selection. Top Common Tool is selected on the current evaluation; deployment can use a separate selection set followed by a held-out test.

  [Re3Cap](https://aclanthology.org/2026.emnlp-main.2117/) uses image/caption retrieval disagreement to suggest KEEP/ADD/REMOVE edits and separates guided behavior from the unguided proximal policy. Match retrieval corpora and rollout budgets, report precision/recall, relation QA and additional training cost separately, and audit whether shared neighbor details hold in the target image. This tests how statistical consensus transfers into faithful captions.

  [OmniHalluc-L](https://aclanthology.org/2026.emnlp-main.882/) rebinds real audio-video evidence to wrong speakers/times, while [MVH-Bench](https://aclanthology.org/2026.emnlp-main.1181/) misbinds real objects/attributes across instances/views. Single-question, paired and quadruplet consistency have different denominators. Retain valid-pair coverage, incremental audio-probe value and source-family splits before treating attention or item accuracy as reliable binding.

- **Trajectory truth and historical facts.** [QUACK](https://aclanthology.org/2026.emnlp-main.687/) reconstructs location, sightings and actions from engine logs, then verifies time-windowed claims extracted from free discussion. This places game success alongside factual reporting: GPT-5.5 wins81.1% as Goose while its spatial claim error is16.4%. Even with the verifier fixed, changing the extractor shifts spatial error on the same games from 12.4 to 21.4, showing how extraction coverage and claim types define the audited population. Compare methods on fixed games/seeds, track missed and unverifiable claims, and report game-mean spatial rates separately from pooled accusation evidence. Keep direct observation, prior same-meeting testimony and strictly unsupported accusations distinct. Image ablation also needs the structured-text and planning-cost conditions; final wins, factual errors and strategic falsehoods have different experimental units.

  [Target-Binding](https://aclanthology.org/2026.emnlp-main.691/) controls the target image and distractor support; [SVHalluc](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_SVHalluc_Benchmarking_Speech-Vision_Hallucination_in_Audio-Visual_Large_Language_Models_CVPR_2026_paper.html) separates speech semantics and timing; [SGTD](https://arxiv.org/abs/2611.25535) distinguishes factual and erroneous history. Fix referents, channels and history conditions, then evaluate source replacement, modality removal and selective intervention separately.

  [FLB](https://openaccess.thecvf.com/content/CVPR2026/html/Ha_First_Logit_Boosting_Visual_Grounding_Method_to_Mitigate_Object_Hallucination_CVPR_2026_paper.html) retains initial logits, [ResDec](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Residual_Decoding_Mitigating_Hallucinations_in_Large_Vision-Language_Models_via_History-Aware_CVPR_2026_paper.html) aggregates dynamic history, and [AdaIAT](https://openaccess.thecvf.com/content/CVPR2026/html/Zhong_AdaIAT_Adaptively_Increasing_Attention_to_Generated_Text_to_Alleviate_Hallucinations_CVPR_2026_paper.html) enhances generated-text attention. History contains image/prompt information and may contain early errors. Fix output length and jointly measure object recall, error propagation and repetition to separate anchoring gains from history reinforcement.

- **Editor access and local revisions.** [ZINA](https://arxiv.org/html/2506.13130v2) receives the image, a model description and a long human reference. Compare span localization and repair under equal reference access, and budget reference acquisition, detection, review and replacement separately.

  [ZINA](https://arxiv.org/html/2506.13130v2) predicts erroneous spans while a function copies the surrounding text and inserts type tags. Measure unchanged-token preservation, error-span recall and edit success to identify the contribution of localization, review and rewriting.

  [EVIAMAD](https://aclanthology.org/2026.emnlp-main.1597/) turns disagreement into predicted crops/attention targets; [Group Revision](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_From_Failure_to_Feedback_Group_Revision_Unlocks_Hard_Cases_in_CVPR_2026_paper.html) converts box/point gains into rewards and advantage scaling. Compare localization errors, role budgets and sink/target sets for debate; compare initial quality, missing/surplus boxes, negative advantages and training samples for revision. These controls distinguish evidence-quality changes from added computation.

### 4. Training and preferences: fix supervision sources, references and update targets

- **Commonsense, medical negatives and knowledge editing.** [FREAK](https://proceedings.iclr.cc/paper_files/paper/2026/hash/51c06741bacd0987a9f1ed9dc243b4db-Abstract-Conference.html) combines normal-image generation with local counter-commonsense editing to isolate questions where visible details conflict with familiar expectations. HalluRate covers commonsense errors, so report correct, commonsense-error and other-error shares jointly. Add the fraction correct under every option permutation to assess order stability. Fix questions, option permutations and reasoning budgets when comparing direct answers with CoT, retaining model-specific improvements and regressions. Forced-prefix readouts and matched normal-image controls provide diagnostics; document subset size, ground-truth changes, editors and positive abstention controls.

  [Medical-DEPO](https://aclanthology.org/2026.acl-long.1200/) refreshes negatives from the evolving policy and operationalizes verification using open Recall or report BLEU. Fix initialization and clinical splits; report replacement rates, text metrics and RadGraph/RaTEScore together, and check whether the original preferred answer remains valid after diagnostic-region blur. These conditions identify gains from refreshed data and changes introduced by perturbation.

  [MEDA](https://proceedings.mlr.press/v306/wang26fr.html) uses construction-QA answers to retrieve imaging manifestations and reorganizes reference reports into global, local and summary scopes. Mean activation differences become reusable head-editing vectors. MIMIC directions transfer to IU-Xray/VQA-RAD/SLAKE, while ophthalmology and pathology each use their own construction set. Compare frozen-backbone methods with matched construction QA/reports, dictionary snapshots, tuning splits and vector budgets. The MIMIC main table additionally averages knowledge-deficiency and context-misalignment subsets. IU-Xray accuracy 74.2→84.8 describes improvement under that evaluation; report-matching metrics require separate clinical factual assessment. Saving these conditions distinguishes preparation, transfer and online-editing contributions.


[![Inspect dispreferred-evidence thresholds by medical task](assets/figures/medical-depo-fig-03.png)](assets/figures/medical-depo-fig-03.png)

**Inspect dispreferred-evidence thresholds by medical task.** Medical-DEPO Figure 3 retains VQA-RAD question answering and MIMIC-CXR report-generation panels against DER threshold τq. Read each panel’s original metrics and legend, matching supervision, candidate filtering and training budgets while separating answer correctness from clinical report quality.

Figure 3 · Zixuan Huang et al. · [Paper](https://aclanthology.org/2026.acl-long.1200/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Evaluation alignment, localization and distillation conditions.** [VL-MDR](https://aclanthology.org/2026.acl-long.906.pdf) predicts criteria and weights from the image/query before scoring candidate responses, making preference selection inspectable by task. Hold candidate generation and DPO budgets fixed, report category-level preference discrimination alongside downstream MMHal, and retain the consensus-filtering rate and selected-case composition to identify how data selection changes the reward signal.

  [PostAlign](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7f52f6b8f107931127eefe15429ee278-Abstract-Conference.html) jointly optimizes localization and answers through a shared LOC state, maps REJ to empty outputs and uses SIMPLE/COMPLEX to control rationales. Match added mask/box supervision, measure false rejection and answer-mask consistency on present/absent objects, and compare reasoning needs on original versus simplified queries separately. For7B, SR medium/hard cIoU 57.2/57.7 is below PR58.1/58.3; interpret single-round routing with task metrics and token budgets. Shared-prefix image-masked overlap89.2% is conditional on discovered hallucinations; causal-source analysis additionally requires matched image interventions.

  [IC-VCO](https://proceedings.mlr.press/v306/deng26z.html) compares responses under one image sequence and one target anchor, so the partition function cancels within each comparison; cross-anchor comparisons still change conditions. Save single/multi-image margins, gate rates, target-image position and edit-type gains together. Relation edits account for 828/19,453 while Interleave AMBER-Rel changes 74.51→70.47, motivating edit-specific transfer analysis. Calibrate teacher preference probability and visual-fact accuracy separately, and include additional single/multi-image SFT in the comparison budget.


[![Inspect training through reliability curves and confidence distributions](assets/figures/vl-calibration-fig-04.png)](assets/figures/vl-calibration-fig-04.png)

**Inspect training through reliability curves and confidence distributions.** VL-Calibration Figure 4 retains complete Base Model(Qwen3-VL-4B), RLCR and proposed-method panels. Each includes accuracy/confidence curves, confidence counts and ECE/Acc annotations. Report calibration, task accuracy and sample distributions together before comparing certainty estimation and token reweighting.

Figure 4 · Wenyi Xiao et al. · [Paper](https://aclanthology.org/2026.acl-long.2074/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Preference margins and filtering denominators.** [Cat-PO](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b8bad5b0cc42e1ca0d47760e0d9f9449-Abstract-Conference.html) computes fixed token weights through soft global/local/semantic fusion and different chosen/rejected mappings. Check normalization ranges, lambda_ref and token alignment, then compare weighted margins, full-vocabulary KL and independent factual metrics on matched pairs. Additive fusion permits compensation between branches, so correct grounding requires an independent evidence-support evaluation. Budget 2.1→2.9s per training sample separately from the one-time 2h16m18s precomputation.

  [IRIS](https://proceedings.mlr.press/v306/li26ic.html) ranks candidates through image/text-only log-ratios between consecutive policies, while current-round DPO uses the frozen sampler as its reference. SFT supplies the initial labeled anchor, and length/direction conflicts may restore a reference answer. Save sampler identity, both references, restoration flags and original/negative-image conditions for each pair, then compare gains within these groups. IRIS anchoring changes LLaVA-Bench overall 52.3→56.4 while AMBER HalRate changes 10.4→11.3, a capability/metric tradeoff. Validate scoring through true-grounding ranking quality; constructed-pair margins and cross-round ratios provide distinct training diagnostics.

  [P2-DPO](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5cc19d8570ebe171ffad101fef1e4dde-Abstract-Conference.html) constructs preferences from enhanced/erased and clean/noisy contexts; focus winners also change the prompt, so measure policy distance under the original scoring context separately. With a fixed reference loser, calibration differentiates the current winner's enhanced/degraded likelihood gap. Compare both probability changes alongside actual hallucination outcomes. Filter validation236/287=82.23% is removal precision, while236/510=46.27% is invalid-pair recall. Fix AFR subset membership and layer aggregation before connecting localization, processing accuracy and final-answer quality.

- **Curricula, neutral reward labels and trainable modules.** [SCPO](https://proceedings.mlr.press/v306/li26ie.html) orders preference difficulty and copies the reference at stage boundaries. Hold paired data and training budget fixed while varying sorting, reference refresh and objective terms, and save stagewise hallucination, coverage and capability measures. Its 7B Medium→Hard MMHal score changes 2.73→2.47, so the final stage and metric-specific best checkpoint require separate selection. Reset KL is relative to the active reference; use the initial policy as a fixed comparison when measuring drift.

  [M-HalDetect/FDPO](https://arxiv.org/abs/2308.06394v3) tests Analysis as neutral or negative, producing different outcomes. Fix image splits, temperature, candidate budgets and the objective-word human-evaluation denominator when comparing label treatments and coverage.

  [TriCD](https://proceedings.mlr.press/v306/xing26h.html) freezes the VLLM and trains APC perturbation selection plus the SGE saliency gate. Tool selection uses independent Bernoulli actions during training and ranked softmax probabilities with cumulative threshold γ=0.4 at inference; Normal gate exploration and mean inference are separate settings. List trainable parameters,reward data,precomputation and all three decoding paths. Mean latency of 3.89→9.12s per query on the same A6000 provides a matched hardware budget reference. [ACPO](https://arxiv.org/abs/2604.14129) updates the audio projector on its main backbone and adds LLM LoRA for transfer. Fix training and testing budgets separately when comparing controller selection with modality adaptation.

### 5. Video and timing: jointly record state changes and commit processes

- **Dense descriptions and diffusion commits.** [VidOmni-Bench](https://arxiv.org/abs/2609.21521v1) computes incorrect-sentence Precision, Recall and F1 within each video-caption pair, then averages across pairs. Compare verifiers on the same captions and error distribution, recording each model's frame limit; caption generation and verification may use different frame counts. Adding audio changes Gemini F1 from 39.8% to 41.7%, while SALMONN 72B changes from 5.8% to 3.7%, making modality budgets model dependent. Source-matched and cross-source gaps can guide the selection of external verifiers. On an identical sentence set, compare an OR ensemble's precision, recall and call cost to assess its value when missed detections are costly.

  [CACD](https://aclanthology.org/2026.emnlp-main.2072/) amplifies candidate confidence using distances to committed left/right neighbors, then commits threshold-passing positions across the full sequence. This brings locally supported candidates into the next round earlier and provides a concrete probe of isolated positions and repeated passages in long diffusion outputs. Fix the backbone, cap and cache, and report CHAIRs, CHAIRi and Recall together: LaViDa moves from 6.93 to 5.08, 10.20 to 7.58 and 34.68 to 35.31, while Wavefront CHAIRi is 4.31. Sentence-level and mention-level objectives have different trade-offs. Pair fewer NFE with measured cost: CACD/AdaBlock speedups are 2.0×/2.1× on LaViDa and 1.8×/2.6× on LLaDA-V. MMaDA reaches 11.2× while peak memory rises from 18,315 to 20,345 MiB. These paired measurements separate fewer rounds, object coverage and implementation-specific system gains.

  [VIGOR](https://arxiv.org/abs/2611.05066) orders commitments by visual gain; [VGR](https://proceedings.mlr.press/v306/song26d.html) localizes spans after full generation, adds a local view and remasks. Compare denoising steps, initial generation, dual-view training data, external localization and revision rounds to evaluate generation paths and later repair.

- **Order, absence and counterfactual ranking.** [INFACT](https://aclanthology.org/2026.acl-long.2062/) pairs visual degradation, misleading captions and temporal disruption on the same questions. RR asks whether initially correct items stay correct; TSS asks whether order-sensitive items depart from the original gold. Fix their objectives and conditional denominators separately. Report Base accuracy and each model’s correct-set size, then add a common-correct-set comparison. Label new gold answers for temporal interventions and distinguish correct changes, incorrect changes and abstentions. Order-insensitive controls check generic perturbation sensitivity; the two-stage human answerability/label-preservation audit checks the RR premise. For misleading captions, these rates are94.0% and 94.5%, with product about 88.83%, which informs interpretation of model stability. Additional frames also require matched inference budgets and temporal coverage. Evaluate original-answer retention, answer changes and actual evidence use under their respective conditions.

  [ELV-Halluc](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_ELV-Halluc_Benchmarking_Semantic_Aggregation_Hallucinations_in_Video_Understanding_CVPR_2026_paper.html) pairs the same GT separately with in-video and out-video negatives. In-video negatives import content from another event in that video; out-video negatives introduce content absent from all annotated captions,so absence checking depends on caption coverage. A correct pair requires Yes for GT and No for the negative. Report SAH=(OutAcc−InAcc)/(1−InAcc),both paired accuracies and GT acceptance together. Always-No yields zero paired accuracies and zero SAH; InAcc=1 requires a separate boundary convention. Match GT and negative difficulty to distinguish event binding from response bias.

  [CounterVid](https://aclanthology.org/2026.emnlp-main.1389/) compares videos for one answer; human checks of chosen-answer correctness also need rejected-video non-support. [VisER](https://aclanthology.org/2026.emnlp-main.2645/) scores internal image/prefix support with explicit zero-mass fallback and PR-class orientation. Compare relative margins, absolute target support, visual preservation and object coverage, separating detection cost from generation cost.


[![Audit preference labels along counterfactual-video construction](assets/figures/countervid-fig-02.png)](assets/figures/countervid-fig-02.png)

**Audit preference labels along counterfactual-video construction.** CounterVid Figure 2 extracts a keyframe from a real video-caption pair, proposes alternative actions, edits the image and generates counterfactual videos before building action-recognition/temporal-order preferences. Retain original/counterfactual provenance, answerability/evidence checks, answer conditions and generation costs.

Figure 2 · Tobia Poppi et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1389/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Synthetic errors and motion evidence.** [ZINA](https://arxiv.org/html/2506.13130v2) prunes an error node with its descendants; [GHOST](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6b768359d0e8925164f61f381a748441-Abstract-Conference.html) actively creates target-absent probes conditioned on victim failures. Stratify by error type, dependency depth, target object and generator, group source-image descendants across splits, and retain detector/human absence uncertainty when interpreting negative labels.

  [OPPO](https://arxiv.org/abs/2606.29805v2) compares one response across semantics-preserving evidence views; bind span indices, prefix sums and KL-gradient signs to the objective. [MotionHalluc](https://arxiv.org/abs/2606.23061v2) maps corrections to kinematic queries; report empty queries, GT/reconstruction and task-equal versus QA-weighted aggregation. Retain task utility and stage costs when choosing preference training or inference-time measurements.

  [C3PO](https://arxiv.org/abs/2602.03380v3) adds GT-assisted CoT revision beyond self-generated compressed SFT; dual anchors control reference-relative support. [EVA](https://arxiv.org/abs/2611.33706v1) uses matched tools/evidence to study explicit verification. Align supervision, effective retention, negative conditioning and supported-detail coverage for training; align routed populations, tool truth, call/token budgets and abstention risk for inference.

- **Anomalies, length bias and risk increments.** [CDH-Bench](https://arxiv.org/pdf/2603.27982v2) requires reporting a visible anomaly, [PVFH-Bench](https://aclanthology.org/2026.emnlp-main.251/) requires rejecting an absent-object premise, and [MM-AQA](https://arxiv.org/pdf/2604.14799v1) requires abstention under insufficient evidence. Define what supports a correct answer before comparing absolute capability, conditional error composition and abstention costs. Conditional CCR can rise as total errors fall; weaker commonsense-control ability can also shrink CFAD.

  [Diffusion Reliability](https://aclanthology.org/2026.emnlp-main.2561/) reports commit-step ROC-AUC 0.699/0.667 versus joint-confidence AUC 0.688/0.673 across two backbones. Group object tokens by image before comparing PR-AUC, prevalence and abstention at fixed coverage. Length-bias comparisons also fix class-name availability and option order: LaViDa-Dream's CUB shorter-correct/longer-correct accuracy 2.80%/96.50% uses the same class-name-masked condition.

  [HART](https://arxiv.org/abs/2612.04714) preserves history mass t−1, so logCt explicitly includes log(t−1). On LLaVA-1.5-7B long captions, AUROC progresses from generated-token Current-only 70.40 through position 83.73 and unit-history 85.85 to full history 86.13. The actual-history increment is 0.28 with paired-image interval half-width 0.12. Fix responses, first category mentions and generated tokens before comparing position, actual-NLL gains and image-grouped intervals; canonical woman/person mappings change which token is scored.

### 6. Revision and active discovery: distinguish triggers, contamination and call budgets

- **Triggered populations and local detection.** [MIRROR](https://aclanthology.org/2026.emnlp-main.2008/) converts uncertainty into localizable anchors and uses marked images for another revision round. First record which questions trigger multi-turn reasoning, then separate maintained-correct, corrected, degraded and uncorrected outcomes. Its MM-Vet triggered set is19.8%; the69.0% W→C share uses that whole set. Conditioning on initially wrong answers gives96.50% correction, while conditioning on initially correct answers gives12.28% degradation. These denominators assess correction and disruption separately. Untriggered items can still be wrong, so the approximately1.188% whole-set contribution from triggered final errors covers only that failure path. Compare methods with fixed training data, rounds, localizer and tool budgets; report anchor, localization and revision failures together to distinguish evidence selection from extra inference calls.

  [TIGER](https://aclanthology.org/2026.emnlp-main.641/) isolates observation/claim extraction, [LENS](https://aclanthology.org/2026.emnlp-main.88/) uses constrained-view stability, and [SHEEP](https://aclanthology.org/2026.emnlp-main.1318/) controls human/model error sources. Define proxy risks, view preservation, character spans and item labels before checking actual scorer outputs, valid parsing and sampling units. Agreement, proxy-risk reduction and output stability answer different questions.

- **Emotion explanations and conditional diagnosis.** [EmotionHallucer](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a80546907c520409ce3c0e226c1f7e5f-Abstract-Conference.html) pairs a grounded description with a distorted description of the same input; Overall requires both answers to be correct. PEP-MEK extracts people, expressions, prosody and emotion knowledge before predicting, explaining and predicting again. This structure can improve joint accuracy while shifting acceptance of grounded descriptions: Emotion-LLaMA perception Overall rises from 9.65 to 26.03 as Basic falls from 77.34 to 46.35. Compare joint success alongside false rejection of grounded descriptions and missed distorted descriptions. Contrast emotion-specific extraction, generic descriptions, CoT, self-consistency and retrieval under the same inputs and total call/token budget, checking which stage adds verifiable cues. Evaluate explanations separately for person references, visible/audible evidence, emotion conclusions and intensity; final YES/NO correctness and the faithfulness of explanation claims are separate evaluation targets.

  [ClinHallu](https://aclanthology.org/2026.emnlp-main.247/) conditions V/K/R on different upstream stages. [SEAM](https://arxiv.org/pdf/2611.34598v1) retains invalid items in the VHDR denominator, and [PVFH-Bench](https://aclanthology.org/2026.emnlp-main.251/) separates existence judgments from absent-premise rejection. On fixed instances, report original outputs, reference replacements, validity, conditional errors and query budgets as distinct endpoints.

- **Contamination repair and modality perturbation.** [MM-Snowball/CAVR](https://proceedings.mlr.press/v306/jiang26t.html) places false premises, memory traps and inferential escalation at T3–T5. SRS requires all three turns to be correct on the same trajectory; T6 separately prompts image reinspection. The author protocol supplies fixed erroneous histories, allowing interventions to be compared under identical polluted contexts. Free-running tests should additionally retain actual model-generated histories. Qwen CAVR SRS changes 0.15→0.30 while T6 changes 46.90→47.85, answering different questions. Fix dialogueID sets, report each turn and the joint event, and compare fixed pollution, self-generated history and explicit repair as separate conditions.

  [Hallucination-as-Cue](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Understanding_the_Role_of_Hallucination_in_Reinforcement_Post-Training_of_Multimodal_CVPR_2026_paper.html) holds the final-answer reward while corrupting modalities, exposing gains that can persist with visual evidence mismatched. [COPO](https://arxiv.org/abs/2508.04182v2) instead evaluates token-level sufficiency and necessity. Match rollout and output budgets, record process-grounding labels, and compare clean and corrupted tests to distinguish answer optimization from evidence use.

- **Budget matching and transferable signals.** [DOUBT](https://proceedings.mlr.press/v306/chen26dl.html) combines embedding concentration from direct and object-bridged samples. Report the threshold, error prevalence, both sampling groups, object-recognition calls and output tokens beside detection accuracy; test consistently wrong answers and recognition failures separately.

  [Internal-Signal Audit](https://arxiv.org/abs/2610.27041v2) changes visual support and position through gray images, sentence removal/replacement and small-object-first prompts. Shared-object comparisons need prevalence and full-object coverage. [ACG](https://arxiv.org/abs/2601.13707v3) supplies a local surrogate-text intervention. Evaluate score sensitivity, current-output factuality and utility of newly generated answers separately before interpreting proxy gains as deployment reliability.

### 7. Evaluation conventions: specify positive classes, denominators and paired conditions

- **Precision, recall and comparison denominators.** [GACD](https://arxiv.org/abs/2509.03113v5) changes contrastive strength and stopping, while [VGA](https://openaccess.thecvf.com/content/CVPR2026/html/Zhao_Tell_Model_Where_to_Look_Mitigating_Hallucinations_in_MLLMs_by_CVPR_2026_paper.html) updates guidance as regions are described. Report joint operating points for CHAIR, length and recall/Cover, retaining tasks with lower accuracy/F1 and comparing errors at matched content budgets.

  [CHAIR](https://aclanthology.org/D18-1437/) measures object mentions and erroneous captions; [MoHallBench](https://arxiv.org/pdf/2607.01117v2) separates complementary-query consistency from correctness. [VLM-DeflectionBench](https://aclanthology.org/2026.acl-long.1307/) jointly reports accuracy, hallucination and abstention across four evidence conditions. Retain each denominator and evaluate information coverage or correct rejection beside error reduction.

- **F1 positive classes and matched-recall controls.** [POPE](https://aclanthology.org/2023.emnlp-main.20/) uses Yes-positive F1; [AMBER](https://arxiv.org/abs/2311.07397v2) uses No-positive F1. [HalluAudio](https://aclanthology.org/2026.acl-long.1797/) separates Yes-rate, false refusals on valid tasks and accuracy. Fix positive class, evidence validity and parsing before comparing binary F1, three-choice accuracy and generation endpoints.

  [ReassessHalVLM](https://arxiv.org/abs/2609.01888) jointly studies errors, coverage and capability;[Beyond-Brevity](https://arxiv.org/abs/2611.25814) adds matched-recall truncation and per-position deletion controls. Separate associations on the same output, pruning counterfactuals and new errors introduced by training. Label units, cross-image deletion allocation and human agreement define what each control can explain.


[![Separate Yes ratios, unrelated errors and conditional accuracy](assets/figures/halluaudio-fig-03.png)](assets/figures/halluaudio-fig-03.png)

**Separate Yes ratios, unrelated errors and conditional accuracy.** HalluAudio Figure 3 retains six speech/sound radar panels. Columns are Yes-pred Ratio, Unrelated Error Ratio and Conditional Accuracy. Compare original models, tasks and valid-response conditions jointly to interpret affirmative bias, unrelated errors and evidence-grounded decisions.

Figure 3 · Feiyu Zhao et al. · [Paper](https://aclanthology.org/2026.acl-long.1797/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Data and metrics

[Tasks and metrics](docs/benchmark-foundations.md) · [Per-paper protocols](docs/protocol-comparison.md) · [Protocol JSON](data/dataset-access.json) · [Protocol CSV](data/dataset-access.csv) · [Paper JSON](data/papers.json) · [Paper CSV](data/papers.csv)

Read protocols and results by modality, task, annotation unit, valid-response conditions, metric denominators and complete budget.


[![Report accuracy, deflection and hallucination at matched distraction levels](assets/figures/deflection-fig-03.png)](assets/figures/deflection-fig-03.png)

**Report accuracy, deflection and hallucination at matched distraction levels.** VLM-DeflectionBench Figure 3 retains Accuracy, Deflection Rate and Hallucination Rate panels as distractor counts change in the Realistic scenario; zero distractors provide the Oracle reference. Match questions, candidate counts and models when evaluating missing evidence and abstention trade-offs.

Figure 3 · Nicholas Moratelli et al. · [Paper](https://aclanthology.org/2026.acl-long.1307/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Code and resources

[Author implementations](docs/implementation.md) · [Interventions and budgets](docs/intervention-design.md) · [Resources and access](docs/resources.md) · [Figure credits](docs/figure-credits.md)

## Papers

### Classics and earlier representatives

- **[2018-09][CHAIR] Object Hallucination in Image Captioning** [EMNLP 2018] [Paper](https://aclanthology.org/D18-1437/) · [PDF](https://aclanthology.org/D18-1437.pdf) · [Code](https://github.com/LisaAnne/Hallucination)
  Measure hallucinated object mentions and captions containing an object error, then compare architectures, objectives and compositional splits.

- **[2023-05][POPE] Evaluating Object Hallucination in Large Vision-Language Models** [EMNLP 2023] [Paper](https://aclanthology.org/2023.emnlp-main.20/) · [PDF](https://aclanthology.org/2023.emnlp-main.20.pdf)
  Probe object presence with balanced binary questions and random, popular or co-occurring absent-object negatives.

- **[2023-08][M-HalDetect / FDPO] Detecting and Preventing Hallucinations in Large Vision Language Models** [AAAI 2024] [Paper](https://arxiv.org/abs/2308.06394v3) · [PDF](https://arxiv.org/pdf/2308.06394v3) · [Data](https://github.com/hendryx-scale/mhal-detect)
  Annotate accurate, inaccurate and analysis spans; learn fine-grained rewards and a span-wise preference objective.

- **[2023-11][AMBER] AMBER: An LLM-free Multi-dimensional Benchmark for MLLMs Hallucination Evaluation** [arXiv 2023] [Paper](https://arxiv.org/abs/2311.07397v2) · [PDF](https://arxiv.org/pdf/2311.07397v2) · [Code](https://github.com/junyangwang0410/AMBER)
  Evaluate open descriptions and existence, attribute and contact-relation questions on one manually annotated image collection.

- **[2023-11][VCD] Mitigating Object Hallucinations in Large Vision-Language Models through Visual Contrastive Decoding** [CVPR 2024] [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Leng_Mitigating_Object_Hallucinations_in_Large_Vision-Language_Models_through_Visual_Contrastive_CVPR_2024_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2024/papers/Leng_Mitigating_Object_Hallucinations_in_Large_Vision-Language_Models_through_Visual_Contrastive_CVPR_2024_paper.pdf) · [Code](https://github.com/DAMO-NLP-SG/VCD)
  Contrast predictions under original and noisy images with a plausibility cutoff to reduce prior-driven object errors.

- **[2023-11][OPERA] OPERA: Alleviating Hallucination in Multi-Modal Large Language Models via Over-Trust Penalty and Retrospection-Allocation** [CVPR 2024] [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Huang_OPERA_Alleviating_Hallucination_in_Multi-Modal_Large_Language_Models_via_Over-Trust_CVPR_2024_paper.html) · [PDF](https://arxiv.org/pdf/2311.17911v3) · [Code](https://github.com/shikiw/OPERA)
  Penalize attention aggregation in beam search and roll back after repeated aggregation signals.

### Fine-grained detection and editing

- **[2026-12][HART] Beyond the Current Prediction: Tracking Decoding Trajectories for Object Hallucination Detection in LVLMs** [arXiv 2026] [Paper](https://arxiv.org/abs/2612.04714) · [PDF](https://arxiv.org/pdf/2612.04714v1)
  Retain generated-token NLL with mass-preserving exponential decay, combine it with current-object uncertainty, and separate position and actual-history contributions through controlled scoring baselines.

- **[2026-07][VGR] When Diffusion Language Models Hesitate: Detecting and Correcting Visual Hallucinations via Confidence Fluctuation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/song26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/song26d/song26d.pdf) · [Code](https://github.com/SongWZ3214/VGR)
  Localize unstable spans from denoising confidence trajectories and revise them in place with global/local visual evidence.

- **[2026-03][Overthinking Score] Overthinking Causes Hallucination: Tracing Confounder Propagation in Vision Language Models** [CVPR 2026 Findings] [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Shoby_Overthinking_Causes_Hallucination_Tracing_Confounder_Propagation_in_Vision_Language_Models_CVPRF_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026F/papers/Shoby_Overthinking_Causes_Hallucination_Tracing_Confounder_Propagation_in_Vision_Language_Models_CVPRF_2026_paper.pdf)
  Detect object hallucinations from layer-wise candidate diversity and entropy even when the final prediction is confident.

- **[2026][Attention Never Lie] Attention Never Lie: Visual Attention Defocus Reveals and Rectifies Hallucinations in MLLMs** [CVPR 2026 Findings] [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Zhao_Attention_Never_Lie_Visual_Attention_Defocus_Reveals_and_Rectifies_Hallucinations_CVPRF_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026F/papers/Zhao_Attention_Never_Lie_Visual_Attention_Defocus_Reveals_and_Rectifies_Hallucinations_CVPRF_2026_paper.pdf)
  Train a sliding-window classifier on visual-attention distributions and use it to rank block-level candidate continuations.

- **[2026][PAS] PAS: Prelim Attention Score for Detecting Object Hallucinations in Large Vision-Language Models** [CVPR 2026 main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Hoang_PAS_Prelim_Attention_Score_for_Detecting_Object_Hallucinations_in_Large_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Hoang_PAS_Prelim_Attention_Score_for_Detecting_Object_Hallucinations_in_Large_CVPR_2026_paper.pdf) · [Code](https://github.com/lanl/pas)
  Use attention from a predicted object to the preceding generated prefix as a training-free detection score.

- **[2025-06][HalluSegBench / RobustSeg] Counterfactual Segmentation Reasoning: Diagnosing and Mitigating Pixel-Grounding Hallucination** [CVPR 2026 Findings] [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Li_Counterfactual_Segmentation_Reasoning_Diagnosing_and_Mitigating_Pixel-Grounding_Hallucination_CVPRF_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026F/papers/Li_Counterfactual_Segmentation_Reasoning_Diagnosing_and_Mitigating_Pixel-Grounding_Hallucination_CVPRF_2026_paper.pdf)
  Diagnose pixel-grounding hallucination with four image/query configurations,and measure invented masks alongside retained segmentation of real objects.

- **[2025-06][ZINA] ZINA: Multimodal Fine-grained Hallucination Detection and Editing** [CVPR 2026] [Paper](https://arxiv.org/abs/2506.13130) · [PDF](https://arxiv.org/pdf/2506.13130v2) · [Code](https://github.com/YuigaWada/ZINA) · [Project](https://yuiga.dev/zina/)
  Localize typed error spans and repair them with a detector, deterministic tagging and a reviewer.

### Inference-time attention and cache interventions

- **[2026-10][AIMS] Beyond Visual Enhancement: Adaptive Multi-Context Steering to Mitigate LVLM Hallucinations** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.11907) · [PDF](https://arxiv.org/pdf/2610.11907v1)
  Steer queries with visual, prefilled-text and generated-context prototypes to test how multiple context sources affect hallucination.

- **[2026-07][ILVAD] Finding the Correct Visual Evidence Without Forgetting: Mitigating Hallucination in LVLMs via Inter-Layer Visual Attention Discrepancy** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xie26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xie26m/xie26m.pdf) · [Code](https://github.com/ytx-ML/ILVAD)
  Use inter-layer changes in early-token visual saliency to identify evidence, then enhance its visual attention and related textual attention.

- **[2026-07][ARS-RVE] Mitigating Action-Relation Hallucinations in LVLMs via Relation-aware Visual Enhancement** [ACL 2026 main long] [Paper](https://aclanthology.org/2026.acl-long.1142/) · [PDF](https://aclanthology.org/2026.acl-long.1142.pdf) · [Code](https://github.com/LandHqzx/ARS-RVE)
  Identify action-sensitive heads with counterfactual verbs and enhance visual regions after suppressing background-sensitive evidence.

- **[2026-04][PTI] Prefill-Time Intervention for Mitigating Hallucination in Large Vision-Language Models** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Prefill-Time_Intervention_for_Mitigating_Hallucination_in_Large_Vision-Language_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Prefill-Time_Intervention_for_Mitigating_Hallucination_in_Large_Vision-Language_Models_CVPR_2026_paper.pdf) · [Code](https://github.com/huaiyi66/PTI)
  Shift visual and textual KV-cache entries once after prefill, separating intervention construction from autoregressive decoding.

- **[2026-04][DSCR] Mitigating Hallucination in Vision-Language Model with Depth and Spatial-aware Key-Value Refinement** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5616112a0120c15bf7d47a6bccc21bc3-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/5616112a0120c15bf7d47a6bccc21bc3-Paper-Conference.pdf)
  - Remixes visual KV caches using monocular depth and spatial proximity, comparing geometric smoothing, object hallucination, coverage/recall and end-to-end inference cost.

- **[2026-03][SVC + CRC] One Token, Two Fates: A Unified Framework via Vision Token Manipulation Against MLLMs Hallucination** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Fa_One_Token_Two_Fates_A_Unified_Framework_via_Vision_Token_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Fa_One_Token_Two_Fates_A_Unified_Framework_via_Vision_Token_CVPR_2026_paper.pdf) · [Code](https://github.com/Fazhan-cs/OTT)
  Use augmented visual tokens for mid-layer memory and pruned visual tokens as negative probes for representation correction.

- **[2026-02][KVSmooth] KVSmooth: Mitigating Hallucination in Multi-modal Large Language Models through Key-Value Smoothing** [CVPR 2026] [Paper](https://arxiv.org/abs/2602.04268) · [PDF](https://arxiv.org/pdf/2602.04268v2)
  Use the local rank of attention row entropy to adapt an EMA update of keys and values.

- **[2026][CausalLens] CausalLens: Sensitivity-Guided Multi-Head Causal Intervention for Hallucination Mitigation in Large Vision-Language Models** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Ji_CausalLens_Sensitivity-Guided_Multi-Head_Causal_Intervention_for_Hallucination_Mitigation_in_Large_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Ji_CausalLens_Sensitivity-Guided_Multi-Head_Causal_Intervention_for_Hallucination_Mitigation_in_Large_CVPR_2026_paper.pdf) · [Code](https://github.com/jijy20/CausalLens)
  Separate visual, textual and system contributions within attention heads, strengthen visually sensitive heads and correct the projected residual.

- **[2025-11][VGA] Tell Model Where to Look: Mitigating Hallucinations in MLLMs by Vision-Guided Attention** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhao_Tell_Model_Where_to_Look_Mitigating_Hallucinations_in_MLLMs_by_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2511.20032v4) · [Code](https://github.com/beta-nlp/VGA)
  Construct grounding from visual-token semantic logits and adapt guidance as regions are described.

- **[2025-11][RUDDER] Adaptive Residual-Update Steering for Low-Overhead Hallucination Mitigation in Large Vision-Language Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zou26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zou26e/zou26e.pdf) · [Code](https://github.com/Akko000/RUDDER-Residual-Update-Directed-DEcoding-Regulation-)
  Extract a sample-specific residual direction during mandatory prefill and gate its injection into the answer residual stream.

- **[2025-10][Functional Head Rescaling] Reallocating Attention Across Layers to Reduce Multimodal Hallucination** [CVPR 2026] [Paper](https://arxiv.org/abs/2510.10285v3) · [PDF](https://arxiv.org/pdf/2510.10285v3)
  Identify perception-oriented and reasoning-oriented heads from layer depth and visual-attention ratios, then rescale their outputs before projection.

- **[2025-10][GIFT] Capturing Gaze Shifts for Guidance: Cross-Modal Fusion Enhancement for VLM Hallucination Mitigation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/qi26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qi26m/qi26m.pdf) · [Code](https://github.com/amazon-science/GIFT)
  - Accumulate positive visual-attention changes at content words in the user query, then use a fixed saliency map to jointly adjust visual and query attention during generation. Compare localization, hallucination metrics and general capabilities separately.

- **[2025-09][GACD] Mitigating Multimodal Hallucinations via Gradient-based Self-Reflection** [CVPR 2026] [Paper](https://arxiv.org/abs/2509.03113v5) · [PDF](https://arxiv.org/pdf/2509.03113v5)
  Estimate visual, prompt and generated-text influence with gradients, then form object-aware negative guidance and adapt contrastive strength.

- **[2025-01][CMAC / IMD] Cross-Modal Attention Calibration for LVLM Hallucination Mitigation** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Cross-Modal_Attention_Calibration_for_LVLM_Hallucination_Mitigation_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2501.01926v3)
  Construct negative logits by degrading values at important cross-modal connections and calibrate visual-token positional spacing.

### Selective detection and intervention

- **[2026-12][JAMES] When Text Lies, Patches Don't: Jacobian Lenses for Object Hallucination Detection in Multimodal LLMs** [arXiv 2026] [Paper](https://arxiv.org/pdf/2612.04517v1) · [PDF](https://arxiv.org/pdf/2612.04517v1) · [Code](https://github.com/aimagelab/JAMES)
  - J-List uses visual patches as Jacobian sources and object-list responses as targets; JAMES combines layer-wise visual evidence with the textual state at each mention to detect object hallucinations.

- **[2026-10][HALMES] HALMES: Knowing When to Intervene in LVLM Hallucination Mitigation** [NeurIPS 2026 (accepted, Poster)] [Paper](https://arxiv.org/abs/2611.09957) · [PDF](https://arxiv.org/pdf/2611.09957v1)
  Detect precursor token segments and gate contrastive decoding with a learned risk score.

- **[2026-09][CADMP] Detecting Object Hallucinations in Large Vision-Language Models via Cross-Modal Attention Drifts and Mask-Based Verification** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.02028)
  - Combines adjacent-layer visual-attention KL drift with the same token’s sensitivity to targeted masking, supplying protocols for object, attribute and relation hallucination detection.

- **[2026-07][DOUBT] DOUBT: Decoupled Object-level Understanding and Bridging via vMF-based Trustworthiness for Hallucination Detection in MLLMs** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chen26dl.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26dl/chen26dl.pdf) · [Code](https://github.com/XLearning-SCU/2026-ICML-DOUBT)
  Sample direct and object-bridged answers separately and use concentration of normalized sentence embeddings to estimate trustworthiness.

- **[2026-05][InsLen] Instruction Lens Score: Your Instruction Contributes a Powerful Object Hallucination Detector for Multimodal Large Language Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/lai26e.html) · [PDF](https://arxiv.org/pdf/2605.12258v1) · [Code](https://github.com/Fraserlairh/Instruction-Lens-Score)
  - Use instruction-token Logit Lens object confidence to calibrate local image similarity,and combine it with relative distances between answer-object and high-confidence instruction states for training-free per-object hallucination detection.

- **[2026-04][HaloProbe] HaloProbe: Bayesian Detection and Mitigation of Object Hallucinations in Vision-Language Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zohrabi26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zohrabi26a/zohrabi26a.pdf)
  - Include object-word position, repetition and first-occurrence status in detection; train a conditionally balanced classifier and a natural-distribution prior separately, then multiply and normalize their class probabilities. Use the scores to select generation candidates or mark objects for editing.

### Counterfactual evidence and diffusion decoding

- **[2026-11][VIGOR] VIGOR: Visual Gain Ordering for Hallucination Mitigation in Multimodal Discrete Diffusion Language Models** [NeurIPS 2026 (accepted, Poster)] [Paper](https://arxiv.org/abs/2611.05066) · [PDF](https://arxiv.org/pdf/2611.05066v1) · [Code](https://github.com/THU-BPM/Vigor)
  Order masked positions by visual confidence gain so that supported commitments enter the context earlier.

- **[2026-07][PIH Heads] Mechanisms of Prompt-Induced Hallucination in Vision–Language Models** [ACL 2026 main long] [Paper](https://aclanthology.org/2026.acl-long.1941/) · [PDF](https://aclanthology.org/2026.acl-long.1941.pdf) · [Code](https://github.com/michalg04/prompt-induced_hallucinations)
  Induce textual overcounting on baseline-correct images and test selected attention heads by mean ablation and color-task transfer.

- **[2026][EnAR] Envision, Attend, Then Respond: Counterfactual Hallucination Mitigation in Large Vision-Language Models** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_Envision_Attend_Then_Respond_Counterfactual_Hallucination_Mitigation_in_Large_Vision-Language_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liang_Envision_Attend_Then_Respond_Counterfactual_Hallucination_Mitigation_in_Large_Vision-Language_CVPR_2026_paper.pdf) · [Code](https://github.com/Lyxxx1211/CVPR2026-EnAR)
  Use diffusion-prior impressions and uncertainty to localize counterfactual regions, then contrast original and locally padded inputs.

### Video, temporal and audio evidence

- **[2026-12][MDAS] Modality-Decoupled Activation Steering for Hallucination Reduction in Audio-Visual Large Language Models** [arXiv 2026] [Paper](https://arxiv.org/pdf/2612.10491v1) · [PDF](https://arxiv.org/pdf/2612.10491v1)
  - Separately estimates audio and visual consistency directions and injects them into a frozen audiovisual model with layer-specific and input-dependent weights, connecting evidence attribution across question answering and description.

- **[2026-10][OmniHalluc-L / MPRC] OmniHalluc-L: Counterfactual Benchmarking and Modality-Perturbation Calibration for Long-Form Omni Hallucination** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.882/) · [PDF](https://aclanthology.org/2026.emnlp-main.882.pdf) · [Code](https://github.com/ZexDong/omnihallucL-mprc)
  Use hidden supported/counterfactual pairs over real evidence to measure long audio-video misbinding and calibrate frozen-backbone judgments.

- **[2026-10][CounterVid / MixDPO] CounterVid: Counterfactual Video Generation for Mitigating Action and Temporal Hallucinations in Video-Language Models** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1389/) · [PDF](https://aclanthology.org/2026.emnlp-main.1389.pdf) · [Project](https://aimagelab.github.io/CounterVid/)
  Generate different actions/orderings from a common anchor and jointly train output preferences and fixed-answer visual preferences.

- **[2026-10][PriVE-Bench] Seeing What Is Actually There: PriVE-Bench and PriVE-Tools for Counterfactual Evaluation of Agentic Visual Evidence in VLMs** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.760.pdf) · [PDF](https://aclanthology.org/2026.emnlp-main.760.pdf)
  - Uses original/counterfactual pairs and fixed evidence views to distinguish correct, prior-following and other responses, checking whether tools turn prior-consistent errors into correct answers.

- **[2026-09][VidOmni-Bench] VidOmni-Bench: A Benchmark for Fine-Grained Video Understanding via Spatio-Temporal Event Verification across Complexity and Duration** [EMNLP 2026] [Paper](https://arxiv.org/abs/2609.21521v1) · [PDF](https://arxiv.org/pdf/2609.21521v1)
  - Decomposes video hallucination into sentence-wise verification of dense event descriptions, diagnosing missed detections by video dynamics, duration and caption source.

- **[2026-07][MoHallBench] MoHallBench: A Benchmark for Motion Hallucination in Video Large Language Models** [arXiv 2026] [Paper](https://arxiv.org/pdf/2607.01117v2) · [PDF](https://arxiv.org/pdf/2607.01117v2)
  Separate action recognition from rejection of absent actions using co-occurrence priors, missing outcomes and fine-grained similarity, with paired query wording.

- **[2026-07][HalluAudio] HalluAudio: A Comprehensive Benchmark for Hallucination Detection in Large Audio-Language Models** [ACL 2026 main long] [Paper](https://aclanthology.org/2026.acl-long.1797/) · [PDF](https://aclanthology.org/2026.acl-long.1797.pdf) · [Code](https://github.com/Feiyuzhao25/halluaudio)
  Separate audio-grounded accuracy, affirmative bias and false refusals across speech, environmental sound and music.


[![Connect audio construction, prompts and output validity in one protocol](assets/figures/halluaudio-fig-01.png)](assets/figures/halluaudio-fig-01.png)

**Connect audio construction, prompts and output validity in one protocol.** HalluAudio separates speech, sound and music construction, applies unified prompts and validates generated outputs against ground truth before behavioural analysis. Register valid responses, Yes/No decisions, counts and open answers separately, pairing evidence conditions with refusals and call budgets.

Figure 1 · Feiyu Zhao et al. · [Paper](https://aclanthology.org/2026.acl-long.1797/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-06][VidPair-Halluc] No Place to Hide: Benchmarking Video Hallucination with Background-Controlled Pairs** [ECCV 2026 (accepted, Poster)] [Paper](https://arxiv.org/abs/2606.31933) · [PDF](https://arxiv.org/pdf/2606.31933v1) · [Project](https://jethrojames.github.io/VidPair-Halluc/)
  Hold backgrounds approximately similar while changing foreground facts or event order, testing whether answers track the queried difference across video pairs.

- **[2026-06][MotionHalluc / PPV] MotionHalluc: Diagnosing Kinematic Hallucinations in Fine-Grained Motion Reasoning** [NeurIPS 2026, Evaluations and Datasets (accepted, Poster)] [Paper](https://arxiv.org/abs/2606.23061v2) · [PDF](https://arxiv.org/pdf/2606.23061v2) · [Code](https://github.com/Leocoding0971/MotionHalluc)
  Diagnose paired-motion direction,body-part attribution and phase alignment,then verify judgments using executable kinematic measurements.

- **[2026-05][MM-Snowball] MM-Snowball: Evaluating and Mitigating Hallucination Snowballing in Multimodal Multi-Turn Dialogue** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/jiang26t.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiang26t/jiang26t.pdf) · [Code](https://github.com/FRENKIE-CHIANG/MM-Snowball)
  - Construct visual-QA trajectories with fixed erroneous histories, measure resistance to false premises through joint cross-turn success, and intervene through entropy-triggered visual reinjection and logit blending of contextual and history-free visual streams.

- **[2026-04][ACPO] Don't Let the Video Speak: Audio-Contrastive Preference Optimization for Audio-Visual Language Models** [ECCV 2026 (accepted, Poster)] [Paper](https://arxiv.org/abs/2604.14129) · [PDF](https://arxiv.org/pdf/2604.14129v2) · [Project](https://vision.cs.utexas.edu/projects/acpo/)
  Supervise audio attribution and sensitivity to audio swaps separately, reducing visually induced sound claims while tracking video-side content costs.

- **[2026-01][OmniVCHall / TriCD] Learning to Decode Against Compositional Hallucination in Video Multimodal Large Language Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xing26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xing26h/xing26h.pdf) · [Code](https://github.com/BMRETURN/OmniVCHall)
  OmniVCHall separates single and compositional video questions through minimal sufficient sets of evidence types. TriCD trains a perturbation controller and saliency gate for joint original, positive and negative decoding paths.

- **[2026-01][MAD] MAD: Modality-Adaptive Decoding for Mitigating Cross-Modal Hallucinations in Multimodal Large Language Models** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chung_MAD_Modality-Adaptive_Decoding_for_Mitigating_Cross-Modal_Hallucinations_in_Multimodal_Large_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chung_MAD_Modality-Adaptive_Decoding_for_Mitigating_Cross-Modal_Hallucinations_in_Multimodal_Large_CVPR_2026_paper.pdf) · [Code](https://github.com/top-yun/MAD)
  Estimate whether a query requires audio, video or both, then weight modality-specific contrastive decoding signals.

- **[2026][CH-Risk / CH-M] Unstitching the Chimera: Frame-Level Risk and Train-Free Mitigation for Video Hallucination** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Unstitching_the_Chimera_Frame-Level_Risk_and_Train-Free_Mitigation_for_Video_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Unstitching_the_Chimera_Frame-Level_Risk_and_Train-Free_Mitigation_for_Video_CVPR_2026_paper.pdf)
  Diagnose combinations of individually real but temporally incompatible events, then gate a two-stage attention correction with frame-level risk.

- **[2025-12][DualityVidQA / DNA-Train] Taming Hallucinations: Boosting MLLMs' Video Understanding via Counterfactual Video Generation** [CVPR 2026 Findings] [Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Huang_Taming_Hallucinations_Boosting_MLLMs_Video_Understanding_via_Counterfactual_Video_Generation_CVPRF_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026F/papers/Huang_Taming_Hallucinations_Boosting_MLLMs_Video_Understanding_via_Counterfactual_Video_Generation_CVPRF_2026_paper.pdf) · [Project](https://amap-ml.github.io/Taming-Hallucinations/)
  Train on same-question/different-answer original/countercommonsense videos and evaluate both-correct pairs;advantage-L1 balancing does not ensure equal gradient-vector contributions.

- **[2025-12][SEASON] SEASON: Mitigating Temporal Hallucination in Video Large Language Models via Self-Diagnostic Contrastive Decoding** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_SEASON_Mitigating_Temporal_Hallucination_in_Video_Large_Language_Models_via_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wu_SEASON_Mitigating_Temporal_Hallucination_in_Video_Large_Language_Models_via_CVPR_2026_paper.pdf) · [Project](https://chriswu018.github.io/season/)
  Construct a temporally homogenized negative representation and allocate spatial/temporal contrast using frame-attention divergence, reporting deterministic task subsets and countervailing changes.

- **[2025-12][SANTA] Mitigating Object and Action Hallucinations in Multimodal LLMs via Self-Augmented Contrastive Alignment** [WACV 2026] [Paper](https://openaccess.thecvf.com/content/WACV2026/html/Chang_Mitigating_Object_and_Action_Hallucinations_in_Multimodal_LLMs_via_Self-Augmented_WACV_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/WACV2026/papers/Chang_Mitigating_Object_and_Action_Hallucinations_in_Multimodal_LLMs_via_Self-Augmented_WACV_2026_paper.pdf) · [Project](https://kpc0810.github.io/santa/)
  Combine model-generated negatives with object-track/action-phrase alignment,and separate original lexical scores from proposed weighted metrics.

- **[2025-03][HAVEN] Exploring Hallucination of Large Multimodal Models in Video Understanding: Benchmark, Analysis and Mitigation** [TACL 2026] [Paper](https://aclanthology.org/2026.tacl-1.116/) · [PDF](https://aclanthology.org/2026.tacl-1.116.pdf) · [Code](https://github.com/Hongcheng-Gao/HAVEN)
  Benchmark video hallucination and separately train text-based reasoning revision and tool-based reasoning with retrievable frame evidence.

### Multi-image evidence and source binding

- **[2026-11][LIVE / MAP] LIVE: An LLM-assisted Multi-Image Visual Hallucination Evaluation Benchmark** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.35892v1) · [PDF](https://arxiv.org/pdf/2611.35892v1)
  Evaluate six visual tasks in similar and diverse four-image contexts, equally weighting target-subset granularities.

- **[2026-11][SGTD] Support-Guided Triadic Decoding for Hallucination Mitigation in Multimodal Dialogue with LVLMs** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.25535) · [PDF](https://arxiv.org/pdf/2611.25535v1)
  Selectively reduce unsupported historical answers while preserving factual dialogue context.

- **[2026-10][Target-Binding] Target-Binding Hallucination: A Position-Controlled Diagnostic for Multimodal LLMs in Multi-Image Contexts** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.691/) · [PDF](https://aclanthology.org/2026.emnlp-main.691.pdf)
  Separate globally unsupported negatives from objects supported only by distractor images, using paired removal and channel controls to diagnose source binding.

- **[2026-08][MIOH] Fine-Grained Multi Image Object Hallucination Benchmark** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Fine-Grained_Multi_Image_Object_Hallucination_Benchmark_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Min_Fine-Grained_Multi_Image_Object_Hallucination_Benchmark_CVPR_2026_paper.pdf)
  Cross object tasks with multi-image reasoning patterns and adversarial pressure to diagnose counting, attribute binding and spatial errors.

### Training alignment, preferences and rewards

- **[2026-11][TRIPO] Beyond Perfect Noise Models: Robust Preference Optimization for Vision-Language Alignment** [arXiv 2026] [Paper](https://arxiv.org/abs/2612.00564) · [PDF](https://arxiv.org/pdf/2612.00564v1)
  Combine a learned preference-flip matrix with reward-margin-adaptive GCE to examine hallucination/coverage trade-offs under imperfect labels.

- **[2026-11][Beyond Seeing] Beyond Seeing: Fine-Grained Preference Validation and Severity-Aware Alignment for Mitigating Visual Hallucinations in Vision-Language Models** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.20478) · [PDF](https://arxiv.org/pdf/2611.20478v1)
  Study judged preference retention, chosen-answer repair and severity margins while preserving benchmark-dependent and negative results.

- **[2026-11][Perception–Reasoning Rewards] Disentangling Perception and Reasoning in Multimodal LLMs via Reward Design** [AACL-IJCNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-aacl.117/) · [PDF](https://aclanthology.org/2026.findings-aacl.117.pdf)
  Compare six rewards on deterministically text-renderable visual puzzles to separate perception and calculation failures,and show that format/long-reasoning rewards do not directly supervise visual fidelity.

- **[2026-10][SARE] Beyond Superficial Unlearning: Sharpness-Aware Robust Erasure of Hallucinations in Multimodal LLMs** [EMNLP 2026 main] [Paper](https://aclanthology.org/2026.emnlp-main.2352/) · [PDF](https://aclanthology.org/2026.emnlp-main.2352.pdf)
  Evaluate whether object-hallucination suppression persists after relearning, later fine-tuning and adversarial prompts.

- **[2026-10][RC-DPO] Reasoning Matters: Mitigate Hallucination in Multimodal Large Reasoning Models via Reasoning-Conditioned Preference Optimization** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.376/) · [PDF](https://aclanthology.org/2026.emnlp-main.376.pdf)
  Add a preference for the same preferred answer under good versus bad reasoning conditions alongside whole-response DPO.

- **[2026-08][INFUSE] Hallucination Mitigation for Large Vision-Language Models via Implicit Feature Stabilization** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.29924) · [PDF](https://arxiv.org/pdf/2608.29924v1)
  Stabilize representations within each modality before cross-modal alignment, distinguishing perturbation-relative output stability from absolute hallucination reduction.

- **[2026-08][Re3Cap] Re3Cap: Retrieval-Guided Refinement for Image Captioning Enhancement via Reinforcement Learning** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2117/) · [PDF](https://arxiv.org/pdf/2608.21305v1)
  - Use semantic agreement and disagreement between image- and caption-retrieved descriptions to generate KEEP/ADD/REMOVE guidance, then train a caption policy without retrieval inputs from guided refinement rollouts, examining detail coverage and potential hallucination.

- **[2026-07][VisAlign] Towards Mitigating Hallucinations in Large Vision-Language Models by Refining Textual Embeddings** [ACL 2026 Findings] [Paper](https://aclanthology.org/2026.findings-acl.2086/) · [PDF](https://aclanthology.org/2026.findings-acl.2086.pdf)
  Concatenate global visual means to each text embedding and project back,measuring cross-backbone and sequential-action capability costs.

- **[2026-07][Medical-DEPO] Beyond Surface Features: Advancing Medical Vision-Language Alignment via Dynamic Evidence-Guided Preference Optimization** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1200/) · [PDF](https://aclanthology.org/2026.acl-long.1200.pdf)
  - Combine medical image/query perturbation, epoch-wise negative-response refresh and sample reweighting within DPO to study visual grounding and clinical hallucination in medical VQA and report generation.

- **[2026-06][OPPO] Clearer Sight, Fewer Lies: Oriented Pickup Preference Optimization for Multimodal Hallucination Mitigation** [NeurIPS 2026 (accepted, Poster)] [Paper](https://arxiv.org/abs/2606.29805v2) · [PDF](https://arxiv.org/pdf/2606.29805v2)
  Learn an ordered visual-evidence preference for one faithful response under attention-warped,anchored and degraded images,with span/token objectives.

- **[2026-06][P2-DPO] P2-DPO: Grounding Hallucination in Perceptual Processing via Calibration Direct Preference Optimization** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5cc19d8570ebe171ffad101fef1e4dde-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/5cc19d8570ebe171ffad101fef1e4dde-Paper-Conference.pdf) · [Code](https://github.com/ZrpChuang/P2-DPO)
  - Generate two preference types from reference-model responses under enhanced, erased and noisy visual contexts, then train LoRA with original-image DPO, noisy-image DPO and a cross-context calibration loss, balancing the objectives through a CLIP-score ratio.

- **[2026-05][Group Revision] From Failure to Feedback: Group Revision Unlocks Hard Cases in Object-Level Grounding** [CVPR 2026 main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_From_Failure_to_Feedback_Group_Revision_Unlocks_Hard_Cases_in_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_From_Failure_to_Feedback_Group_Revision_Unlocks_Hard_Cases_in_CVPR_2026_paper.pdf)
  Recover hard-case learning signals through groups of revisions and assess object-level reasoning mismatches alongside spatial grounding.

- **[2026-05][Hard Grounding Preferences] Reducing Hallucination in Multimodal Large Language Models through Hard Grounding Preference Supervision** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.16411) · [PDF](https://arxiv.org/pdf/2605.16411v4)
  Refine only a decoder under a fixed visual pathway using semantically close preferences that distinguish evidence support, overclaiming and unnecessary refusal.

- **[2026-05][IC-VCO] Learning from Fine-Grained Visual Discrepancies: Mitigating Multimodal Hallucinations via In-Context Visual Contrastive Optimization** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/deng26z.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/deng26z/deng26z.pdf)
  - Place original and edited images in one shared context and compare responses under a fixed target-image anchor. Connect multi-image training to single-image inference through dual-gated preference distillation,and construct fine-grained negatives with localized visual editing.

- **[2026-04][Hallucination-as-Cue] Understanding the Role of Hallucination in Reinforcement Post-Training of Multimodal Reasoning Models** [CVPR 2026 main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Understanding_the_Role_of_Hallucination_in_Reinforcement_Post-Training_of_Multimodal_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Understanding_the_Role_of_Hallucination_in_Reinforcement_Post-Training_of_Multimodal_CVPR_2026_paper.pdf)
  Corrupt modalities during training and testing while keeping final-answer rewards to diagnose whether reinforcement gains depend on visual evidence.

- **[2026-04][Cat-PO] Cat-PO: Cross-modal Adaptive Token-rewards for Preference Optimization in Truthful Multimodal LLMs** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b8bad5b0cc42e1ca0d47760e0d9f9449-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b8bad5b0cc42e1ca0d47760e0d9f9449-Paper-Conference.pdf) · [Code](https://github.com/gavinzzx/CatPO)
  - Fuse image-attention mass, patch concentration and visual-semantic similarity into token weights applied separately to chosen/rejected reference-policy log-ratios and token KL. Compare preference ranking, visual relevance and factual correctness as distinct quantities.

- **[2026-04][VL-MDR] Learning What Matters: Dynamic Dimension Selection and Aggregation for Interpretable Vision-Language Reward Modeling** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.906.pdf) · [PDF](https://aclanthology.org/2026.acl-long.906.pdf)
  - Model task-relevant evaluation dimensions, response-level dimension scores and task weights separately. Use the decomposed reward to construct preference pairs and assess downstream DPO alignment under the MMHal protocol.

- **[2026-03][FINER / FINER-Tuning] FINER: MLLMs Hallucinate under Fine-grained Negative Queries** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_FINER_MLLMs_Hallucinate_under_Fine-grained_Negative_Queries_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiao_FINER_MLLMs_Hallucinate_under_Fine-grained_Negative_Queries_CVPR_2026_paper.pdf) · [Code](https://github.com/ExplainableML/finer) · [Data](https://huggingface.co/datasets/xiaorui638/finer-comprecap) · [Project](https://explainableml.github.io/finer-project/)
  Test small semantic errors inside detailed queries with paired questions, then train preferences that support both confirmation and corrective rejection.

- **[2026-03][JoMPO] Joint Multimodal Preference Optimization for Fine-Grained Visual-Textual Alignment** [EACL 2026 Findings] [Paper](https://aclanthology.org/2026.findings-eacl.5/) · [PDF](https://aclanthology.org/2026.findings-eacl.5.pdf) · [Data](https://huggingface.co/datasets/arr-2025-jompo/VTC-5k)
  Combine true-image/no-image/wrong-image listwise ranking for each fixed response with symmetric text DPO,to reduce a shortcut of merely rejecting corrupted images.

- **[2026-02][C3PO] Seeing Through the Chain: Understanding and Mitigating Hallucinations in Multimodal Large Reasoning Models** [NeurIPS 2026 (accepted, Poster)] [Paper](https://arxiv.org/abs/2602.03380v3) · [PDF](https://arxiv.org/pdf/2602.03380v3) · [Code](https://github.com/ffhibnese/MLRM_Understanding_Mitigating_Hallucination)
  Compress self-generated CoTs for SFT,then combine GT-assisted CoT revision with visual/text-induced negatives and reasoning/joint-output preferences.

- **[2026][OSCAR] Online Self-Calibration Against Hallucination in Vision-Language Models** [IJCAI 2026 main] [Paper](https://ijcai.org/proceedings/2026/111) · [PDF](https://ijcai.org/proceedings/2026/0111.pdf)
  Generate iterative DPO preferences with sentence-level search and an annotated-object gate,exposing self-evaluation,labels and coverage costs.

- **[2026-02][IRIS] IRIS: Implicit Reward-Guided Internal Sifting for Mitigating Multimodal Hallucination** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26ic.html) · [PDF](https://arxiv.org/pdf/2602.01769v2) · [Code](https://github.com/TAGI-AISafety/IRIS_ICML26)
  - Warm up through labeled SFT,rank self-generated candidates using image/text-only likelihood ratios between consecutive policies,and construct preferences with reference-answer restoration before iterative textual/visual preference and anchor optimization.

- **[2026-02][MIRROR] Bridging Modality Disconnect in Self-Reflection via Closed-Loop Visually Grounded Verification** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2008/) · [PDF](https://aclanthology.org/2026.emnlp-main.2008.pdf)
  - Connect answers, reflection, regional verification and revision into a stoppable visual feedback loop. ReflectV multi-turn supervision teaches when to verify, which object to inspect and how to revise from a marked image.

- **[2025-11][LVLM-OnPolicy] Optimizing LVLMs with On-Policy Data for Effective Hallucination Mitigation** [WACV 2026] [Paper](https://openaccess.thecvf.com/content/WACV2026/html/Yu_Optimizing_LVLMs_with_On-Policy_Data_for_Effective_Hallucination_Mitigation_WACV_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/WACV2026/papers/Yu_Optimizing_LVLMs_with_On-Policy_Data_for_Effective_Hallucination_Mitigation_WACV_2026_paper.pdf) · [Code](https://github.com/MilchstraB/LVLM-OnPolicy)
  Combine binary-error selection with off-policy then on-policy DPO,and emphasize boundary pairs through stop-gradient symmetric tie weights without claiming a perfect classifier.

- **[2025-09][CASAL] Hallucination Reduction with CASAL: Contrastive Activation Steering for Amortized Learning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/11fa9df8d9c7260b04bbab1619d0a869-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/11fa9df8d9c7260b04bbab1619d0a869-Paper-Conference.pdf) · [Code](https://github.com/facebookresearch/CASAL)
  - Probe labeled inputs through repeated generation, turn differences between known/unknown residual means into offline representation targets, and train local MLP weights at a selected layer so that abstention in visual QA varies with the input.

- **[2025-09][SCPO] Mitigating Visual Hallucinations via Semantic Curriculum Preference Optimization in MLLMs** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26ie.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26ie/li26ie.pdf) · [Code](https://github.com/TAGI-AISafety/SCPO_ICML26)
  - Stage semantically similar but structurally different image-text preferences from easy through medium to hard,refresh the reference after each stage,and combine textual,visual and symmetric image/no-image relative-reward objectives.

- **[2025-08][COPO] COPO: Causal-Oriented Policy Optimization for Hallucinations of MLLMs** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Guo_COPO_Causal-Oriented_Policy_Optimization_for_Hallucinations_of_MLLMs_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2508.04182v2)
  Estimate reasoning-token sufficiency and necessity and add both causal rewards to a GRPO-style token advantage.

- **[2025-06][PostAlign] PostAlign: Multimodal Grounding as a Corrective Lens for MLLMs** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7f52f6b8f107931127eefe15429ee278-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/7f52f6b8f107931127eefe15429ee278-Paper-Conference.pdf)
  - Learn masks/boxes and textual answers through a shared LOC grounding state, represent absent referents with REJ, and supervise SIMPLE/COMPLEX routing for optional rationales. Compare localization, rejection, reasoning and hallucination benchmarks separately.

### Benchmarks and evidence-controlled evaluation

- **[2026][SVHalluc] SVHalluc: Benchmarking Speech-Vision Hallucination in Audio-Visual Large Language Models** [CVPR 2026 main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_SVHalluc_Benchmarking_Speech-Vision_Hallucination_in_Audio-Visual_Large_Language_Models_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_SVHalluc_Benchmarking_Speech-Vision_Hallucination_in_Audio-Visual_Large_Language_Models_CVPR_2026_paper.pdf)
  Separate semantic correspondence between speech and visual events from their relative temporal alignment.

### Detection, editing and factual repair

- **[2026-10][ClueTracer] ClueTracer: Question-to-Vision Clue Tracing for Training-Free Hallucination Suppression in Multimodal Reasoning** [EMNLP 2026 main] [Paper](https://aclanthology.org/2026.emnlp-main.1556/) · [PDF](https://aclanthology.org/2026.emnlp-main.1556.pdf)
  Trace question-relevant attention through an initial reasoning chain to image patches, then revisit the image with focused crops; distinguish labeled layer calibration from online region selection.

- **[2026-04][ADS/CGC] Beyond the Global Scores: Fine-Grained Token Grounding as a Robust Detector of LVLM Hallucinations** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Nguyen_Beyond_the_Global_Scores_Fine-Grained_Token_Grounding_as_a_Robust_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Nguyen_Beyond_the_Global_Scores_Fine-Grained_Token_Grounding_as_a_Robust_CVPR_2026_paper.pdf)
  Detect object-span hallucinations using patch-attention compactness and local token–patch compatibility, retaining annotation,base-rate and full-feature extraction conditions.

- **[2026][SADT / LLCC] Same Attention, Different Truths: Put Logit-Lens over Visual Attention to Detect and Mitigate LVLM Object Hallucination** [CVPR 2026 main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Same_Attention_Different_Truths_Put_Logit-Lens_over_Visual_Attention_to_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_Same_Attention_Different_Truths_Put_Logit-Lens_over_Visual_Attention_to_CVPR_2026_paper.pdf) · [Code](https://github.com/wzczc/SADT)
  Check whether strongly attended image states decode to semantics compatible with an output object, then use masking behavior to choose a mitigation route.

### Selective detection, calibration and verification

- **[2026-10][BRACS] Mitigating Hallucination in Vision-Language Models through Barrier-Regulated Adaptive Closed-form Steering** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1662/) · [PDF](https://aclanthology.org/2026.emnlp-main.1662.pdf)
  Trigger an analytic hidden-state correction from mean pre-softmax visual energy,with explicit linear-interface,threshold-residual and parameter-selection conditions.

- **[2026-10][GLVAC] Mitigating Object Hallucination in MLLMs with Global-to-Local Visual Attention Correction** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2272/) · [PDF](https://aclanthology.org/2026.emnlp-main.2272.pdf)
  Compute a second visual-attention path only after an entropy trigger,andadopt it only when its maximum vocabulary probability exceeds the global path.

- **[2026-10][RVSD] RVSD: Retrieval Vision Sparse Decoding for Mitigating Visual Hallucinations in Large Vision-Language Models** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2009/) · [PDF](https://aclanthology.org/2026.emnlp-main.2009.pdf)
  Retain pruned visual tokens in an internal deferred bank and use intermediate entropy to trigger one retrieval/temporary Gram-map injection.

- **[2026-10][LENS] LENS: Exploiting the Cross-View Stability Gap for Hallucination Mitigation in Medical Vision–Language Models** [EMNLP 2026 main] [Paper](https://aclanthology.org/2026.emnlp-main.88/) · [PDF](https://aclanthology.org/2026.emnlp-main.88.pdf)
  Combine constrained cross-view stability with medical preference learning and token decoding, retaining stable-error and missed-finding boundaries.

- **[2026-10][TIGER] Self-Correction Can Amplify Hallucinations: Fact-Level Repair with Graph-Based Evidence Routing in Multimodal Generation** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.641/) · [PDF](https://aclanthology.org/2026.emnlp-main.641.pdf) · [Code](https://github.com/kzhao5/tiger)
  Isolate observation and output-claim extraction, then schedule local repair by graph support/conflict and coreference risk.


[![Read object errors and text fidelity by repair component](assets/figures/fact-graph-repair-fig-04.png)](assets/figures/fact-graph-repair-fig-04.png)

**Read object errors and text fidelity by repair component.** TIGER Figure 4 retains COCO component ablations L0–L3, with CHAIRs, CHAIRi and BERTScore read from their original axes and legend. Match frozen backbones, repair budgets and generation lengths when comparing atomic enumeration, risk ranking and local repair.

Figure 4 · Kaixiang Zhao et al. · [Paper](https://aclanthology.org/2026.emnlp-main.641/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-10][VisER] VisER: Visual Evidence and Reliance for Object Hallucination Detection in LVLMs** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2645/) · [PDF](https://aclanthology.org/2026.emnlp-main.2645.pdf) · [Code](https://github.com/AfsanehEB/VisER)
  Combine object-specific image evidence with image-versus-prefix reliance to detect scene-compatible unsupported mentions.

- **[2026-10][MedF2Route] MedF2Route: Evidence-Routed Graph Verification for Hallucination Detection in Clinical LVLMs** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1152/) · [PDF](https://aclanthology.org/2026.emnlp-main.1152.pdf) · [Code](https://github.com/Agentic-CliniAI/MedF2Route)
  Route clinical claims to patient text,images or medical knowledge so that general plausibility and patient-specific support are evaluated with their corresponding evidence.

- **[2026-09][MEDA] MEDA: Medical-Oriented Activation Editing for Hallucination Mitigation in Medical Large Vision-Language Model** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26fr.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26fr/wang26fr.pdf)
  - Inject imaging-manifestation knowledge and principle-ordered reference reports on an offline construction set,derive two mean activation differences,and sparsely edit medical vision-language attention heads for cross-dataset VQA and report generation.

- **[2026-07][IGS / VGD] Hallucinations Leave a Grounding Signature:Verifier-Guided Decoding for Selective Object Correction** [arXiv 2026] [Paper](https://arxiv.org/pdf/2607.27823v1) · [PDF](https://arxiv.org/pdf/2607.27823v1)
  Fit a sparse signed image/sink grounding-risk probe and use calibrated local rollback to expose a hallucination–coverage operating curve.

- **[2026-07][VLM-DeflectionBench] Benchmarking Deflection and Hallucination in Large Vision-Language Models** [ACL 2026 main long] [Paper](https://aclanthology.org/2026.acl-long.1307/) · [PDF](https://aclanthology.org/2026.acl-long.1307.pdf)
  Compare warranted abstention under insufficient retrieval with over-abstention under gold evidence using four evidence conditions for the same knowledge-intensive questions.

- **[2026-07][VL-Calibration] VL-Calibration: Decoupled Confidence Calibration for Large Vision-Language Models Reasoning** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.2074/) · [PDF](https://aclanthology.org/2026.acl-long.2074.pdf)
  - Separates confidence in visual descriptions from logical reasoning, constructs relative visual-certainty supervision from image-perturbation KL and token entropy, and applies bounded reweighting to negative-advantage tokens in the visual segment.

- **[2026-04][MM-AQA] Knowing When Not to Answer: Evaluating Abstention in Multimodal Reasoning Systems** [arXiv 2026] [Paper](https://arxiv.org/pdf/2604.14799v1) · [PDF](https://arxiv.org/pdf/2604.14799v1)
  Jointly evaluate correct answers on answerable inputs and abstention under insufficient evidence, pricing verifier-driven accuracy/coverage and call budgets.

- **[2026-04][VGMED / VGRefine] How Do Medical MLLMs Fail?  A Study on Visual Grounding in Medical Images** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/999a7fa10ed25ce8b836b14ff003ad50-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/999a7fa10ed25ce8b836b14ff003ad50-Paper-Conference.pdf) · [Data](https://guimeng-leo-liu.github.io/Medical-MLLMs-Fail/)
  - Medical visual-grounding background: expert-screened regional questions and attention-alignment metrics diagnose evidence localization, while cross-domain head selection and question-to-image gating improve medical VQA. Listed separately as diagnostic background.

- **[2026-03][TACO] Taming Object Hallucinations with Verified Atomic Confidence Estimation** [EACL 2026 main long] [Paper](https://aclanthology.org/2026.eacl-long.252/) · [PDF](https://aclanthology.org/2026.eacl-long.252.pdf)
  Decompose compound answers into atomic binary questions,and use paraphrase agreement and available output probabilities to support verification and revision.

- **[2026-03][HALP] HALP: Detecting Hallucinations in Vision-Language Models without Generating a Single Token** [EACL 2026 main] [Paper](https://aclanthology.org/2026.eacl-long.287/) · [PDF](https://aclanthology.org/2026.eacl-long.287.pdf) · [Code](https://github.com/Zesearch/HALP)
  Probe final-query representations before generation to predict a fixed answer-policy risk,separating AUROC,abstention precision and cross-task failures.

- **[2025-12][ARM-Thinker] ARM-Thinker: Reinforcing Multimodal Generative Reward Models with Agentic Tool Use and Visual Reasoning** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Ding_ARM-Thinker_Reinforcing_Multimodal_Generative_Reward_Models_with_Agentic_Tool_Use_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Ding_ARM-Thinker_Reinforcing_Multimodal_Generative_Reward_Models_with_Agentic_Tool_Use_CVPR_2026_paper.pdf) · [Code](https://github.com/InternLM/ARM-Thinker)
  Train a multimodal reward model to crop,retrieve and verify before judging,with staged tool rewards;direct hallucination evidence comes from a VL-RewardBench subset.

### Agent evidence and action risk

- **[2026-11][EVA] EVA: Evidence-seeking Visual Agent for Hallucination-Resistant Multimodal Reasoning** [NeurIPS 2026 (accepted, Poster)] [Paper](https://arxiv.org/abs/2611.33706v1) · [PDF](https://arxiv.org/pdf/2611.33706v1) · [Code](https://github.com/oceanflowlab/EVA)
  Combine iterative tool replanning,same-evidence answer verification and fast/slow routing,with matched-tool and matched-evidence controls.

- **[2026-10][EVIAMAD] Perceive, Localize, Reflect: Evidence-Anchored Multi-Agent Debate for MLLM Hallucination Mitigation** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1597/) · [PDF](https://aclanthology.org/2026.emnlp-main.1597.pdf)
  Expose global/detail disagreements,then anchor reflection with a predicted crop and selected guidance tokens while reallocating sink attention.

- **[2026-10][ECA] Hallucination as Exploit: Evidence-Carrying Multimodal Agents** [EMNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.871/) · [PDF](https://aclanthology.org/2026.findings-emnlp.871.pdf)
  Evaluate unsupported claims that trigger actions,and separate evidence-extractor reliability from deterministic authorization.

- **[2026-04][3D-VCD] 3D-VCD: Hallucination Mitigation in 3D-LLM Embodied Agents through Visual Contrastive Decoding** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Ogunleye_3D-VCD_Hallucination_Mitigation_in_3D-LLM_Embodied_Agents_through_Visual_Contrastive_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Ogunleye_3D-VCD_Hallucination_Mitigation_in_3D-LLM_Embodied_Agents_through_Visual_Contrastive_CVPR_2026_paper.pdf)
  Contrast structured object-centric3D scene/task contexts at decoding time,with separate object/state errors and per-step dual-stream costs.

- **[2026][GUI-HalluBench] Exposing and Evaluating Hallucinations for GUI Grounding** [CVPR 2026 main] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Exposing_and_Evaluating_Hallucinations_for_GUI_Grounding_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Exposing_and_Evaluating_Hallucinations_for_GUI_Grounding_CVPR_2026_paper.pdf)
  Separate confusion among existing GUI elements from fabricated absent targets, measuring parsing, localization and explicit rejection in English and Chinese.

### Inference-time attention, representations and KV

- **[2026-11][Grounding-guided Heads] The Model Knows Where to Look: Visual-Grounding-Guided Head Suppression for Mitigating Hallucination in LVLMs** [AACL-IJCNLP 2026 main long] [Paper](https://aclanthology.org/2026.aacl-long.152/) · [PDF](https://aclanthology.org/2026.aacl-long.152.pdf)
  Select visual-sensitive trigger heads and hallucination heads separately offline,then gate suppression per token.

- **[2026-10][CFVI] Correlation-Flip Visual Injection for Hallucination Mitigation in Large Vision-Language Models** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1161/) · [PDF](https://aclanthology.org/2026.emnlp-main.1161.pdf) · [Code](https://github.com/Cili02/CFVI)
  Select visual tokens whose within-layer alignment changes sign from anchor to final layer, then inject weighted anchor representations into final generation states.

- **[2026-10][ROT] ROT: Rotating Hidden States towards Contextual Vectors for Hallucination Mitigation in LVLMs** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1442/) · [PDF](https://aclanthology.org/2026.emnlp-main.1442.pdf)
  Trigger middle-layer directional steering from separately normalized modality contexts, followed by representation smoothing in later layers.


[![Read contextual-deviation indicators along layer coordinates](assets/figures/rot-fig-03.png)](assets/figures/rot-fig-03.png)

**Read contextual-deviation indicators along layer coordinates.** ROT Figure 3 shows contextual-deviation indicator E across LLaVA-1.5-7B layers, retaining the selected range, threshold and complete layer axis. Evaluate this diagnostic distribution separately from hallucination labels, rotation interventions and final capabilities when comparing layer selection and budgets.

Figure 3 · Yijing Du et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1442/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-09][VQ Routing Circuit] Where Hallucinations Live: A Cross-Architecture Circuit in VQ-Tokenized Vision-Language Models** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2005/) · [PDF](https://arxiv.org/pdf/2609.29048v1)
  Use a three-gate architecture diagnostic and frozen-backbone projector controls to locate early VQ routing, separating binary calibration from caption factuality.

- **[2026-08][DAC] Dynamic Alignment Compensation for Hallucination Mitigation in Large Vision-Language Models** [EMNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.161/) · [PDF](https://aclanthology.org/2026.findings-emnlp.161.pdf)
  Trigger residual compensation from layer/token feature-softmax JS divergence,and report near-baseline cost alongside output-coverage tradeoffs.

- **[2026-07][LAD] Latent Attention Denoising: A Training-Free Energy-Based Framework for Mitigating Hallucinations in Vision-Language Models** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1327/) · [PDF](https://aclanthology.org/2026.acl-long.1327.pdf)
  Inject a sink-aware visual drift into attention logits,with gated deterministic prefill andstochastic decoding,while separating the operational update from sampling interpretations.

- **[2026-07][HAVAE / HABI] Vocabulary Hijacking in LVLMs: Unveiling Critical Attention Heads by Excluding Inert Tokens to Mitigate Hallucination** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1782/) · [PDF](https://aclanthology.org/2026.acl-long.1782.pdf)
  Identify inert visual tokens from cross-layer vocabulary traces, select heads using grounded-object non-hijacked attention, and reinforce their visual weights.

- **[2026-07][DAID] Spotlight and Shadow: Attention-Guided Dual-Anchor Introspective Decoding for MLLM Hallucination Mitigation** [ACL 2026 Findings] [Paper](https://aclanthology.org/2026.findings-acl.646/) · [PDF](https://aclanthology.org/2026.findings-acl.646.pdf)
  Choose positive/negative intermediate-layer anchors from token-wise visual attention,and combine their logits with final-layer decoding.

- **[2026-07][AHEAD] AHEAD: Attention Head Energy-Aware Dynamics for Hallucination Mitigation in MLLMs** [ACL 2026 Findings] [Paper](https://aclanthology.org/2026.findings-acl.425/) · [PDF](https://aclanthology.org/2026.findings-acl.425.pdf)
  Train two shared networks from labeled visual-alignment and language-promotion proxies to reweight heads dynamically,separating operations from energy analogies.

- **[2026-07][CEI] Inject to Heal: Alleviating hallucination in LVLMs via Context Embedding Injection** [ACL 2026 Findings] [Paper](https://aclanthology.org/2026.findings-acl.2048/) · [PDF](https://aclanthology.org/2026.findings-acl.2048.pdf) · [Code](https://github.com/mehrdadfazli/CEI)
  Anchor generation to the initial image/text prompt final-layer state,and separate static mixing from a two-forward risk controller.

- **[2026-05][CAS] Beyond Visual Neglect: Context-Preference Activation Steering for Mitigating MLLM Hallucinations** [EMNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.1156/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1156.pdf) · [Code](https://github.com/wss7/CAS)
  Fit signed context directions along two conflict axes,and show model-dependent counterexamples to universally increasing visual reliance.

- **[2026-05][DualPath] Dual-Pathway Circuits of Object Hallucination in Vision-Language Models** [NeurIPS 2026 (accepted, Poster)] [Paper](https://arxiv.org/abs/2605.13156v2) · [PDF](https://arxiv.org/pdf/2605.13156v2) · [Code](https://github.com/jiaxin26/DualPath-VLM)
  Probe grounding and hallucination pathways across five backbones with matched component scaling,static directions and random controls,including transfer across error types.

- **[2026-04][Focus Matters] Focus Matters: Attention-Value Dynamics for Efficient Hallucination Mitigation in Vision-Language Models** [NeurIPS 2026 (accepted, Poster)] [Paper](https://arxiv.org/abs/2604.03556v2) · [PDF](https://arxiv.org/pdf/2604.03556v2) · [Project](https://paper.pnu-cvsp.com/FocusMatters/)
  Separate attention routing from value content in vision encoders and test low-attention interventions with matched token budgets and teacher-forced object likelihoods.

- **[2026-04][FLB] First Logit Boosting: Visual Grounding Method to Mitigate Object Hallucination in Large Vision-Language Models** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Ha_First_Logit_Boosting_Visual_Grounding_Method_to_Mitigate_Object_Hallucination_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Ha_First_Logit_Boosting_Visual_Grounding_Method_to_Mitigate_Object_Hallucination_CVPR_2026_paper.pdf) · [Code](https://github.com/jiwooha20/FLB)
  Cache the initial vocabulary-logit vector and reuse it with an increasing weight, separating object-token anchoring from article effects and their task-dependent trade-offs.

- **[2026-04][AGE] Imitating the Truth: Attention-aware Truth-Guided Enhancement for Hallucination Mitigation in Large Vision-Language Models** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/48d467d310502791a97d05d1631c5b0f-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/48d467d310502791a97d05d1631c5b0f-Paper-Conference.pdf)
  - Builds a visual direction from attention differences between annotated real/hallucinated object mentions, adds it to late-layer visual aggregation and reinforces middle-layer text aggregation for LLaVA.

- **[2026-03][LTS-FS] Locate-then-Sparsify: Attribution Guided Sparse Strategy for Visual Hallucination Mitigation** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Dang_Locate-then-Sparsify_Attribution_Guided_Sparse_Strategy_for_Visual_Hallucination_Mitigation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Dang_Locate-then-Sparsify_Attribution_Guided_Sparse_Strategy_for_Visual_Hallucination_Mitigation_CVPR_2026_paper.pdf)
  Allocate existing Nullu/VTI steering across layers using labeled token/sentence attribution,with explicit layer-count,total-strength and coverage controls.

- **[2026-03][CIPHER] Fighting Hallucinations with Counterfactuals: Diffusion-Guided Perturbations for LVLM Hallucination Suppression** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Dastmalchi_Fighting_Hallucinations_with_Counterfactuals_Diffusion-Guided_Perturbations_for_LVLM_Hallucination_Suppression_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Dastmalchi_Fighting_Hallucinations_with_Counterfactuals_Diffusion-Guided_Perturbations_for_LVLM_Hallucination_Suppression_CVPR_2026_paper.pdf) · [Project](https://hamidreza-dastmalchi.github.io/cipher-cvpr2026/)
  Build an offline low-rank subspace from diffusion-edited images with fixed captions,then remove its hidden-state components during token generation.

- **[2026-03][AdaIAT] AdaIAT: Adaptively Increasing Attention to Generated Text to Alleviate Hallucinations in LVLM** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhong_AdaIAT_Adaptively_Increasing_Attention_to_Generated_Text_to_Alleviate_Hallucinations_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhong_AdaIAT_Adaptively_Increasing_Attention_to_Generated_Text_to_Alleviate_Hallucinations_CVPR_2026_paper.pdf) · [Code](https://github.com/XianguiKang/AdaIAT)
  Increase attention to generated history using layer-wise trigger thresholds and head-specific ratios, jointly evaluating object errors, object F1 and lexical diversity.

- **[2026-02][Scalpel] Scalpel: Fine-Grained Alignment of Attention Activation Manifolds via Mixture Gaussian Bridges to Mitigate Multimodal Hallucination** [WACV 2026] [Paper](https://openaccess.thecvf.com/content/WACV2026/html/Shi_Scalpel_Fine-Grained_Alignment_of_Attention_Activation_Manifolds_via_Mixture_Gaussian_WACV_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/WACV2026/papers/Shi_Scalpel_Fine-Grained_Alignment_of_Attention_Activation_Manifolds_via_Mixture_Gaussian_WACV_2026_paper.pdf)
  Fit per-head Gaussian mixtures to trusted/perturbed activations,and steer online by matched-component mean differences,separating bridge theory from the implemented approximation.

- **[2026-02][ResDec] Residual Decoding: Mitigating Hallucinations in Large Vision-Language Models via History-Aware Residual Guidance** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Residual_Decoding_Mitigating_Hallucinations_in_Large_Vision-Language_Models_via_History-Aware_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Residual_Decoding_Mitigating_Hallucinations_in_Large_Vision-Language_Models_via_History-Aware_CVPR_2026_paper.pdf)
  Reuse already computed historical logits to guide current decoding through a JSD-selected window, with measured latency/memory changes and explicit interpretation of candidate surprisal.

- **[2026-02][DMAS] Dynamic Multimodal Activation Steering for Hallucination Mitigation in Large Vision-Language Models** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0480adaf62a918405a5e3b1031e0c056-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0480adaf62a918405a5e3b1031e0c056-Paper-Conference.pdf)
  - Retrieve truthfulness activation directions by question semantics and add a separately selected visual contrast direction to attention heads, combining both interventions during generation while keeping backbone weights fixed.

- **[2026-01][SGRS / LocoRE] Hallucination Begins Where Saliency Drops** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/196c8da9209b1977408d8771c4e7ee56-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2601.20279v1) · [Code](https://github.com/zhangbaijin/LVLMs-Saliency)
  Separate gradient-based candidate rejection from recent-output attention reinforcement, retaining historical-grounding assumptions, configuration discrepancies and prediction-index alignment.

- **[2026-01][ACG] Attention-Space Contrastive Guidance for Efficient Hallucination Mitigation in LVLMs** [CVPR 2026 Findings] [Paper](https://arxiv.org/abs/2601.13707v3) · [PDF](https://openaccess.thecvf.com/content/CVPR2026F/papers/Jo_Attention-Space_Contrastive_Guidance_for_Efficient_Hallucination_Mitigation_in_LVLMs_CVPRF_2026_paper.pdf)
  Reuse Q/K/V within one forward pass,mask visual keys for a contrastive surrogate and orthogonalize guidance,comparing full/early-layer cost and factuality.

- **[2026-01][AFTER] AFTER: Mitigating the Object Hallucination of LVLM via Adaptive Factual-Guided Activation Editing** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/96ee35c170cb8720033b16259c305da9-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/96ee35c170cb8720033b16259c305da9-Paper-Conference.pdf) · [Code](https://github.com/wytbwytb/AFTER)
  Build general activation directions from annotation-derived factual text versus images, then fit query-specific per-head offsets, separating factual preparation and online inference costs.

- **[2025-12][SAVE] SAVE: Sparse Autoencoder-Driven Visual Information Enhancement for Mitigating Object Hallucination** [WACV 2026] [Paper](https://openaccess.thecvf.com/content/WACV2026/html/Park_SAVE_Sparse_Autoencoder-Driven_Visual_Information_Enhancement_for_Mitigating_Object_Hallucination_WACV_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/WACV2026/papers/Park_SAVE_Sparse_Autoencoder-Driven_Visual_Information_Enhancement_for_Mitigating_Object_Hallucination_WACV_2026_paper.pdf) · [Code](https://github.com/wiarae/SAVE)
  Train backbone/layer-specific SAEs to identify correct-versus-incorrect object-QA features,then add a decoder direction while budgeting calibration and SAE training.

- **[2025-10][SHIELD] SHIELD: Suppressing Hallucinations In LVLM Encoders via Bias and Vulnerability Defense** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cae31fa913f140b3126036cc474fd461-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/cae31fa913f140b3126036cc474fd461-Paper-Conference.pdf) · [Code](https://github.com/hukcc/SHIELD)
  - Combine caption-conditioned residual token weighting, subtraction of mean noise features and an adversarial-image contrastive branch at the visual interface, keeping model weights fixed while accounting for preparation and decoding costs.

### Benchmarks, negative examples and cross-language evaluation

- **[2026-11][SEAM] SEAM: A Self-Evolving and Adaptive Probing Framework for Automatic MLLM Hallucination Evaluation** [arXiv 2026] [Paper](https://arxiv.org/pdf/2611.34598v1) · [PDF](https://arxiv.org/pdf/2611.34598v1)
  Constrain target-specific dual-loop probing by validity gates and freeze trajectory-derived construction rules after validation.

- **[2026-11][Beyond-Brevity Audit] What Does Anti-Hallucination Training Buy? Saying Less, Cheap Pruning, and the Rest** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.25814) · [PDF](https://arxiv.org/pdf/2611.25814v1)
  Separate old hallucination removal into position-matched pruning andprobe-reproducible remainder,andprice preference labels against matched-recall/random controls.

- **[2026-11][K-Prism] K-Prism: A Korean Diagnostic Benchmark for Multi-faceted Hallucination in Vision-Language Models** [AACL-IJCNLP 2026 main short] [Paper](https://aclanthology.org/2026.aacl-short.41/) · [PDF](https://aclanthology.org/2026.aacl-short.41.pdf)
  Diagnose factual,reasoning and misleading questions under shared Korean evidence,and test explicit uncertainty choices after evidence removal.

- **[2026-10][Internal-Signal Audit] Robustness of Internal Signals for Hallucination Detection in Vision-Language Models** [NeurIPS 2026, Evaluations and Datasets (accepted, Poster)] [Paper](https://arxiv.org/abs/2610.27041v2) · [PDF](https://arxiv.org/pdf/2610.27041v2) · [Code](https://github.com/princetonvisualai/hallucination-detection-robustness)
  Audit seven internal detectors using token-position,blank-image and small-object-first controls,and quantify complementary signals.

- **[2026-10][ClinHallu] ClinHallu: A Benchmark for Diagnosing Stage-Wise Hallucinations in Medical MLLM Reasoning** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.247/) · [PDF](https://aclanthology.org/2026.emnlp-main.247.pdf) · [Code](https://github.com/alibaba-damo-academy/ClinHallu)
  Use reference-stage replacement for conditional V/K/R error rates, paired answer fixes/breaks and trace-supervision comparisons.

- **[2026-10][OmniHallu] OmniHallu: Unified Hallucination Detection for Cross-Modal Comprehension and Generation in Multimodal Large Language Models** [EMNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.644/) · [PDF](https://aclanthology.org/2026.findings-emnlp.644.pdf)
  Unify six cross-modal detection tasks with atomic claims,modality experts and an aggregator,and train a verifier to select when expensive experts are needed.

- **[2026-10][PROVENA-MED] PROVENA-MED: Benchmarking Provenance Faithfulness in Multimodal Clinical Reasoning** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2393.pdf) · [PDF](https://aclanthology.org/2026.emnlp-main.2393.pdf) · [Code](https://github.com/Wizaaard/PROVENA-MED)
  - Decompose multimodal clinical answers into claims with typed evidence IDs. Evaluate resolvability, support, model sensitivity, coverage, diagnosis and rule-based safety separately, alongside budgeted evidence requests.

- **[2026-09][ReassessHalVLM] Does Playing it Safe Count as Faithfulness? Reassessing LVLM Hallucination Mitigation Methods** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.01888) · [PDF](https://arxiv.org/pdf/2609.01888v1) · [Code](https://github.com/mehrdadfazli/AssessHalVLM)
  Audit error,information retention and capability jointly across inference interventions,retaining Pareto counterexamples andconfiguration-specific comparisons.

- **[2026-09][Diffusion Reliability] Reliability Challenges in Diffusion Vision–Language Models** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2561/) · [PDF](https://aclanthology.org/2026.emnlp-main.2561.pdf)
  Evaluate object hallucination, linguistic errors, demographic-label agreement and answer-length bias across six diffusion vision-language models, with frozen-weight decoding controls for fluency and factual support.

- **[2026-07][DocHallu] Perceptual Hallucination in Vision–Language Models: Definition, Analysis and Verification** [ACL 2026 Findings] [Paper](https://aclanthology.org/2026.findings-acl.1237/) · [PDF](https://aclanthology.org/2026.findings-acl.1237.pdf) · [Data](https://huggingface.co/datasets/IB99/DocHallu)
  Measure completion of invisible document content with original/damaged pairs,and separate unanimous human-positive rates,activation-patching probes and filtering coverage.

- **[2026-05][QUACK] QUACK: Questioning, Understanding, and Auditing Communicated Knowledge in Multimodal Social Deduction Agents** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.687/) · [PDF](https://aclanthology.org/2026.emnlp-main.687.pdf) · [Code](https://github.com/New-Ground-AI/QUACK)
  - Audit multimodal agents’ location, sighting and activity claims against replayable engine trajectories. Separate game outcomes, behavioral trajectories and statement grounding, with distinct measures for spatial hallucination, accusation evidence and strategic falsehoods.

- **[2026-03][GHOST-MRC] GHOST: Getting to the Bottom of Hallucinations with A Multi-round Consistency Benchmark** [WACV 2026] [Paper](https://openaccess.thecvf.com/content/WACV2026/html/VS_GHOST_Getting_to_the_Bottom_of_Hallucinations_with_A_Multi-round_WACV_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/WACV2026/papers/VS_GHOST_Getting_to_the_Bottom_of_Hallucinations_with_A_Multi-round_WACV_2026_paper.pdf) · [Project](https://vibashan.github.io/ghost-web/)
  Group object/attribute/relation positives with three hard negatives per object,and clarify object-wise scoring separately from the distinct GHOST image-attack paper.

- **[2026-03][INFACT] INFACT: A Diagnostic Benchmark for Induced Faithfulness and Factuality Hallucinations in Video-LLMs** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.2062/) · [PDF](https://aclanthology.org/2026.acl-long.2062.pdf) · [Code](https://github.com/yangjunqi1217/INFACT)
  - Separate video-evidence faithfulness from world-knowledge factuality. Paired label-preserving perturbations and temporal disruption measure retention of correct answers and departure from the original answer as distinct behaviors.

- **[2026-02][Hidden-Instability] Same Answer, Different Representations: Hidden instability in VLMs** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1803/) · [PDF](https://aclanthology.org/2026.emnlp-main.1803.pdf)
  - Jointly report object-existence error direction, option scores, representation drift and vision-token structure to examine output/internal stability, including the hallucination–recall trade-off of conservative POPE answers.

- **[2025-09][GHOST] GHOST: Hallucination-Inducing Image Generation for Multimodal LLMs** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6b768359d0e8925164f61f381a748441-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2509.25178v3) · [Code](https://github.com/sudoparsa/GHOST)
  Actively generate model-specific object-hallucination probes near target-absent images, retaining attack-pool denominators, detector uncertainty and conditional transfer rates.

- **[2025-05][EmotionHallucer] EmotionHallucer: Evaluating Emotion Hallucinations in Multimodal Large Language Models** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a80546907c520409ce3c0e226c1f7e5f-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/a80546907c520409ce3c0e226c1f7e5f-Paper-Conference.pdf)
  - Separate emotion-psychology knowledge from emotion perception in text, images, audio and video. Paired basic/hallucinated questions test acceptance of grounded descriptions and rejection of distorted ones; PEP-MEK tests structured cues and self-explanation.

### Multi-image, dialogue and source binding

- **[2026-10][MVH-Bench / RSCD] Revealing Multi-View Hallucination in Large Vision-Language Models** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1181/) · [PDF](https://aclanthology.org/2026.emnlp-main.1181.pdf)
  Separate cross-instance from cross-view misbinding, then contrast clean decoding with a middle-layer query-context disruption branch.

- **[2026-03][CAPL] Looking Back and Forth: Cross-Image Attention Calibration and Attentive Preference Learning for Multi-Image Hallucination Mitigation** [arXiv 2026] [Paper](https://arxiv.org/pdf/2603.07048v1) · [PDF](https://arxiv.org/pdf/2603.07048v1)
  Combine selective bidirectional cross-image attention with DPO and positive-response NLL, while retaining single-image error trade-offs and negative-label assumptions.

### Video temporal and audio evidence

- **[2026-10][RED] Relevant Evidence Decoding for Audio-Visual Hallucination Mitigation** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.02976) · [PDF](https://arxiv.org/pdf/2610.02976v1)
  Use a common question-only reference to select and reinforce audio,video or residual audio–visual predictive contributions,with separate centering and intervention controls.

- **[2025-08][ELV-Halluc] ELV-Halluc: Benchmarking Semantic Aggregation Hallucinations in Video Understanding** [CVPR 2026] [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_ELV-Halluc_Benchmarking_Semantic_Aggregation_Hallucinations_in_Video_Understanding_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_ELV-Halluc_Benchmarking_Semantic_Aggregation_Hallucinations_in_Video_Understanding_CVPR_2026_paper.pdf) · [Code](https://github.com/hlsv02/ELV-Halluc)
  Contrast within-video and outside-video negative descriptions to probe event-level semantic binding,with explicit paired-question units and absolute-accuracy controls.

### Counterfactual decoding and visual priors

- **[2026-11][CGVR] CGVR: Contradiction-Guided Visual Reasoning for Mitigating Hallucinations in Multimodal Large Language Models** [AACL-IJCNLP 2026 main long] [Paper](https://aclanthology.org/2026.aacl-long.197/) · [PDF](https://aclanthology.org/2026.aacl-long.197.pdf) · [Code](https://github.com/dhr1698/CGVR)
  Trigger cross-checking with explicit contradictions,and combine a separate visual-verification channel with candidate-score voting.

- **[2026-10][PVFH-Bench] PVFH-Bench: Benchmarking Premise-Induced Visual Fixation Hallucinations in Vision-Language Models** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.251/) · [PDF](https://arxiv.org/pdf/2610.14635v1)
  Pair true and confusable absent objects within images to separate recognition, confusion and false-premise pressure, then audit judging and regional attention.

- **[2026-10][YARD] YARD: Y-Architecture Register Decoding for Efficient Hallucination Mitigation in Large Vision-Language Models** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.298/) · [PDF](https://aclanthology.org/2026.emnlp-main.298.pdf)
  Share roughly one-third of decoder depth before branching; a register-conditioned suffix removes patches while retaining image context and reduces repeated-prefix cost.

- **[2026-10][SHEEP] Can Humans Dream of Electric Sheep? Human-Written Samples for Fine-Grained Vision-and-Language Hallucination Benchmarking** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1318/) · [PDF](https://aclanthology.org/2026.emnlp-main.1318.pdf) · [Project](https://helsinki-nlp.github.io/shroom/2026)
  Compare random, model-prescreened and human-written hallucination sources in a multilingual character-span benchmark.


[![Compare annotation agreement by sampling, model and language](assets/figures/human-written-hallu-fig-03.png)](assets/figures/human-written-hallu-fig-03.png)

**Compare annotation agreement by sampling, model and language.** SHEEP Figure 3 retains sampling-process, generating-LVLM and output-language panels. The left includes human- and model-generated content; the centre/right use model-generated data only. Error bars are 95% bootstrap intervals with replacement. Preserve denominators when comparing corpus distributions, agreement and detector generalization.

Figure 3 · Timothee Mickus et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1318/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-10][SAFE] What Do Hallucinations Reveal About Multimodal Reasoning? Diagnosing Visual Grounding Failures via Contrastive Decoding Probes** [EMNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.140/) · [PDF](https://aclanthology.org/2026.findings-emnlp.140.pdf) · [Code](https://github.com/zhaozhipeng1997/SAFE_public)
  Probe visual dependence through token log-probability differences,and distinguish beam-search and sampling suppression heuristics.

- **[2026-08][CACD] Context-Aware Cluster Decoding: Semantic Anchor-Driven Coherence in dMLLMs** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2072/) · [PDF](https://aclanthology.org/2026.emnlp-main.2072.pdf) · [Code](https://github.com/zhaoyk-sysu/CACD-dMLLM)
  - Use positional support from committed neighbors to change token commitment order in diffusion MLLMs. A global candidate pool, dynamic threshold and EOS suppression improve long-answer coherence and object faithfulness.

- **[2026-07][DiVE] DiVE: Decoupling Intra-layer Visual Evidence for Mitigating Hallucinations in Large Vision-Language Models** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1742/) · [PDF](https://aclanthology.org/2026.acl-long.1742.pdf)
  Extract a local visual contribution from fixed within-layer attention, rerun the final block for a reference, and preserve candidate-set mass during likelihood-ratio calibration.

- **[2026-07][KnowDR-REC] KnowDR-REC: Auditing Knowledge-Conditioned Visual Grounding in Referring Expression Comprehension** [ACL 2026 Findings] [Paper](https://aclanthology.org/2026.findings-acl.1923/) · [PDF](https://aclanthology.org/2026.findings-acl.1923.pdf) · [Code](https://github.com/LetItBe12345/KnowDR-REC)
  Audit external-fact reasoning,person localization and no-match rejection separately,so correct boxes cannot conceal incorrect entities or relations.

- **[2026-04][FREAK] FREAK: A Fine-grained Hallucination Evaluation Benchmark for Advanced MLLMs** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/51c06741bacd0987a9f1ed9dc243b4db-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/51c06741bacd0987a9f1ed9dc243b4db-Paper-Conference.pdf) · [Data](https://huggingface.co/datasets/hansQAQ/FREAK)
  - Builds fine-grained hallucination evaluation through normal-image generation followed by local counter-commonsense edits, separating commonsense errors, other errors, option-order stability and reasoning-prefix diagnostics.

- **[2026-03][CDH-Bench] CDH-Bench: A Commonsense-Driven Hallucination Benchmark for Evaluating Visual Fidelity in Vision-Language Models** [arXiv 2026] [Paper](https://arxiv.org/pdf/2603.27982v2) · [PDF](https://arxiv.org/pdf/2603.27982v2)
  Ask identical questions on paired visible anomalies and commonsense images, separating accuracy, conditional degradation and error destinations.

- **[2025-03][PM] Through the Magnifying Glass: Adaptive Perception Magnification for Hallucination-Free VLM Decoding** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.2059/) · [PDF](https://aclanthology.org/2026.acl-long.2059.pdf) · [Code](https://github.com/ShunqiM/PM)
  - Locate small visual evidence from the current generation state and increase its effective resolution through attention-guided nonuniform resampling. Compare local-detail gains together with spatial deformation and inference cost.

### Detection, editing and factual revision

- **[2026-04][SLT Reliability] Grounding or Guessing? Visual Signals for Detecting Hallucinations in Sign Language Translation** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/35cc4ccb3fb0c5eb6f107f877a4cd57e-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/35cc4ccb3fb0c5eb6f107f877a4cd57e-Paper-Conference.pdf)
  Estimate sign-translation risk through true/no/wrong-video sensitivity and probability comparisons,with explicit reference-content proxy labels.
