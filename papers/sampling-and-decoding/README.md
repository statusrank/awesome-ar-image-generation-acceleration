# Accelerating Sampling and Decoding

[Home](../../README.md) · [Categories](../README.md)

Parallel and speculative decoding, followed by generation scheduling.

**34 papers.**

[![Draft construction, verification and scheduling for token-wise, scale-wise and masked generation.](../../assets/figures/Fig4.png)](../../assets/figures/Fig4.png)

[3.1 Parallel and Speculative Decoding](../sampling-and-decoding/README.md#31-parallel-and-speculative-decoding) · [3.2 Generation Scheduling](../sampling-and-decoding/README.md#32-generation-scheduling)

[Compare methods across sections](../README.md#methods-spanning-sections) · [Open full-size diagram](../../assets/figures/Fig4.png)

The setup describes the configuration studied. “No retraining” can still involve calibration, additional models or runtime selection. For methods discussed in several sections, the first section link marks the primary mechanism.

## 3.1 Parallel and Speculative Decoding

Count accepted tokens per verification pass together with the work spent drafting and checking candidates. Relaxed acceptance can change the output distribution.

| Paper | Method and generation | What changes | Setup |
|---|---|---|---|
| [Annealed Relaxation of Speculative Decoding for Faster Autoregressive Image Generation](https://arxiv.org/pdf/2601.09212) (AAAI, 2026). | **COOL-SD**<br>Token-wise | Anneals relaxed acceptance with a specified resampling distribution. | Train an EAGLE-style drafter |
| [CIAR: Interval-based Collaborative Decoding for Image Generation Acceleration](https://arxiv.org/pdf/2603.25463v1) (ICLR, 2026). | **CIAR**<br>Token-wise | Coordinates device-side proposals and interval-based cloud verification to reduce autoregressive image-generation cost and cloud calls. | Device drafter and cloud verifier |
| [Continuous Speculative Decoding for Autoregressive Image Generation](https://arxiv.org/pdf/2411.11925) (ECCV, 2026). | **CSpD**<br>Masked | Uses continuous speculative proposals and approximate trajectory alignment. | Compatible draft and target models |
| [CSD: Content-aware Speculative Decoding for Efficient Image Generation](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26gi/wang26gi.pdf) (ICML, 2026). | **CSD**<br>Token-wise | Uses content-dependent acceptance relaxation and resampling. | No retraining with self-drafting |
| [LISA: Locality-Informed Speculative Decoding for Accelerating Autoregressive Image Generation](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/1222.pdf) (ECCV, 2026). | **LISA**<br>Token-wise | Locality-informed verifier modifies acceptance behavior. | Train a drafter using nearby codes as supervision |
| [Multi-Scale Local Speculative Decoding for Image Generation](https://openaccess.thecvf.com/content/CVPR2026/papers/Peruzzo_Multi-Scale_Local_Speculative_Decoding_for_Image_Generation_CVPR_2026_paper.pdf) (CVPR, 2026). | **MuLo-SD**<br>Token-wise | Low-resolution proposals with upsampling and spatially local verification. | Low-resolution model and upsampler |
| [PathRelax: Parallel-Path Relaxed Speculative Jacobi Decoding for Accelerating Auto-Regressive Text-to-Image Generation](https://arxiv.org/pdf/2606.10492) (arXiv preprint, 2026). | **PathSpec / PathRelax**<br>Token-wise | Searches multiple draft paths with PathExplore and relaxes verification using cross-path semantic similarity in PathRelax. | Multi-path drafts and relaxed verification |
| [SJD++: Improved Speculative Jacobi Decoding for Training-free Acceleration of Discrete Auto-regressive Text-to-Image Generation](https://arxiv.org/pdf/2512.07503v1) (IEEE TPAMI, 2026). | **SJD++**<br>Token-wise | Retains high-confidence unaccepted draft states. | No retraining |
| [SJD-PAC: Accelerating Speculative Jacobi Decoding via Proactive Drafting and Adaptive Continuation](https://openaccess.thecvf.com/content/CVPR2026/papers/Kang_SJD-PAC_Accelerating_Speculative_Jacobi_Decoding_via_Proactive_Drafting_and_Adaptive_CVPR_2026_paper.pdf) (CVPR, 2026). | **SJD-PAC**<br>Token-wise | Proactive drafting and adaptive continuation. | No retraining |
| [SJD-PV: Speculative Jacobi Decoding with Phrase Verification for Autoregressive Image Generation](https://arxiv.org/pdf/2603.06666) (ACM MM, 2026). | **SJD-PV**<br>Token-wise | Groups visual-token phrases using corpus co-occurrence and verifies aggregated proposal ratios to reduce repeated Jacobi rounds. | Visual phrase co-occurrence statistics |
| [SJD-SV: Speculative Jacobi Decoding with Semantics Verification for Autoregressive Image Generation](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fd/zhang26fd.pdf) (ICML, 2026). | **SJD-SV**<br>Token-wise | Semantic subsequence verification changes the tested/committed positions. | No retraining |
| [SJD-VP: Speculative Jacobi Decoding with Verification Prediction for Autoregressive Image Generation](https://arxiv.org/pdf/2603.27115v1) (arXiv preprint, 2026). | **SJD-VP**<br>Token-wise | Uses historical probability trajectories to guide candidate construction and verification in Speculative Jacobi Decoding. | No retraining |
| [Speculative Coupled Decoding for Training-Free Lossless Acceleration of Autoregressive Visual Generation](https://arxiv.org/pdf/2510.24211v2) (ICML, 2026). | **SCD**<br>Token-wise | Couples stochastic draws across Jacobi iterations to stabilize draft candidates. | No retraining |
| [SSD: Spatially Speculative Decoding Accelerates Autoregressive Image Generation](https://arxiv.org/pdf/2606.20543) (arXiv preprint, 2026). | **Spatial SSD**<br>Token-wise | Proposes horizontal and vertical continuations, then verifies and corrects two-dimensional speculative drafts in parallel. | Train spatial heads on model outputs |
| [The Shape of Speculation: Efficient Draft Topology for Speculative Jacobi Decoding in Autoregressive Image Generation](https://arxiv.org/pdf/2612.08149) (arXiv preprint, 2026). | **FlexJacobi**<br>Token-wise | Allocates extra draft candidates to positions likely to benefit from expansion. The latency comparison excludes image decoding. | No retraining |
| [VVS: Accelerating Speculative Decoding for Visual Autoregressive Generation via Partial Verification Skipping](https://openaccess.thecvf.com/content/CVPR2026/papers/Dong_VVS_Accelerating_Speculative_Decoding_for_Visual_Autoregressive_Generation_via_Partial_CVPR_2026_paper.pdf) (CVPR, 2026). | **VVS**<br>Token-wise | Skips verification for selected provisional positions. | Provide a pretrained drafter |
| [Accelerating Auto-regressive Text-to-Image Generation with Training-free Speculative Jacobi Decoding](https://proceedings.iclr.cc/paper_files/paper/2025/file/e45c8d054739d31676619e7e11327f68-Paper-Conference.pdf) (ICLR, 2025). | **SJD**<br>Token-wise | Jacobi candidate reuse with stochastic verification. | No retraining or separate drafter |
| [Fast Inference of Visual Autoregressive Model with Adjacency-Adaptive Dynamical Draft Trees](https://arxiv.org/pdf/2512.21857) (arXiv preprint, 2025). | **ADT-Tree**<br>Token-wise | Adapts draft-tree depth and branching to spatial adjacency during speculative image decoding. | Train or reuse a visual EAGLE-style drafter |
| [Grouped Speculative Decoding for Autoregressive Image Generation](https://openaccess.thecvf.com/content/ICCV2025/papers/So_Grouped_Speculative_Decoding_for_Autoregressive_Image_Generation_ICCV_2025_paper.pdf) (ICCV, 2025). | **GSD**<br>Token-wise | Groups spatially related token candidates for verification. | No retraining with SJD |
| [Hawk: Leveraging Spatial Context for Faster Autoregressive Text-to-Image Generation](https://proceedings.neurips.cc/paper_files/paper/2025/file/cba5f2c37ed6599fb9338e470a05e05a-Paper-Conference.pdf) (NeurIPS, 2025). | **Hawk**<br>Token-wise | Spatial-context drafting improves candidate prediction. | Train heads with a frozen target |
| [LANTERN++: Enhancing Relaxed Speculative Decoding with Static Tree Drafting for Visual Auto-regressive Models](https://arxiv.org/pdf/2502.06352) (ICLR SCOPE Workshop, 2025). | **LANTERN++**<br>Token-wise | Combines static draft trees with relaxed speculative acceptance for visual autoregressive decoding. | Train an auxiliary drafter |
| [LANTERN: Accelerating Visual Autoregressive Models with Relaxed Speculative Decoding](https://proceedings.iclr.cc/paper_files/paper/2025/file/5e1c255653eb98cef13f45b2d337c882-Paper-Conference.pdf) (ICLR, 2025). | **LANTERN**<br>Token-wise | Relaxes draft verification over neighborhoods of visually similar codes. The relaxation can change the sampling distribution. | Train an auxiliary drafter in the reported setup |
| [Speculative Jacobi-Denoising Decoding for Accelerating Autoregressive Text-to-image Generation](https://proceedings.neurips.cc/paper_files/paper/2025/file/726ab29b61a749b36d2593648716ae3c-Paper-Conference.pdf) (NeurIPS, 2025). | **SJD²**<br>Token-wise | Fine-tunes noisy embeddings for next-clean-token prediction. | Fine-tune the predictor on noisy embeddings |
| [Towards Better & Faster Autoregressive Image Generation: From the Perspective of Entropy](https://proceedings.neurips.cc/paper_files/paper/2025/file/2d1c26fa38f31aca8712055758194bac-Paper-Conference.pdf) (NeurIPS, 2025). | **Entropy-based decoding**<br>Token-wise | Entropy controls temperature and relaxed acceptance. | Entropy-dependent acceptance thresholds |
| [Accelerating Feedforward Computation via Parallel Nonlinear Equation Solving](https://proceedings.mlr.press/v139/song21a/song21a.pdf) (ICML, 2021). | **Jacobi**<br>Token-wise | Parallel nonlinear fixed-point solving. | No retraining |
| [Predictive Sampling with Forecasting Autoregressive Models](https://proceedings.mlr.press/v119/wiggers20a/wiggers20a.pdf) (ICML, 2020). | **Predictive Sampling**<br>Token-wise | Uses fixed-point updates and learned forecasts to sample future image variables with fewer sequential AR evaluations. | Train a forecaster for the learned variant |
| [Blockwise Parallel Decoding for Deep Autoregressive Models](https://proceedings.neurips.cc/paper_files/paper/2018/file/c4127b9194fe8562c64dc0f5bf2c93bc-Paper.pdf) (NeurIPS, 2018). | **Blockwise decoding**<br>Token-wise | Predicts a provisional block and commits its verified prefix. The image experiment concerns super-resolution. | Block proposals and a scoring model for super-resolution |

[Back to sections](#accelerating-sampling-and-decoding)

## 3.2 Generation Scheduling

Larger prediction groups can reduce the number of stages. Check which earlier tokens are available to condition each group.

| Paper | Method and generation | What changes | Setup |
|---|---|---|---|
| [Generation then Reconstruction: Accelerating Masked Autoregressive Models via Two-Stage Sampling](https://proceedings.iclr.cc/paper_files/paper/2026/file/d9251dc20346dffe9b6db86dcc6f8cc9-Paper-Conference.pdf) (ICLR, 2026). | **GtR**<br>Masked | Establishes spatial context with hierarchical checkerboard groups and allocates diffusion-head updates across generation stages and detail regions. | No retraining<br>[§3.2](../sampling-and-decoding/README.md#32-generation-scheduling) · [§4.3](../conditional-computation/README.md#43-guidance-and-conditional-sampling-reduction) |
| [MoSs: Mixture of Scales for Efficient High-Resolution Autoregressive Image Generation](https://ojs.aaai.org/index.php/AAAI/article/download/37611/41573) (AAAI, 2026). | **MoSs**<br>Scale-wise | Mixes scale work and dispatches late refinement selectively. | No retraining |
| [Parallel Jacobi Decoding for Fast Autoregressive Image Generation](https://openaccess.thecvf.com/content/CVPR2026/papers/Liao_Parallel_Jacobi_Decoding_for_Fast_Autoregressive_Image_Generation_CVPR_2026_paper.pdf) (CVPR, 2026). | **PJD**<br>Token-wise | Spatial parallel drafts with adaptive attention masks. | No retraining |
| [FastVAR: Linear Visual Autoregressive Modeling via Cached Token Pruning](https://openaccess.thecvf.com/content/ICCV2025/papers/Guo_FastVAR_Linear_Visual_Autoregressive_Modeling_via_Cached_Token_Pruning_ICCV_2025_paper.pdf) (ICCV, 2025). | **FastVAR**<br>Scale-wise | Prunes tokens within a scale and recovers features from the preceding scale. The Infinity configuration also skips the last two scales. | No retraining<br>[§4.2](../conditional-computation/README.md#42-selective-attention-and-network-computation) · [§3.2](../sampling-and-decoding/README.md#32-generation-scheduling) |
| [SkipVAR: Accelerating Visual Autoregressive Modeling via Adaptive Frequency-Aware Skipping](https://arxiv.org/pdf/2506.08908v3) (arXiv preprint, 2025). | **SkipVAR**<br>Scale-wise | Uses sample-dependent frequency statistics to skip later scales or omit selected unconditional guidance evaluations. | Fit logistic classifiers without retraining the generator<br>[§3.2](../sampling-and-decoding/README.md#32-generation-scheduling) · [§4.3](../conditional-computation/README.md#43-guidance-and-conditional-sampling-reduction) |
| [ZipAR: Parallel Autoregressive Image Generation through Spatial Locality](https://raw.githubusercontent.com/mlresearch/v267/main/assets/he25b/he25b.pdf) (ICML, 2025). | **ZipAR**<br>Token-wise | Spatially parallel decoding with local context windows. | No retraining |
| [Visual Autoregressive Modeling: Scalable Image Generation via Next-Scale Prediction](https://proceedings.neurips.cc/paper_files/paper/2024/file/9a24e284b187f662681440ba15c416fb-Paper-Conference.pdf) (NeurIPS, 2024). | **VAR**<br>Scale-wise | Next-scale prediction replaces raster next-token progression. | Coarse-to-fine scale predictor |

[Back to sections](#accelerating-sampling-and-decoding)


## License

[CC BY 4.0](../../LICENSE.md). Linked papers retain their original licenses.
