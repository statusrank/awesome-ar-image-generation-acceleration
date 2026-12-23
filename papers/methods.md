# Method comparison

[Scope and related surveys](scope.md)

Each study appears once under the operation it primarily changes. Additional section numbers identify other mechanisms discussed in the survey. The setup column describes the reviewed configuration. No retraining can still involve a separate model, calibration or profiling.

The cost column identifies the targeted work or resource. It does not imply a measured speedup. Reported scope describes an experiment or its measurement boundary. Consideration identifies a dependency or caveat inferred from the mechanism.

[3.1](#section-31) · [3.2](#section-32) · [4.1](#section-41) · [4.2](#section-42) · [4.3](#section-43) · [4.4](#section-44) · [5.1](#section-51) · [5.2](#section-52) · [5.3](#section-53) · [5.4](#section-54)

## Section 3.1

**Parallel and Speculative Decoding**

| Study | Generation setting | Cost targeted | Setup or requirement | Main limitation or comparison boundary |
| --- | --- | --- | --- | --- |
| [ADT-Tree](https://arxiv.org/pdf/2512.21857)<br>arXiv preprint 2025 | Token-wise | Unproductive tree branches | Train or reuse a visual EAGLE-style drafter | Consideration · Deeper trees raise verification work and memory demand. |
| [Blockwise decoding](https://proceedings.neurips.cc/paper_files/paper/2018/file/c4127b9194fe8562c64dc0f5bf2c93bc-Paper.pdf)<br>NeurIPS 2018 | Token-wise | Serial decoding iterations | Block proposals and a scoring model for super-resolution | Reported scope · Image results concern super-resolution. |
| [CIAR](https://arxiv.org/pdf/2603.25463v1)<br>ICLR 2026 | Token-wise | Cloud verification requests | Device drafter and cloud verifier | Consideration · End-to-end gains depend on communication latency. |
| [COOL-SD](https://arxiv.org/pdf/2601.09212)<br>AAAI 2026 | Token-wise | Rejected proposals | Train an EAGLE-style drafter | Consideration · Quality depends on the relaxation schedule and resampling rule. |
| [CSD](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26gi/wang26gi.pdf)<br>ICML 2026 | Token-wise | Rejected proposals | No retraining with self-drafting | Consideration · Content-dependent acceptance can alter output statistics. |
| [CSpD](https://arxiv.org/pdf/2411.11925)<br>ECCV 2026 | Masked | Continuous sampling iterations | Compatible draft and target models | Consideration · Approximate trajectory alignment can change output quality. |
| [Entropy-based decoding](https://proceedings.neurips.cc/paper_files/paper/2025/file/2d1c26fa38f31aca8712055758194bac-Paper-Conference.pdf)<br>NeurIPS 2025 | Token-wise | Verification rejections | Entropy-dependent acceptance thresholds | Consideration · Temperature changes also affect diversity. |
| [FlexJacobi](https://arxiv.org/pdf/2612.08149)<br>arXiv preprint 2026 | Token-wise | Draft expansion and target passes | No retraining | Reported scope · Candidate allocation has a cost. Timings exclude image decoding. |
| [GSD](https://openaccess.thecvf.com/content/ICCV2025/papers/So_Grouped_Speculative_Decoding_for_Autoregressive_Image_Generation_ICCV_2025_paper.pdf)<br>ICCV 2025 | Token-wise | Verification rounds | No retraining with SJD | Consideration · Group acceptance depends on how spatial alternatives are scored. |
| [Hawk](https://proceedings.neurips.cc/paper_files/paper/2025/file/cba5f2c37ed6599fb9338e470a05e05a-Paper-Conference.pdf)<br>NeurIPS 2025 | Token-wise | Target passes via spatial drafts | Train heads with a frozen target | Consideration · Weak spatial correlations can reduce draft acceptance. |
| [Jacobi](https://proceedings.mlr.press/v139/song21a/song21a.pdf)<br>ICML 2021 | Token-wise | Sequential sampling passes | No retraining | Consideration · Convergence can require repeated parallel evaluations. |
| [LANTERN](https://proceedings.iclr.cc/paper_files/paper/2025/file/5e1c255653eb98cef13f45b2d337c882-Paper-Conference.pdf)<br>ICLR 2025 | Token-wise | Rejected draft tokens | Train an auxiliary drafter in the reported setup | Reported scope · Relaxation changes the distribution and can lower recall. |
| [LANTERN++](https://arxiv.org/pdf/2502.06352)<br>ICLR SCOPE Workshop 2025 | Token-wise | Draft construction and rejection | Train an auxiliary drafter | Consideration · A fixed tree can spend work on unlikely branches. |
| [LISA](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/1222.pdf)<br>ECCV 2026 | Token-wise | Candidate rejection | Train a drafter using nearby codes as supervision | Consideration · Local similarity need not imply equal conditional probabilities. |
| [MuLo-SD](https://openaccess.thecvf.com/content/CVPR2026/papers/Peruzzo_Multi-Scale_Local_Speculative_Decoding_for_Image_Generation_CVPR_2026_paper.pdf)<br>CVPR 2026 | Token-wise | Full-resolution drafting | Low-resolution model and upsampler | Consideration · Upsampling and local checks add cost. |
| [PathSpec / PathRelax](https://arxiv.org/pdf/2606.10492)<br>arXiv preprint 2026 | Token-wise | Rejected draft paths | Multi-path drafts and relaxed verification | Consideration · Multiple paths add work and relaxed acceptance changes the sampling rule. |
| [Predictive Sampling](https://proceedings.mlr.press/v119/wiggers20a/wiggers20a.pdf)<br>ICML 2020 | Token-wise | Sequential sampling passes | Train a forecaster for the learned variant | Consideration · Forecasting work must be recovered through fewer updates. |
| [SCD](https://arxiv.org/pdf/2510.24211v2)<br>ICML 2026 | Token-wise | Repeated token proposals | No retraining | Consideration · Coupled draws can still change when the conditional distribution shifts. |
| [SJD](https://proceedings.iclr.cc/paper_files/paper/2025/file/e45c8d054739d31676619e7e11327f68-Paper-Conference.pdf)<br>ICLR 2025 | Token-wise | Serial target passes | No retraining or separate drafter | Consideration · Short accepted prefixes leave most draft work unused. |
| [SJD++](https://arxiv.org/pdf/2512.07503v1)<br>IEEE TPAMI 2026 | Token-wise | Repeated drafting | No retraining | Consideration · High-confidence candidates can become stale after a prefix change. |
| [SJD-PAC](https://openaccess.thecvf.com/content/CVPR2026/papers/Kang_SJD-PAC_Accelerating_Speculative_Jacobi_Decoding_via_Proactive_Drafting_and_Adaptive_CVPR_2026_paper.pdf)<br>CVPR 2026 | Token-wise | Redrafting after verification | No retraining | Consideration · Continuing an inaccurate draft spends additional work. |
| [SJD-PV](https://arxiv.org/pdf/2603.06666)<br>ACM MM 2026 | Token-wise | Repeated phrase verification | Visual phrase co-occurrence statistics | Consideration · Rare visual phrases may have little corpus support. |
| [SJD-SV](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fd/zhang26fd.pdf)<br>ICML 2026 | Token-wise | Subsequence verification | No retraining | Consideration · Semantic agreement alone does not guarantee exact token probabilities. |
| [SJD-VP](https://arxiv.org/pdf/2603.27115v1)<br>arXiv preprint 2026 | Token-wise | Unproductive draft continuations | No retraining | Consideration · Past probability trends can fail to predict acceptance. |
| [SJD²](https://proceedings.neurips.cc/paper_files/paper/2025/file/726ab29b61a749b36d2593648716ae3c-Paper-Conference.pdf)<br>NeurIPS 2025 | Token-wise | Draft refinement passes | Fine-tune the predictor on noisy embeddings | Consideration · Requires adaptation to noisy draft embeddings. |
| [Spatial SSD](https://arxiv.org/pdf/2606.20543)<br>arXiv preprint 2026 | Token-wise | Serial spatial prediction | Train spatial heads on model outputs | Consideration · Inconsistent horizontal and vertical proposals need correction. |
| [VVS](https://openaccess.thecvf.com/content/CVPR2026/papers/Dong_VVS_Accelerating_Speculative_Decoding_for_Visual_Autoregressive_Generation_via_Partial_CVPR_2026_paper.pdf)<br>CVPR 2026 | Token-wise | Target verification calls | Provide a pretrained drafter | Consideration · Skipped checks leave some drafts unverified. |

[Back to index](#method-comparison)

## Section 3.2

**Generation Scheduling**

| Study | Generation setting | Cost targeted | Setup or requirement | Main limitation or comparison boundary |
| --- | --- | --- | --- | --- |
| [GtR](https://proceedings.iclr.cc/paper_files/paper/2026/file/d9251dc20346dffe9b6db86dcc6f8cc9-Paper-Conference.pdf)<br>ICLR 2026<br>Also [§4.3](#section-43) | Masked | Spatial rounds and inner updates. §3.2 Schedule spatial groups. §4.3 Allocate inner sampling updates. | No retraining | Consideration · Fewer outer rounds can still require many diffusion updates. |
| [MoSs](https://ojs.aaai.org/index.php/AAAI/article/download/37611/41573)<br>AAAI 2026 | Scale-wise | Late refinement stages | No retraining | Consideration · Selective dispatch adds work and may omit fine detail. |
| [PJD](https://openaccess.thecvf.com/content/CVPR2026/papers/Liao_Parallel_Jacobi_Decoding_for_Fast_Autoregressive_Image_Generation_CVPR_2026_paper.pdf)<br>CVPR 2026 | Token-wise | Serial Jacobi rounds | No retraining | Consideration · Changing the attention mask affects available context. |
| [SkipVAR](https://arxiv.org/pdf/2506.08908v3)<br>arXiv preprint 2025<br>Also [§4.3](#section-43) | Scale-wise | Late scales and guidance calls. §3.2 Skip selected scales. §4.3 Omit selected guidance evaluations. | Fit logistic classifiers without retraining the generator | Consideration · The number of skipped evaluations depends on the input. |
| [VAR](https://proceedings.neurips.cc/paper_files/paper/2024/file/9a24e284b187f662681440ba15c416fb-Paper-Conference.pdf)<br>NeurIPS 2024 | Scale-wise | Sequential scale transitions | Coarse-to-fine scale predictor | Consideration · Fine scales still process many positions in parallel. |
| [ZipAR](https://raw.githubusercontent.com/mlresearch/v267/main/assets/he25b/he25b.pdf)<br>ICML 2025 | Token-wise | Serial row dependencies | No retraining | Consideration · A new row needs enough local context from the previous row. |

[Back to index](#method-comparison)

## Section 4.1

**Feature Reuse and KV-Cache Management**

| Study | Generation setting | Cost targeted | Setup or requirement | Main limitation or comparison boundary |
| --- | --- | --- | --- | --- |
| [ADSA](https://arxiv.org/pdf/2506.18226)<br>arXiv preprint 2025<br>Also [§4.2](#section-42) | Token-wise | KV writes and attention pairs. §4.1 Update selected KV entries. §4.2 Restrict attention to selected entries. | No retraining | Consideration · Cache savings and attention savings need separate measurements. |
| [AMS-KV](https://arxiv.org/pdf/2511.16047)<br>AAAI 2026 | Scale-wise | Retained context | Set thresholds and budget limits | Consideration · Condensation can lose fine spatial information. |
| [Fast PixelCNN++](https://openreview.net/references/pdf?id=rkdF0ZNKl)<br>ICLR Workshop 2017 | Pixel-wise | Repeated causal convolutions | Intermediate convolution caches | Consideration · Intermediate activations consume memory. |
| [HACK](https://arxiv.org/pdf/2504.09261)<br>AAAI 2026 | Scale-wise | KV cache size | Profile contextual and structural heads offline | Consideration · Compression can discard long-range dependencies. |
| [HACK++](https://arxiv.org/pdf/2606.08302v1)<br>arXiv preprint 2026<br>Also [§4.2](#section-42) | Scale-wise | Historical KV and current attention. §4.1 Budget cached keys and values by head. §4.2 Limit current-scale attention. | Classify heads by offline calibration | Consideration · A smaller history does not imply fewer current-scale queries. |
| [HeadKV](https://arxiv.org/pdf/2605.20600)<br>arXiv preprint 2026 | Token-wise | Per-head KV storage | No retraining | Consideration · Early locality estimates may not hold later. |
| [HeatKV](https://arxiv.org/pdf/2605.14877)<br>NeurIPS 2026, to appear | Scale-wise | KV capacity by head and scale | Collect attention statistics offline | Consideration · Offline allocation depends on representative calibration data. |
| [LazyMAR](https://openaccess.thecvf.com/content/ICCV2025/papers/Yan_LazyMAR_Accelerating_Masked_Autoregressive_Models_via_Feature_Caching_ICCV_2025_paper.pdf)<br>ICCV 2025<br>Also [§4.3](#section-43) | Masked | Repeated feature and guidance evaluations. §4.1 Reuse stable token features. §4.3 Reuse guidance differences. | No retraining | Reported scope · Savings from the two caches overlap. |
| [LineAR](https://arxiv.org/pdf/2512.04857v1)<br>ECCV 2026 | Token-wise | Historical KV storage | No retraining | Consideration · Evicted lines are unavailable to later predictions. |
| [MARché](https://arxiv.org/pdf/2506.12035)<br>ECCV 2026 | Masked | Context recomputation | No retraining | Consideration · Changing visible tokens can invalidate cached states. |
| [ReCAP](https://proceedings.neurips.cc/paper_files/paper/2025/file/2e628a90ac4accdbcc67e8c960c1817f-Paper-Conference.pdf)<br>NeurIPS 2025 | Masked | Full predictor calls | Use a pretrained masked generator | Consideration · Long reuse intervals can leave stale context. |
| [ScaleKV](https://proceedings.neurips.cc/paper_files/paper/2025/file/14550b451b65682b09f9080026d00a7e-Paper-Conference.pdf)<br>NeurIPS 2025 | Scale-wise | Cached scales and positions | Calibrate layer budgets offline | Consideration · Retention decisions vary in importance across layers. |
| [SSD (heads)](https://arxiv.org/pdf/2510.18716v1)<br>arXiv preprint 2025 | Token-wise | KV retention by head | Profile head types offline | Consideration · A fixed head classification may miss changing dependencies. |

[Back to index](#method-comparison)

## Section 4.2

**Selective Attention and Network Computation**

| Study | Generation setting | Cost targeted | Setup or requirement | Main limitation or comparison boundary |
| --- | --- | --- | --- | --- |
| [ARVAR](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/2002.pdf)<br>ECCV 2026 | Scale-wise | Token updates and guidance | No retraining | Consideration · Joint gains cannot be attributed to selection alone. |
| [DepthVAR](https://arxiv.org/pdf/2604.17286)<br>CVPR Findings 2026 | Scale-wise | Executed layers per position | No retraining | Consideration · Earlier-scale features may poorly approximate omitted layer outputs. |
| [Diagonal sparsity](https://arxiv.org/pdf/2609.19702)<br>IISWC 2026 | Token-wise | Attention and KV access | Raster order with sparse attention | Consideration · Diagonal structure depends on the raster ordering. |
| [FasterVAR](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26go/li26go.pdf)<br>ICML 2026 | Scale-wise | Late-scale Transformer work | Select ranks without retraining | Consideration · Projection and recovery add work. Rank controls fidelity. |
| [FastVAR](https://openaccess.thecvf.com/content/ICCV2025/papers/Guo_FastVAR_Linear_Visual_Autoregressive_Modeling_via_Cached_Token_Pruning_ICCV_2025_paper.pdf)<br>ICCV 2025<br>Also [§3.2](#section-32) | Scale-wise | Within-scale token updates. §4.2 Prune tokens within a scale. §3.2 Skip late scales in Infinity. | No retraining | Reported scope · The reported HART timings exclude VAE decoding. Scale skipping applies to Infinity. |
| [LazyVAR](https://openaccess.thecvf.com/content/CVPR2026/papers/Mao_LazyVAR_Accelerating_Visual_Autoregressive_Models_via_Scale-wise_Token_Pruning_and_CVPR_2026_paper.pdf)<br>CVPR 2026 | Scale-wise | Token and scale evaluations | No retraining | Consideration · Grouped decoding changes the context available within a group. |
| [LiteVAR](https://arxiv.org/pdf/2411.17178)<br>NeurIPS Workshop on Machine Learning and Compression 2024<br>Also [§4.3](#section-43), [§4.4](#section-44) | Scale-wise | Attention, guidance and precision. §4.2 Restrict attention windows. §4.3 Share attention across guidance branches. §4.4 Use mixed precision. | Calibrate layer settings without retraining | Consideration · Combined latency depends on low-precision kernel support. |
| [NOVA](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26dq/zhang26dq.pdf)<br>ICML 2026 | Scale-wise | Token updates and residuals | No retraining | Consideration · Cached residuals can drift as local detail changes. |
| [RADAR](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_RADAR_VQ-VAE_Decoder_of_VAR_is_a_Good_Student_for_CVPR_2026_paper.pdf)<br>CVPR 2026 | Scale-wise | Sparse token prediction | Adapt decoder with low-rank self-distillation | Consideration · Decoder adaptation cannot reliably recover lost global structure. |
| [SparseAR](https://raw.githubusercontent.com/mlresearch/v306/main/assets/tong26k/tong26k.pdf)<br>ICML 2026 | Token-wise | Attention over cached tokens | No retraining | Consideration · Entropy alone may miss later relevance. |
| [SparseVAR](https://arxiv.org/pdf/2507.20454)<br>ICCV 2025 | Scale-wise | Fine-scale token computation | Set thresholds without retraining | Consideration · Recovered features may miss high-frequency detail. |
| [SparVAR](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_SparVAR_Exploring_Sparsity_in_Visual_AutoRegressive_Modeling_for_Training-Free_Acceleration_CVPR_2026_paper.pdf)<br>CVPR 2026 | Scale-wise | Attention interactions | No retraining | Consideration · Coarse attention patterns can miss fine-scale relationships. |
| [StepVAR](https://arxiv.org/pdf/2603.01757)<br>ACM ICMR 2026 | Scale-wise | Token updates | No retraining | Consideration · Selection must retain both structure and texture. |
| [ToProVAR](https://arxiv.org/pdf/2602.22948)<br>ICLR 2026 | Scale-wise | Sparse token execution | Calibrate pruning onset per backbone | Consideration · Selection overhead matters at low pruning rates. |

[Back to index](#method-comparison)

## Section 4.3

**Guidance and Conditional-Sampling Reduction**

| Study | Generation setting | Cost targeted | Setup or requirement | Main limitation or comparison boundary |
| --- | --- | --- | --- | --- |
| [DiSA](https://arxiv.org/pdf/2505.20297v1)<br>arXiv preprint 2025 | Masked / Scale-wise | Diffusion-head updates | No retraining | Consideration · Later positions can still require detailed refinement. |
| [eMIGM](https://raw.githubusercontent.com/mlresearch/v267/main/assets/you25d/you25d.pdf)<br>ICML 2025 | Masked | Outer stages and solver steps | Train a masked image generator | Consideration · Changing both schedules confounds stage-only comparisons. |
| [FastHybrid](https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_FastHybrid_Accelerating_Hybrid_Autoregressive_Image_Generation_with_Lookahead_and_Guided_CVPR_2026_paper.pdf)<br>CVPR 2026 | Masked | Inner sampling updates | No retraining | Consideration · Lookahead proposals add work before the shortened trajectory. |

[Back to index](#method-comparison)

## Section 4.4

**Numerical Precision and Quantization**

| Study | Generation setting | Cost targeted | Setup or requirement | Main limitation or comparison boundary |
| --- | --- | --- | --- | --- |
| [FPQVAR](https://arxiv.org/pdf/2505.16335)<br>arXiv preprint 2025 | Scale-wise | Low-bit arithmetic and KV storage | Learn smoothing and configure the accelerator | Reported scope · Reported hardware gains depend on the FPGA implementation. |
| [HGA-Quant](https://arxiv.org/pdf/2610.15297)<br>arXiv preprint 2026 | Scale-wise | Weight and activation precision | Calibrate quantizers and set a precision budget | Consideration · Precision requirements change across scales. |
| [HyGenQ](https://arxiv.org/pdf/2608.13932)<br>IEEE TCSVT 2026 | Masked | Hybrid-model precision | Calibrate channel groups and rescaling | Consideration · AR and diffusion components have different activation statistics. |
| [PTQ4ARVG](https://proceedings.iclr.cc/paper_files/paper/2026/file/81a28be483155f802ddef448d6fc4b57-Paper-Conference.pdf)<br>ICLR 2026 | Token-wise / Scale-wise | Weight and activation precision | Perform entropy-guided calibration | Consideration · Calibration must cover the generation states used at inference. |
| [Shift-and-Sum](https://proceedings.iclr.cc/paper_files/paper/2026/file/89379d5fc6eb34ff98488202fb52b9d0-Paper-Conference.pdf)<br>ICLR 2026 | Scale-wise | Quantized arithmetic | Resample calibration data by codebook probabilities | Reported scope · Reported CPU throughput does not establish a GPU speedup. |
| [TMXVAR](https://doi.org/10.1109/TCAD.2026.3734745)<br>IEEE TCAD 2026 | Scale-wise | Microscaling arithmetic | FPGA implementation | Reported scope · FPGA results do not establish GPU latency. |
| [VAR-Compressor](https://iris.unimore.it/bitstream/11380/1400428/4/2026icpr.pdf)<br>ICPR 2026, proceedings 2027 | Scale-wise | Model and cache memory | Calibrate compressed weights and activations | Reported scope · KV compression increased latency in the reported Infinity-8B test. |
| [VAR-Q](https://arxiv.org/pdf/2611.05380)<br>NeurIPS 2026, to appear | Scale-wise | KV storage | No calibration or retraining | Consideration · A larger feasible batch does not imply lower single-image latency. |

[Back to index](#method-comparison)

## Section 5.1

**Efficient AR Predictors**

| Study | Generation setting | Cost targeted | Setup or requirement | Main limitation or comparison boundary |
| --- | --- | --- | --- | --- |
| [ActVAR](https://arxiv.org/pdf/2511.12893)<br>arXiv preprint 2025 | Scale-wise | Expert and token computation | Train selectors and distill FFNs | Reported scope · Reported FLOP savings do not establish latency gains. |
| [AiM](https://arxiv.org/pdf/2408.12245v5)<br>arXiv preprint 2025 | Token-wise | Sequence mixing | Train state-space decoder | Consideration · Linear scaling alone does not establish sampling latency. |
| [Axial attention](https://arxiv.org/pdf/1912.12180)<br>arXiv preprint 2019 | Axis-wise | Dense spatial attention | Attention along individual image axes | Consideration · Multiple axis passes still incur sequential work. |
| [CoDe](https://openaccess.thecvf.com/content/CVPR2025/papers/Chen_Collaborative_Decoding_Makes_Visual_Auto-Regressive_Modeling_Efficient_CVPR_2025_paper.pdf)<br>CVPR 2025 | Scale-wise | Fine-scale predictor capacity | Two VAR predictors with optional scale-specific fine-tuning | Consideration · Switching predictors requires both models and compatible scale interfaces. |
| [Dynamic MoE-VAR](https://arxiv.org/pdf/2510.08629)<br>ICLR DeLTa Workshop 2026 | Scale-wise | Active FFN experts | Fine-tune for sparsity and fit a norm predictor | Consideration · Uneven routing can reduce hardware utilization. |
| [Efficient-VQGAN](https://openaccess.thecvf.com/content/ICCV2023/papers/Cao_Efficient-VQGAN_Towards_High-Resolution_Image_Generation_with_Efficient_Vision_Transformers_ICCV_2023_paper.pdf)<br>ICCV 2023 | Block-wise | Block prediction rounds | Global and local predictors | Consideration · Within-block predictions depend on shared context. |
| [EVAR](https://link.springer.com/content/pdf/10.1007/978-3-032-37086-0_31.pdf)<br>ECCV 2026 | Scale-wise | Predictor width | Calibrate by scale and distill progressively | Consideration · Distillation adds preparation cost and recovery varies by scale. |
| [FreqExit](https://papers.neurips.cc/paper_files/paper/2025/file/95cb60b65d9f2c0cd78b567ffebde9e6-Paper-Conference.pdf)<br>NeurIPS 2025 | Scale-wise | Executed predictor layers | Fine-tune with layer dropout and intermediate losses | Consideration · Exit depth varies with the prediction. Early outputs need training. |
| [LASADGen](https://arxiv.org/pdf/2507.01652v2)<br>arXiv preprint 2026 | Token-wise | Pairwise attention | Train spatially weighted predictor | Consideration · Spatial decay changes the influence of distant context. |
| [LINA](https://arxiv.org/pdf/2601.22630)<br>arXiv preprint 2026 | Masked | Global attention cost | Train linear attention generator | Consideration · Local convolutions and gating still contribute to runtime. |
| [M-VAR](https://arxiv.org/pdf/2411.10433)<br>CVPR Findings 2026 | Scale-wise | Cross-scale attention | Train decoupled predictor | Consideration · Within-scale spatial attention remains. |
| [Num. Pruning](https://arxiv.org/pdf/2412.12441)<br>AAAI 2025 | Token-wise | Attention heads and FFN channels | Calibrate retained weights with Newton updates | Consideration · Structural pruning changes the predictor and requires weight recovery. |
| [OmniMamba](https://link.springer.com/content/pdf/10.1007/978-3-032-37419-6_6.pdf)<br>ECCV 2026 | Token-wise | Long-sequence mixing | Two-stage training with LoRA | Reported scope · Text throughput does not establish image-generation speed. |
| [Prism-MoE](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26gy/li26gy.pdf)<br>ICML 2026 | Token-wise / Scale-wise | Active expert computation | Initialize from dense trajectories and fine-tune | Consideration · Expert storage and routing remain even with sparse activation. |
| [VARiant](https://arxiv.org/pdf/2511.16546)<br>CVPR 2026 | Scale-wise | Depth at later scales | Progressively train a supernet | Consideration · Fine-scale subnets have less capacity for detail. |
| [VIAR](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiang26ah/jiang26ah.pdf)<br>ICML 2026 | Scale-wise | Repeated predictor computation | Train with Jacobian-free updates | Consideration · Fewer equilibrium iterations may leave a larger residual. |

[Back to index](#method-comparison)

## Section 5.2

**Efficient Generation Structures and Conditioning**

| Study | Generation setting | Cost targeted | Setup or requirement | Main limitation or comparison boundary |
| --- | --- | --- | --- | --- |
| [ACDiT](https://arxiv.org/pdf/2412.07720)<br>TMLR 2026 | Block-wise | Context recomputation | Diffusion within each block | Consideration · Each new block still requires diffusion sampling. |
| [ARPG](https://proceedings.iclr.cc/paper_files/paper/2026/file/267852def1fd0db257622892c7e3be2a-Paper-Conference.pdf)<br>ICLR 2026 | Random-order grouped AR | Sequential position updates | Train with randomized causal masking | Consideration · Position guidance cannot supply missing group values. |
| [DetailFlow](https://arxiv.org/pdf/2505.21473)<br>arXiv preprint 2025<br>Also [§5.3](#section-53) | Coarse-to-fine sequence AR | Detail prediction stages. §5.2 Predict details in parallel. §5.3 Order semantic codes from coarse to fine. | Train on coarse-to-fine token sequences | Consideration · Self-correction adds work to coarse-to-fine prediction. |
| [E-CAR](https://arxiv.org/pdf/2412.14170v2)<br>arXiv preprint 2024 | Scale-wise | High-resolution flow updates | Flow updates across resolutions | Consideration · Coarse-scale updates still contribute to total sampling cost. |
| [EAR](https://arxiv.org/pdf/2511.15499v1)<br>ACM MM 2026 | Grouped token-wise | Sequential spatial expansion | Train on spiral sequences with mask queries | Consideration · The usable group size depends on the current spiral frontier. |
| [FlashAR](https://arxiv.org/pdf/2605.09430)<br>arXiv preprint 2026 | Grouped token-wise | Serial raster steps | Adapt raster model in two training stages | Consideration · Parallel prediction requires adapting the raster generator. |
| [FlexVAR](https://proceedings.neurips.cc/paper_files/paper/2025/file/0d0d75da30e2d81b928d793afe389ad4-Paper-Conference.pdf)<br>NeurIPS 2025 | Scale-wise | Scale evaluations | Variable stage budget | Consideration · A shorter schedule changes the intermediate resolutions predicted. |
| [Hi-MAR](https://raw.githubusercontent.com/mlresearch/v267/main/assets/zheng25i/zheng25i.pdf)<br>ICML 2025 | Masked | High-resolution prediction rounds | Train hierarchical masked predictor | Consideration · Later groups depend on the accuracy of low-resolution pivots. |
| [HMAR](https://openaccess.thecvf.com/content/CVPR2025/papers/Kumbong_HMAR_Efficient_Hierarchical_Masked_Auto-Regressive_Image_Generation_CVPR_2025_paper.pdf)<br>CVPR 2025 | Masked | Attention and generation rounds | Train hierarchical masked predictor | Consideration · Sparse execution depends on compatible block kernels. |
| [HQ-Transformer](https://proceedings.neurips.cc/paper_files/paper/2022/file/67d60c2694f4fecd18fa04d1fa8c0a5c-Paper-Conference.pdf)<br>NeurIPS 2022 | Hierarchical | Fine-code prediction rounds | Coarse codes condition local fine codes | Consideration · Errors in coarse codes propagate to local groups. |
| [LPD](https://arxiv.org/pdf/2507.01957v2)<br>ICLR 2026 | Grouped token-wise | Sequential prediction rounds | Train with interleaved queries and token inputs | Consideration · Query tokens add computation at every group. |
| [MADFormer](https://proceedings.iclr.cc/paper_files/paper/2026/file/7cdf000d22c6cda21f3cbd7467aaf26f-Paper-Conference.pdf)<br>ICLR 2026 | Continuous block AR | Repeated conditioning layers | Train mixed AR and diffusion transformer | Consideration · Iterative diffusion layers remain inside each block. |
| [Markov-VAR](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Markovian_Scale_Prediction_A_New_Era_of_Visual_Autoregressive_Generation_CVPR_2026_paper.pdf)<br>CVPR 2026 | Scale-wise | Stored scale history | Train next-state predictor | Consideration · A compressed state may discard earlier detail. |
| [MVAR](https://proceedings.iclr.cc/paper_files/paper/2026/file/37c6d0bc4d2917dcbea693b18504bd87-Paper-Conference.pdf)<br>ICLR 2026 | Scale-wise | Cross-scale context | Train Markov predictor | Consideration · Distant scale information is available only indirectly. |
| [NAR](https://openaccess.thecvf.com/content/ICCV2025/papers/He_Neighboring_Autoregressive_Modeling_for_Efficient_Visual_Generation_ICCV_2025_paper.pdf)<br>ICCV 2025 | Grouped token-wise | Spatial expansion steps | Train directional heads | Consideration · Neighboring proposals share incomplete context. |
| [PAR](https://openaccess.thecvf.com/content/CVPR2025/papers/Wang_Parallelized_Autoregressive_Visual_Generation_CVPR_2025_paper.pdf)<br>CVPR 2025 | Grouped token-wise | Sequential spatial groups | Train region-parallel predictor | Consideration · Distant positions can still share semantic dependencies. |
| [Parallel multiscale](https://proceedings.mlr.press/v70/reed17a/reed17a.pdf)<br>ICML 2017 | Multiscale | Pixel sampling rounds | Conditional pixel groups | Consideration · The factorization changes the dependencies modeled within groups. |
| [PixelPyramids](https://openaccess.thecvf.com/content/ICCV2021/papers/Mahajan_PixelPyramids_Exact_Inference_Models_From_Lossless_Image_Pyramids_ICCV_2021_paper.pdf)<br>ICCV 2021 | Multiscale | Serial pixel prediction | Lossless image pyramid | Consideration · Local conditioning limits access to distant fine detail. |
| [Progressive checkerboards](https://arxiv.org/pdf/2602.03811)<br>TMLR 2026 | Multiscale | Within-scale sampling rounds | Checkerboard groups within scales | Consideration · Checkerboard groups still execute in sequence. |
| [RandAR](https://openaccess.thecvf.com/content/CVPR2025/papers/Pang_RandAR_Decoder-only_Autoregressive_Visual_Generation_in_Random_Orders_CVPR_2025_paper.pdf)<br>CVPR 2025 | Token-wise | Sequential token prediction | Train on permuted sequences | Consideration · Position instructions add tokens to the sequence. |
| [SAR](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26du/chen26du.pdf)<br>ICML 2026 | Grouped token-wise | Sequential token groups | Train self-token predictor | Consideration · Larger groups leave more dependencies unresolved. |
| [Set AR](https://arxiv.org/pdf/2410.10511)<br>arXiv preprint 2024 | Masked | Number of predicted sets | Train a fully masked transformer | Consideration · Each set can condition only on completed sets. |
| [Switti](https://arxiv.org/pdf/2412.01819v4)<br>arXiv preprint 2025<br>Also [§4.3](#section-43) | Scale-wise | Scale context and guidance. §5.2 Condition on the preceding scale. §4.3 Omit guidance in late refinement. | Train the Switti generator | Consideration · Guidance omission applies to selected refinement scales. |
| [Token-Shuffle](https://arxiv.org/pdf/2504.17789)<br>arXiv preprint 2025 | Grouped token-wise | Transformer sequence length | Train multimodal model with packed visual inputs | Consideration · Channel expansion changes the cost of each retained position. |
| [xAR](https://openaccess.thecvf.com/content/ICCV2025/papers/Ren_Beyond_Next-Token_Next-X_Prediction_for_Autoregressive_Visual_Generation_ICCV_2025_paper.pdf)<br>ICCV 2025 | Continuous grouped AR | Serial entity predictions | Train flow predictor with noisy context | Consideration · Larger entities can increase conditional sampling work. |

[Back to index](#method-comparison)

## Section 5.3

**Efficient Visual Representations and Reconstruction**

| Study | Generation setting | Cost targeted | Setup or requirement | Main limitation or comparison boundary |
| --- | --- | --- | --- | --- |
| [AliTok](https://proceedings.iclr.cc/paper_files/paper/2026/file/d649dd586dba64672a96beff24178125-Paper-Conference.pdf)<br>ICLR 2026 | Token-wise | AR prediction work | Train causally decoded tokenizer | Reported scope · Throughput comparisons involve separately trained generators. |
| [Anytime sampling](https://arxiv.org/pdf/2102.11495)<br>ICLR 2021 | Ordered latents | AR latent dimensions | Truncation by reconstruction importance | Consideration · Stopping earlier trades reconstruction detail for fewer predictions. |
| [BAR](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yu26z/yu26z.pdf)<br>ICML 2026 | Token-wise | Large-vocabulary output scoring | Learn binary codes and bit head | Consideration · Masked bit refinement can require multiple passes. |
| [BitDance](https://arxiv.org/pdf/2602.14041)<br>NeurIPS 2026, to appear | Token-wise | Sequential patch prediction | Train patch predictor and sampler | Consideration · The diffusion head adds within-patch sampling work. |
| [CaTok](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_CaTok_Taming_Mean_Flows_for_One-Dimensional_Causal_Image_Tokenization_CVPR_2026_paper.pdf)<br>CVPR 2026 | Compact codes | Reconstruction iterations | One-step MeanFlow decoder | Consideration · One-step decoding still requires the preceding AR sequence. |
| [Continuous TiTok](https://openaccess.thecvf.com/content/ICCV2025/papers/Kim_Democratizing_Text-to-Image_Masked_Generative_Models_with_Compact_Text-Aware_One-Dimensional_Tokens_ICCV_2025_paper.pdf)<br>ICCV 2025 | Masked | MAR latent positions | Train text-conditioned tokenizer and generator | Consideration · Results depend on the continuous tokenizer and MAR configuration. |
| [CRT](https://proceedings.neurips.cc/paper_files/paper/2025/file/b6425ecad28e4960cb4a622beb338ffe-Paper-Conference.pdf)<br>NeurIPS 2025 | Token-wise | Required token and model capacity | Train with AR regularization | Reported scope · The reduced-budget result includes additional tokenizer changes. |
| [D2C](https://arxiv.org/pdf/2503.17155)<br>arXiv preprint 2025 | Hybrid | Continuous generation work | Discrete prior and continuous generator | Consideration · Both the discrete prior and continuous generator run at inference. |
| [DC-AR](https://openaccess.thecvf.com/content/ICCV2025/papers/Wu_DC-AR_Efficient_Masked_Autoregressive_Image_Generation_with_Deep_Compression_Hybrid_ICCV_2025_paper.pdf)<br>ICCV 2025 | Masked | Spatial latent positions | Hybrid tokenizer | Consideration · Hybrid reconstruction adds work beyond token prediction. |
| [DQ-VAE](https://openaccess.thecvf.com/content/CVPR2023/papers/Huang_Towards_Accurate_Image_Coding_Improved_Autoregressive_Image_Generation_With_Dynamic_CVPR_2023_paper.pdf)<br>CVPR 2023 | Token-wise | Tokens per region | Train dynamic quantizer and prior | Consideration · Variable lengths complicate batching and require position coding. |
| [DynamicVAR](https://link.springer.com/content/pdf/10.1007/978-981-92-3378-6_16.pdf)<br>ICIC 2026, proceedings 2027 | Hybrid | Representation-specific computation | Route between discrete and continuous paths | Consideration · The mix of selected paths determines runtime. |
| [FARMER](https://openaccess.thecvf.com/content/CVPR2026/papers/Zheng_FARMER_Flow_AutoRegressive_Transformer_over_Pixels_CVPR_2026_paper.pdf)<br>CVPR 2026 | Token-wise | Sequential pixel-space generation | Distill reverse reconstruction | Consideration · Reverse reconstruction requires a separately distilled model. |
| [FlexTok](https://raw.githubusercontent.com/mlresearch/v267/main/assets/bachmann25a/bachmann25a.pdf)<br>ICML 2025 | Token-wise | AR prefix length | Learn ordered codes and train AR prior | Reported scope · Token count excludes the default 25-step decoder. |
| [Frequency groups](https://arxiv.org/pdf/2503.05305)<br>TMLR 2026 | Grouped | Low-frequency sampling steps | Diffusion budgets by frequency | Consideration · High-frequency groups still need conditional sampling. |
| [G-STAR](https://arxiv.org/pdf/2611.13004)<br>arXiv preprint 2026 | Grouped AR | Spatial AR positions | Train grouped tokenizer and predictor | Consideration · The secondary head still models dependencies inside each group. |
| [HART](https://proceedings.iclr.cc/paper_files/paper/2025/file/ab4e1e704c68b0f476c265996f08d283-Paper-Conference.pdf)<br>ICLR 2025 | Scale-wise | Continuous refinement work | Train hybrid tokenizer and generator | Consideration · Continuous residual sampling adds cost over discrete-only synthesis. |
| [ImageFolder](https://proceedings.iclr.cc/paper_files/paper/2025/file/82519a9d318f39096ea507615c61c340-Paper-Conference.pdf)<br>ICLR 2025 | Token-wise | Separate token-stream predictions | Train tokenizer and folded-token generator | Consideration · The streams must remain spatially aligned. |
| [Infinity](https://openaccess.thecvf.com/content/CVPR2025/papers/Han_Infinity_Scaling_Bitwise_AutoRegressive_Modeling_for_High-Resolution_Image_Synthesis_CVPR_2025_paper.pdf)<br>CVPR 2025 | Scale-wise | Vocabulary projection | Bitwise tokenizer and predictor training | Consideration · Bit prediction still requires a sampler for each component. |
| [LacTokGen](https://openaccess.thecvf.com/content/CVPR2026/papers/Xie_LacTokGen_Latent_Consistency_Tokenizer_for_1024-pixel_Image_Generation_by_256_CVPR_2026_paper.pdf)<br>CVPR 2026 | Discrete codes | AR codes and reconstruction steps | Latent-consistency decoder | Consideration · Token prediction and consistency decoding both affect latency. |
| [MergeVQ](https://arxiv.org/pdf/2504.00999)<br>CVPR 2025<br>Also [§4.1](#section-41) | Token-wise | Token count and duplicate KV entries. §5.3 Merge redundant visual codes. §4.1 Remove duplicate KV entries in MergeAR. | Merged latents with positional information | Consideration · Merged entries still need positional information. |
| [MQ-VAE](https://openaccess.thecvf.com/content/CVPR2023/papers/Huang_Not_All_Image_Regions_Matter_Masked_Vector_Quantization_for_Autoregressive_CVPR_2023_paper.pdf)<br>CVPR 2023 | Token-wise | Redundant region codes | Learn mask and location-aware predictor | Consideration · Position prediction and dense restoration add work. |
| [NFIG](https://proceedings.neurips.cc/paper_files/paper/2025/file/24aa1508f9bdb2c2894c00963ce39f18-Paper-Conference.pdf)<br>NeurIPS 2025 | Multiscale | Frequency prediction stages | Low-to-high frequency order | Reported scope · Reported runtime comparisons also vary predictor capacity. |
| [RQ-T](https://openaccess.thecvf.com/content/CVPR2022/papers/Lee_Autoregressive_Image_Generation_Using_Residual_Quantization_CVPR_2022_paper.pdf)<br>CVPR 2022 | Spatial and depth | Spatial grid length | Learn RQ-VAE and depth model | Reported scope · Reported sampling times exclude image decoding. |
| [Semantic 1D codes](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chu26b/chu26b.pdf)<br>ICML 2026 | 1D sequence | Semantic token sequence | Jointly train the tokenizer and generator | Consideration · Joint training makes the tokenizer effect hard to isolate. |
| [Semanticist](https://openaccess.thecvf.com/content/ICCV2025/papers/Wen_Principal_Components_Enable_A_New_Language_of_Images_ICCV_2025_paper.pdf)<br>ICCV 2025 | Ordered latents | Semantic sequence length | Learn compact semantic codes | Consideration · Compact codes must retain enough detail for reconstruction. |
| [Spectral Image Tokenizer](https://openaccess.thecvf.com/content/ICCV2025/papers/Esteves_Spectral_Image_Tokenizer_ICCV_2025_paper.pdf)<br>ICCV 2025 | Multiresolution | Multiresolution token processing | Spectral image codes | Reported scope · Throughput gains depend on output resolution. |
| [SpectralAR](https://openaccess.thecvf.com/content/ICCV2025/papers/Huang_SpectralAR_Spectral_Autoregressive_Visual_Generation_ICCV_2025_paper.pdf)<br>ICCV 2025 | Sequential or grouped | Sequential spectral predictions | Spectral token sequence | Consideration · Larger spectral groups can change generation quality. |
| [UniAR](https://raw.githubusercontent.com/mlresearch/v306/main/assets/peng26k/peng26k.pdf)<br>ICML 2026 | Token-wise | Serial channel prediction | Train joint representation and decoder | Consideration · Bit-level operations and reconstruction still contribute to cost. |
| [UniCompress](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_UniCompress_Token_Compression_for_Unified_Vision-Language_Understanding_and_Generation_CVPR_2026_paper.pdf)<br>CVPR 2026 | Compressed sequence | Main AR sequence length | Smaller AR decompressor | Consideration · The smaller decompressor adds sequential work. |
| [VibeToken](https://openaccess.thecvf.com/content/CVPR2026/papers/Patel_VibeToken_Scaling_1D_Image_Tokenizers_and_Autoregressive_Models_for_Dynamic_CVPR_2026_paper.pdf)<br>CVPR 2026 | Token-wise | Prediction FLOPs | Train tokenizer and generator | Consideration · The reconstruction decoder adds a separate cost. |
| [Vision foundation tokenizer](https://proceedings.neurips.cc/paper_files/paper/2025/file/5a829e299ebc1c1615ddb09e98fb6ce8-Paper-Conference.pdf)<br>NeurIPS 2025 | Adaptive regions | Region token count | Region-dependent quantization | Consideration · Adaptive allocation and guidance settings both affect runtime. |

[Back to index](#method-comparison)

## Section 5.4

**Learned Sampling Acceleration**

| Study | Generation setting | Cost targeted | Setup or requirement | Main limitation or comparison boundary |
| --- | --- | --- | --- | --- |
| [ARINAR](https://arxiv.org/pdf/2503.02883)<br>arXiv preprint 2025 | Masked | Iterative conditional sampling | Train causal inner transformer | Consideration · Component predictions are sequential inside each token. |
| [DistillDec 1](https://arxiv.org/pdf/2412.17153v3)<br>ICLR 2025 | AR teacher | AR teacher evaluations | Train student from AR teacher | Consideration · The student replaces the original inference procedure. |
| [DistillDec 2](https://proceedings.neurips.cc/paper_files/paper/2025/file/085f2a21d3f0cef1585fceaa6dacdc15-Paper-Conference.pdf)<br>NeurIPS 2025 | AR teacher | Full generation steps | Train student and auxiliary score network | Consideration · One-step sampling depends on the distilled student and teacher quality. |
| [Drift-AR](https://arxiv.org/pdf/2603.28049)<br>ECCV 2026 | Token-wise | Conditional sampling and verification | Train drifting and speculative components | Consideration · Drifting and speculation contribute separately to the speedup. |
| [FAR](https://arxiv.org/pdf/2504.18391)<br>arXiv preprint 2025 | Masked | Conditional solver iterations | Train shortcut head | Consideration · The learned sampler still runs at each masked stage. |
| [MARVAL](https://openaccess.thecvf.com/content/CVPR2026/papers/Gu_Masked_Auto-Regressive_Variational_Acceleration_Fast_Inference_Makes_Practical_Reinforcement_Learning_CVPR_2026_paper.pdf)<br>CVPR 2026 | Masked | Conditional sampling iterations | Distill the MAR diffusion head | Consideration · The masked generator still runs across outer stages. |
| [Shao et al.](https://raw.githubusercontent.com/mlresearch/v267/main/assets/shao25b/shao25b.pdf)<br>ICML 2025 | Token-wise | Iterative diffusion calls | Train stochastic prediction head | Consideration · The learned conditional depends on the trained stochastic head. |
| [TokenBridge](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Bridging_Continuous_and_Discrete_Tokens_for_Autoregressive_Visual_Generation_ICCV_2025_paper.pdf)<br>ICCV 2025 | Token-wise | Joint output vocabulary | Train quantizer and component head | Consideration · Dimension-wise decisions still require an inner prediction head. |

[Back to index](#method-comparison)

## License

[CC BY 4.0](https://github.com/statusrank/awesome-ar-image-generation-acceleration/blob/main/LICENSE.md). Linked papers retain their original licenses.
