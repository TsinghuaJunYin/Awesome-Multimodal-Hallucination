# Editing, smoothing and selective intervention

[Catalogue](../README.md)

## Mechanisms and interfaces

[ZINA](https://arxiv.org/html/2506.13130v2) reviews an existing description using a human reference. [KVSmooth](https://arxiv.org/html/2602.04268v2) continuously smooths the KV cache. [HALMES](https://arxiv.org/html/2611.09957v1) learns a contrastive-decoding gate. [VIGOR](https://arxiv.org/html/2611.05066v1) uses visual ablation to schedule diffusion commitments. Fix information access, backbone, decoding and budget before choosing a matching endpoint.

| Method | Learning and control | Measurements | Costs |
| --- | --- | --- | --- |
| ZINA | Two 72B stages; image, description and reference → typed spans/edits | Detection F1, span overall F1, sentence editing scores | Reference acquisition, multiple stages and LoRA training |
| KVSmooth | No new training; attention and adjacent-position KV EMA | CHAIR-S with object F1; OPOPE precision/accuracy | Attention/cache access and layer-specific coefficients |
| HALMES | Generate segments from 5,000 images and train an MLP; CD switch | AUROC/FPR, CHAIR-I/S, Cover and MMHal | Features, gate fitting and activation frequency |
| VIGOR | No new training; two confidence passes and top-k commitments | CHAIR at lengths 64/512; both AMBER tracks | An extra ablation forward per step; about twice the decoding time |

## Data, splits and metrics

| Resource/protocol | Scale and counting units | Origin, annotation, split and generalization | Metrics, baselines and budget | Version, official entry and access |
| --- | --- | --- | --- | --- |
| VisionHall | 4,759 images, 6,854 descriptions, 211 annotators; 20k synthetic editing samples; 400 human test samples | DCI images/references; 12 model outputs and human spans; verify image-group isolation and synthetic-seed overlap with a split manifest | Reference-assisted 3-shot; separate detection, sentence editing and span scores; 4 H200 GPUs with 141 GB each for training | [ZINA v2](https://arxiv.org/html/2506.13130v2), [author project](https://yuiga.dev/zina/); paper lists VisionHall as CC BY-NC 4.0 |
| Four KVSmooth protocols | Three 7B backbones and up to 512 output tokens | Original annotations for CHAIR/OPOPE/AMBER/Object HalBench; this comparison uses the greedy main setting | Pair object errors with coverage; separate offline OPOPE and interactive POPE | [v2 body](https://arxiv.org/html/2602.04268v2); original dataset licenses apply individually |
| HALMES precursor segments | Multiple noun-prefix segments from 5,000 images; separate 100-image controls | COCO train2014 and CHAIR labels; discard normal segments after the first hallucination; label-stratified split needs image/response-group audit | Two 8B backbones and five CD methods; random/periodic/learned gates near 70% activation | [v1 body](https://arxiv.org/html/2611.09957v1); COCO image and annotation conditions apply separately |
| Three VIGOR benchmarks | Nine POPE subsets; CHAIR on 500 COCO val2014 images at lengths 64/512; AMBER generative/discriminative tracks | Fixed LLaDA-V and Lumina-DiMOO; unchanged weights/prompts, temperature 0, inherited block/k defaults | Vanilla and diffusion-adapted VCD/ICT; 3 A100 GPUs; quality, coverage and inference cost | [v1 body](https://arxiv.org/html/2611.05066v1), [author code](https://github.com/THU-BPM/Vigor); original benchmark access conditions apply |

## Development

ZINA, first submitted in 2025-06, localizes six error-span types and preserves surrounding text through deterministic copying. KVSmooth, first submitted in 2026-02, makes state drift an object of continuous cache smoothing. HALMES, first submitted in 2026-10, models the CD switch and tests matched-frequency controls. VIGOR, first submitted in 2026-11, schedules diffusion commitments to expose visual evidence earlier. This chronology uses first submissions; conference years and read-version dates remain separate.

## Executable comparisons

For editing, fix the reference and candidate description, then compare span recall, repair quality and unchanged-text preservation. For generation, fix images, prompts, output caps, decoding and backbone. Compare one intervention, followed by equal-frequency random gates, fixed EMA or single-scale ordering. KVSmooth’s older 7B models, HALMES’s newer 8B models and VIGOR’s diffusion backbones explain their own mechanisms; cross-architecture ranking needs a common-model experiment.

Account separately for offline generation, gate/model fitting, feature extraction, extra forwards, output tokens, allocated memory and reserved memory. VIGOR’s LLaDA-V length-64 decoding takes 7338.2→14954.1 ms; Lumina-DiMOO allocated memory changes 29.56→34.93 GiB. HALMES’s 70% controls test the activation decision; end-to-end timing includes attention features and the gate.
