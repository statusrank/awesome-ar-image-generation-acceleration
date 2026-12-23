# Image Generation Acceleration

[Home](../../../README.md) · [By output](../README.md)

**151 papers.**

- [**ACDiT: Interpolating Autoregressive Conditional Modeling and Diffusion Transformer**](https://arxiv.org/pdf/2412.07720) (TMLR, 2026).
  Caches completed blocks under block-causal attention and samples within each block by diffusion. Image and video timings are reported separately.

- [**Adaptive Visual Autoregressive Acceleration via Dual-Linkage Entropy Analysis**](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26dq/zhang26dq.pdf) (ICML, 2026).
  Entropy-guided adaptive token reduction and cached residual reuse.

- [**AMS-KV: Adaptive KV Caching in Multi-Scale Visual Autoregressive Transformers**](https://arxiv.org/pdf/2511.16047) (AAAI, 2026).
  Retains condensed and local scales with adaptive cache allocation.

- [**Annealed Relaxation of Speculative Decoding for Faster Autoregressive Image Generation**](https://arxiv.org/pdf/2601.09212) (AAAI, 2026).
  Anneals relaxed acceptance with a specified resampling distribution.

- [**ARVAR: Accelerating Visual Autoregressive Model via Attention Retrospect**](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/2002.pdf) (ECCV, 2026).
  Uses earlier attention for token selection and removes a late guidance branch.

- [**Autoregression with Self-Token Prediction**](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26du/chen26du.pdf) (ICML, 2026).
  Self-token prediction generates flexible token groups per step.

- [**Autoregressive Image Generation with Frequency Progression**](https://arxiv.org/pdf/2503.05305) (TMLR, 2026).
  Generates continuous frequency groups progressively and allocates fewer inner diffusion updates to lower-frequency stages.

- [**Autoregressive Image Generation with Linear Complexity: A Spatial-Aware Decay Perspective**](https://arxiv.org/pdf/2507.01652v2) (arXiv preprint, 2026).
  Uses recurrent linear attention with spatially aware decay for autoregressive image generation.

- [**Autoregressive Image Generation with Masked Bit Modeling**](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yu26z/yu26z.pdf) (ICML, 2026).
  Masked bit modeling supports efficient prediction of large-vocabulary image representations.

- [**Autoregressive Image Generation with Randomized Parallel Decoding**](https://proceedings.iclr.cc/paper_files/paper/2026/file/267852def1fd0db257622892c7e3be2a-Paper-Conference.pdf) (ICLR, 2026).
  Decouples position guidance and content prediction for grouped decoding.

- [**BitDance: Scaling Autoregressive Generative Models with Binary Tokens**](https://arxiv.org/pdf/2602.14041) (NeurIPS, 2026, to appear).
  Combines binary visual tokens with a diffusion head and next-patch prediction to generate multiple image tokens in parallel.

- [**CaTok: Taming Mean Flows for One-Dimensional Causal Image Tokenization**](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_CaTok_Taming_Mean_Flows_for_One-Dimensional_Causal_Image_Tokenization_CVPR_2026_paper.pdf) (CVPR, 2026).
  Reconstructs images from compact autoregressive codes with a one-step MeanFlow decoder.

- [**CIAR: Interval-based Collaborative Decoding for Image Generation Acceleration**](https://arxiv.org/pdf/2603.25463v1) (ICLR, 2026).
  Coordinates device-side proposals and interval-based cloud verification to reduce autoregressive image-generation cost and cloud calls.

- [**Continuous Speculative Decoding for Autoregressive Image Generation**](https://arxiv.org/pdf/2411.11925) (ECCV, 2026).
  Uses continuous speculative proposals and approximate trajectory alignment.

- [**CSD: Content-aware Speculative Decoding for Efficient Image Generation**](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26gi/wang26gi.pdf) (ICML, 2026).
  Uses content-dependent acceptance relaxation and resampling.

- [**Decoupled Scale-Wise Autoregressive Modeling for Visual Generation**](https://arxiv.org/pdf/2411.10433) (CVPR Findings, 2026).
  Decouples bidirectional within-scale spatial attention from cross-scale conditioning through a linear-complexity Mamba module.

- [**Depth Adaptive Efficient Visual Autoregressive Modeling**](https://arxiv.org/pdf/2604.17286) (CVPR Findings, 2026).
  Adapts network depth across visual positions and substitutes earlier-scale information for omitted updates.

- [**Drift-AR: Single-Step Visual Autoregressive Generation via Anti-Symmetric Drifting**](https://arxiv.org/pdf/2603.28049) (ECCV, 2026).
  Entropy-guided speculation and one-step drifting decoder.

- [**Dynamic Mixture-of-Experts for Visual Autoregressive Model**](https://arxiv.org/pdf/2510.08629) (ICLR DeLTa Workshop, 2026).
  Uses token-dependent expert routing with scale-dependent thresholds to reduce active feed-forward computation in VAR.

- [**DynamicVAR: Multimodal-Routing-Based Adaptive Visual Autoregressive Image Generation**](https://link.springer.com/content/pdf/10.1007/978-981-92-3378-6_16.pdf) (ICIC 2026, proceedings 2027).
  Routes generation through discrete, hybrid or continuous representation paths to reduce inference cost relative to a fixed-path configuration.

- [**Enabling 8B Bitwise Autoregressive Image Generation on Edge GPUs**](https://iris.unimore.it/bitstream/11380/1400428/4/2026icpr.pdf) (ICPR 2026, proceedings 2027).
  Compresses weights and activations. Adding KV quantization further reduces memory but increases latency in the reported Infinity-8B setting.

- [**End-to-End Autoregressive Image Generation with 1D Semantic Tokenizer**](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chu26b/chu26b.pdf) (ICML, 2026).
  Jointly trains a one-dimensional semantic tokenizer and its autoregressive generator, with sampling FLOPs and H100 throughput comparisons.

- [**Entropy-Aware Dynamic KV Cache Sparsification for Autoregressive Image Generation and Editing**](https://raw.githubusercontent.com/mlresearch/v306/main/assets/tong26k/tong26k.pdf) (ICML, 2026).
  Entropy-aware cache sparsification.

- [**EVAR: Edge Visual Autoregressive Models via Principled Pruning**](https://link.springer.com/content/pdf/10.1007/978-3-032-37086-0_31.pdf) (ECCV, 2026).
  Structured pruning with scale-aware compensation and distillation.

- [**FARMER: Flow AutoRegressive Transformer over Pixels**](https://openaccess.thecvf.com/content/CVPR2026/papers/Zheng_FARMER_Flow_AutoRegressive_Transformer_over_Pixels_CVPR_2026_paper.pdf) (CVPR, 2026).
  Self-supervised dimension reduction reduces sequential sampling burden.

- [**FasterVAR: Plug-and-Play Acceleration for Visual Autoregressive Models**](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26go/li26go.pdf) (ICML, 2026).
  Projects approximately low-rank late-scale features so the Transformer processes representative positions.

- [**FastHybrid: Accelerating Hybrid Autoregressive Image Generation with Lookahead and Guided Decoding**](https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_FastHybrid_Accelerating_Hybrid_Autoregressive_Image_Generation_with_Lookahead_and_Guided_CVPR_2026_paper.pdf) (CVPR, 2026).
  Uses parallel lookahead candidates and conditioning-feature consistency to guide a shorter diffusion sampling trajectory.

- [**FlashAR: Efficient Post-Training Acceleration for Autoregressive Image Generation**](https://arxiv.org/pdf/2605.09430) (arXiv preprint, 2026).
  Adapts a pretrained raster-order generator for parallel horizontal and vertical prediction using an intermediate vertical branch and learned fusion.

- [**G-STAR: Group-Scaled Token Capacity for Deeply Compressed Autoregressive Generation**](https://arxiv.org/pdf/2611.13004) (arXiv preprint, 2026).
  Combines spatially compressed groups of discrete codes with a semi-autoregressive head for efficient prediction within each group.

- [**Generation then Reconstruction: Accelerating Masked Autoregressive Models via Two-Stage Sampling**](https://proceedings.iclr.cc/paper_files/paper/2026/file/d9251dc20346dffe9b6db86dcc6f8cc9-Paper-Conference.pdf) (ICLR, 2026).
  Establishes spatial context with hierarchical checkerboard groups and allocates diffusion-head updates across generation stages and detail regions.

- [**HACK++: Towards More Effective Head-Aware Key-Value Compression for Efficient Visual Autoregressive Modeling**](https://arxiv.org/pdf/2606.08302v1) (arXiv preprint, 2026).
  Separately controls current-scale attention computation and historical KV retention using head-aware budgets.

- [**Head-Aware Key-Value Compression for Efficient Autoregressive Image Generation**](https://arxiv.org/pdf/2605.20600) (arXiv preprint, 2026).
  Estimates head locality during early decoding and combines head-specific cache budgets with stratified token eviction.

- [**Head-Aware KV Cache Compression for Efficient Visual Autoregressive Modeling**](https://arxiv.org/pdf/2504.09261) (AAAI, 2026).
  Head-dependent cache compression.

- [**HeatKV: Head-tuned KV-cache Compression for Visual Autoregressive Modeling**](https://arxiv.org/pdf/2605.14877) (NeurIPS, 2026, to appear).
  Uses offline attention calibration to allocate a fixed KV-cache memory budget to individual head-scale pairs.

- [**HGA-Quant: Heterogeneity-Aware Quantization for AutoRegressive Visual Generation Models**](https://arxiv.org/pdf/2610.15297) (arXiv preprint, 2026).
  Combines tail-aware weight calibration with stage-dependent activation precision allocation.

- [**LacTokGen: Latent Consistency Tokenizer for 1024-pixel Image Generation by 256 Tokens**](https://openaccess.thecvf.com/content/CVPR2026/papers/Xie_LacTokGen_Latent_Consistency_Tokenizer_for_1024-pixel_Image_Generation_by_256_CVPR_2026_paper.pdf) (CVPR, 2026).
  Compact discrete tokens with latent-consistency decoding.

- [**LazyVAR: Accelerating Visual Autoregressive Models via Scale-wise Token Pruning and Parallel Group Decoding**](https://openaccess.thecvf.com/content/CVPR2026/papers/Mao_LazyVAR_Accelerating_Visual_Autoregressive_Models_via_Scale-wise_Token_Pruning_and_CVPR_2026_paper.pdf) (CVPR, 2026).
  Scale-dependent token pruning plus grouped scale decoding.

- [**Learning to Expand Images for Efficient Visual Autoregressive Modeling**](https://arxiv.org/pdf/2511.15499v1) (ACM MM, 2026).
  Spiral expansion with length-adaptive parallel decoding.

- [**LINA: Linear Autoregressive Image Generative Models with Continuous Tokens**](https://arxiv.org/pdf/2601.22630) (arXiv preprint, 2026).
  Combines linear attention with local convolutions and bidirectional KV gating for continuous-token prediction. Reported savings concern attention FLOPs.

- [**LineAR: Autoregressive Image Generation Needs Only a Few Lines of Cached Tokens**](https://arxiv.org/pdf/2512.04857v1) (ECCV, 2026).
  Progressively evicts historical lines outside retained dependency regions.

- [**LISA: Locality-Informed Speculative Decoding for Accelerating Autoregressive Image Generation**](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/1222.pdf) (ECCV, 2026).
  Locality-informed verifier modifies acceptance behavior.

- [**Locality-aware Parallel Decoding for Efficient Autoregressive Image Generation**](https://arxiv.org/pdf/2507.01957v2) (ICLR, 2026).
  Position query tokens and locality-aware parallel generation order.

- [**MADFormer: Mixed Autoregressive and Diffusion Transformers for Continuous Image Generation**](https://proceedings.iclr.cc/paper_files/paper/2026/file/7cdf000d22c6cda21f3cbd7467aaf26f-Paper-Conference.pdf) (ICLR, 2026).
  Allocates AR conditioning layers and iterative diffusion layers.

- [**MARché: Fast Masked Autoregressive Image Generation with Cache-Aware Attention**](https://arxiv.org/pdf/2506.12035) (ECCV, 2026).
  Cache-aware attention and selective KV refresh.

- [**Markovian Scale Prediction: A New Era of Visual Autoregressive Generation**](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Markovian_Scale_Prediction_A_New_Era_of_Visual_Autoregressive_Generation_CVPR_2026_paper.pdf) (CVPR, 2026).
  Compressed history state and limited scale context.

- [**Masked Auto-Regressive Variational Acceleration: Fast Inference Makes Practical Reinforcement Learning**](https://openaccess.thecvf.com/content/CVPR2026/papers/Gu_Masked_Auto-Regressive_Variational_Acceleration_Fast_Inference_Makes_Practical_Reinforcement_Learning_CVPR_2026_paper.pdf) (CVPR, 2026).
  Distills a shorter conditional sampler for a masked AR generator.

- [**MoSs: Mixture of Scales for Efficient High-Resolution Autoregressive Image Generation**](https://ojs.aaai.org/index.php/AAAI/article/download/37611/41573) (AAAI, 2026).
  Mixes scale work and dispatches late refinement selectively.

- [**Multi-Scale Local Speculative Decoding for Image Generation**](https://openaccess.thecvf.com/content/CVPR2026/papers/Peruzzo_Multi-Scale_Local_Speculative_Decoding_for_Image_Generation_CVPR_2026_paper.pdf) (CVPR, 2026).
  Low-resolution proposals with upsampling and spatially local verification.

- [**MVAR: Visual Autoregressive Modeling with Scale and Spatial Markovian Conditioning**](https://proceedings.iclr.cc/paper_files/paper/2026/file/37c6d0bc4d2917dcbea693b18504bd87-Paper-Conference.pdf) (ICLR, 2026).
  Restricts conditioning to adjacent scales and local neighborhoods.

- [**OmniMamba: Efficient and Unified Multimodal Understanding and Generation via State Space Models**](https://link.springer.com/content/pdf/10.1007/978-3-032-37419-6_6.pdf) (ECCV, 2026).
  Uses a state-space autoregressive predictor with measured image-generation timing. Headline long-sequence gains concern text output.

- [**Parallel Jacobi Decoding for Fast Autoregressive Image Generation**](https://openaccess.thecvf.com/content/CVPR2026/papers/Liao_Parallel_Jacobi_Decoding_for_Fast_Autoregressive_Image_Generation_CVPR_2026_paper.pdf) (CVPR, 2026).
  Spatial parallel drafts with adaptive attention masks.

- [**PathRelax: Parallel-Path Relaxed Speculative Jacobi Decoding for Accelerating Auto-Regressive Text-to-Image Generation**](https://arxiv.org/pdf/2606.10492) (arXiv preprint, 2026).
  Searches multiple draft paths with PathExplore and relaxes verification using cross-path semantic similarity in PathRelax.

- [**Post-training Quantization for Hybrid Iterative Generative Models**](https://arxiv.org/pdf/2608.13932) (IEEE TCSVT, 2026).
  Applies hierarchical cluster decoupling and scaling recalibration to low-bit hybrid AR-diffusion models.

- [**Prism-MoE: Efficient Dense-to-MoE Conversion for Visual Autoregressive Generation**](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26gy/li26gy.pdf) (ICML, 2026).
  Dense-to-MoE conversion with sparse expert activation.

- [**Progressive Checkerboards for Autoregressive Multiscale Image Generation**](https://arxiv.org/pdf/2602.03811) (TMLR, 2026).
  Combines cross-scale conditioning with progressive checkerboard groups to reduce sequential sampling rounds.

- [**Progressive Supernet Training for Efficient Visual Autoregressive Modeling**](https://arxiv.org/pdf/2511.16546) (CVPR, 2026).
  Progressive supernet training permits scale-dependent subnet execution.

- [**PTQ4ARVG: Post-Training Quantization for AutoRegressive Visual Generation Models**](https://proceedings.iclr.cc/paper_files/paper/2026/file/81a28be483155f802ddef448d6fc4b57-Paper-Conference.pdf) (ICLR, 2026).
  Post-training weight/activation quantization and calibration.

- [**RADAR: VQ-VAE Decoder of VAR is a Good Student for Restoring Against Degradation by Acceleration**](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_RADAR_VQ-VAE_Decoder_of_VAR_is_a_Good_Student_for_CVPR_2026_paper.pdf) (CVPR, 2026).
  Cost-constrained sparse prediction and decoder adaptation.

- [**Shift-and-Sum Quantization for Visual Autoregressive Models**](https://proceedings.iclr.cc/paper_files/paper/2026/file/89379d5fc6eb34ff98488202fb52b9d0-Paper-Conference.pdf) (ICLR, 2026).
  Shift-and-sum value quantization with calibration resampling.

- [**SJD++: Improved Speculative Jacobi Decoding for Training-free Acceleration of Discrete Auto-regressive Text-to-Image Generation**](https://arxiv.org/pdf/2512.07503v1) (IEEE TPAMI, 2026).
  Retains high-confidence unaccepted draft states.

- [**SJD-PAC: Accelerating Speculative Jacobi Decoding via Proactive Drafting and Adaptive Continuation**](https://openaccess.thecvf.com/content/CVPR2026/papers/Kang_SJD-PAC_Accelerating_Speculative_Jacobi_Decoding_via_Proactive_Drafting_and_Adaptive_CVPR_2026_paper.pdf) (CVPR, 2026).
  Proactive drafting and adaptive continuation.

- [**SJD-PV: Speculative Jacobi Decoding with Phrase Verification for Autoregressive Image Generation**](https://arxiv.org/pdf/2603.06666) (ACM MM, 2026).
  Groups visual-token phrases using corpus co-occurrence and verifies aggregated proposal ratios to reduce repeated Jacobi rounds.

- [**SJD-SV: Speculative Jacobi Decoding with Semantics Verification for Autoregressive Image Generation**](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fd/zhang26fd.pdf) (ICML, 2026).
  Semantic subsequence verification changes the tested/committed positions.

- [**SJD-VP: Speculative Jacobi Decoding with Verification Prediction for Autoregressive Image Generation**](https://arxiv.org/pdf/2603.27115v1) (arXiv preprint, 2026).
  Uses historical probability trajectories to guide candidate construction and verification in Speculative Jacobi Decoding.

- [**SparVAR: Exploring Sparsity in Visual AutoRegressive Modeling for Training-Free Acceleration**](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_SparVAR_Exploring_Sparsity_in_Visual_AutoRegressive_Modeling_for_Training-Free_Acceleration_CVPR_2026_paper.pdf) (CVPR, 2026).
  Predicts sparse attention patterns from earlier scales.

- [**Speculative Coupled Decoding for Training-Free Lossless Acceleration of Autoregressive Visual Generation**](https://arxiv.org/pdf/2510.24211v2) (ICML, 2026).
  Couples stochastic draws across Jacobi iterations to stabilize draft candidates.

- [**SSD: Spatially Speculative Decoding Accelerates Autoregressive Image Generation**](https://arxiv.org/pdf/2606.20543) (arXiv preprint, 2026).
  Proposes horizontal and vertical continuations, then verifies and corrects two-dimensional speculative drafts in parallel.

- [**StepVAR: Structure-Texture Guided Pruning for Visual Autoregressive Models**](https://arxiv.org/pdf/2603.01757) (ACM ICMR, 2026).
  Structural and texture criteria select retained tokens.

- [**The Shape of Speculation: Efficient Draft Topology for Speculative Jacobi Decoding in Autoregressive Image Generation**](https://arxiv.org/pdf/2612.08149) (arXiv preprint, 2026).
  Allocates extra draft candidates to positions likely to benefit from expansion. The latency comparison excludes image decoding.

- [**TMXVAR: Twin Microscaling Floating-Point Quantization for Efficient Visual Autoregressive Model Inference on FPGA**](https://doi.org/10.1109/TCAD.2026.3734745) (IEEE TCAD, 2026).
  Uses low-bit microscaling floating-point formats with FPGA co-design for visual autoregressive inference.

- [**ToProVAR: Efficient Visual Autoregressive Modeling via Tri-Dimensional Entropy-Aware Semantic Analysis and Sparsity Optimization**](https://arxiv.org/pdf/2602.22948) (ICLR, 2026).
  Entropy-guided sparse execution.

- [**Towards Sequence Modeling Alignment between Tokenizer and Autoregressive Model**](https://proceedings.iclr.cc/paper_files/paper/2026/file/d649dd586dba64672a96beff24178125-Paper-Conference.pdf) (ICLR, 2026).
  Trains a tokenizer with a causal decoder for efficient autoregressive prediction. Throughput comparisons concern separately trained generators.

- [**Understanding and Exploiting Diagonal Attention Sparsity in Autoregressive Image Generation**](https://arxiv.org/pdf/2609.19702) (IISWC, 2026).
  Exploits diagonal attention patterns to reduce attention and KV access during raster-order image generation.

- [**UniCompress: Token Compression for Unified Vision-Language Understanding and Generation**](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_UniCompress_Token_Compression_for_Unified_Vision-Language_Understanding_and_Generation_CVPR_2026_paper.pdf) (CVPR, 2026).
  Shortens the main autoregressive visual sequence and expands it with a smaller autoregressive decompressor before image decoding.

- [**Unified Multimodal Autoregressive Modeling with Shared Context—Visual Tokenizer is Key to Unification**](https://raw.githubusercontent.com/mlresearch/v306/main/assets/peng26k/peng26k.pdf) (ICML, 2026).
  Channel-bitwise prediction reduces serial autoregressive steps.

- [**VAR-Q: Tuning-free KV Cache Quantization for Visual Autoregressive Image and Video Generation**](https://arxiv.org/pdf/2611.05380) (NeurIPS, 2026, to appear).
  Quantizes cached keys and values by channel and generation block. Bit packing reduces memory use.

- [**VibeToken: Scaling 1D Image Tokenizers and Autoregressive Models for Dynamic Resolution Generations**](https://openaccess.thecvf.com/content/CVPR2026/papers/Patel_VibeToken_Scaling_1D_Image_Tokenizers_and_Autoregressive_Models_for_Dynamic_CVPR_2026_paper.pdf) (CVPR, 2026).
  Uses short resolution-agnostic codes to reduce autoregressive prediction FLOPs. Image reconstruction remains a separate cost.

- [**Visual Implicit Autoregressive Modeling**](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiang26ah/jiang26ah.pdf) (ICML, 2026).
  Implicit equilibrium layer with variable inference iterations.

- [**VVS: Accelerating Speculative Decoding for Visual Autoregressive Generation via Partial Verification Skipping**](https://openaccess.thecvf.com/content/CVPR2026/papers/Dong_VVS_Accelerating_Speculative_Decoding_for_Visual_Autoregressive_Generation_via_Partial_CVPR_2026_paper.pdf) (CVPR, 2026).
  Skips verification for selected provisional positions.

- [**"Principal Components" Enable A New Language of Images**](https://openaccess.thecvf.com/content/ICCV2025/papers/Wen_Principal_Components_Enable_A_New_Language_of_Images_ICCV_2025_paper.pdf) (ICCV, 2025).
  Learns an ordered compact semantic representation that supports autoregressive image generation with fewer token predictions.

- [**Accelerating Auto-regressive Text-to-Image Generation with Training-free Speculative Jacobi Decoding**](https://proceedings.iclr.cc/paper_files/paper/2025/file/e45c8d054739d31676619e7e11327f68-Paper-Conference.pdf) (ICLR, 2025).
  Jacobi candidate reuse with stochastic verification.

- [**ActVAR: Activating Mixtures of Weights and Tokens for Efficient Visual Autoregressive Generation**](https://arxiv.org/pdf/2511.12893) (arXiv preprint, 2025).
  Uses token-specific expert routing and gated token selection, with feature reconstruction for skipped tokens. Reported savings concern FLOPs.

- [**ARINAR: Bi-Level Autoregressive Feature-by-Feature Generative Models**](https://arxiv.org/pdf/2503.02883) (arXiv preprint, 2025).
  Generates continuous token features through inner autoregression with Gaussian-mixture conditionals.

- [**Beyond Next-Token: Next-X Prediction for Autoregressive Visual Generation**](https://openaccess.thecvf.com/content/ICCV2025/papers/Ren_Beyond_Next-Token_Next-X_Prediction_for_Autoregressive_Visual_Generation_ICCV_2025_paper.pdf) (ICCV, 2025).
  Next-X prediction over flexible entities.

- [**Bridging Continuous and Discrete Tokens for Autoregressive Visual Generation**](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Bridging_Continuous_and_Discrete_Tokens_for_Autoregressive_Visual_Generation_ICCV_2025_paper.pdf) (ICCV, 2025).
  Combines dimension-wise quantization with a lightweight autoregressive head, avoiding a single large-vocabulary categorical prediction.

- [**Collaborative Decoding Makes Visual Auto-Regressive Modeling Efficient**](https://openaccess.thecvf.com/content/CVPR2025/papers/Chen_Collaborative_Decoding_Makes_Visual_Auto-Regressive_Modeling_Efficient_CVPR_2025_paper.pdf) (CVPR, 2025).
  Uses a larger predictor for coarse scales and a smaller one for refinement.

- [**Continuous Visual Autoregressive Generation via Score Maximization**](https://raw.githubusercontent.com/mlresearch/v267/main/assets/shao25b/shao25b.pdf) (ICML, 2025).
  Models continuous conditionals with score maximization instead of iterative diffusion.

- [**D2C: Unlocking the Potential of Continuous Autoregressive Image Generation with Discrete Tokens**](https://arxiv.org/pdf/2503.17155) (arXiv preprint, 2025).
  Uses a compact discrete autoregressive prior to condition a continuous generator, reducing the work of continuous image generation.

- [**DC-AR: Efficient Masked Autoregressive Image Generation with Deep Compression Hybrid Tokenizer**](https://openaccess.thecvf.com/content/ICCV2025/papers/Wu_DC-AR_Efficient_Masked_Autoregressive_Image_Generation_with_Deep_Compression_Hybrid_ICCV_2025_paper.pdf) (ICCV, 2025).
  Deep-compression hybrid tokenizer reduces spatial sequence burden.

- [**Democratizing Text-to-Image Masked Generative Models with Compact Text-Aware One-Dimensional Tokens**](https://openaccess.thecvf.com/content/ICCV2025/papers/Kim_Democratizing_Text-to-Image_Masked_Generative_Models_with_Compact_Text-Aware_One-Dimensional_Tokens_ICCV_2025_paper.pdf) (ICCV, 2025).
  Its continuous TiTok configuration replaces MAR image latents with a shorter one-dimensional representation, with generator throughput measured on a single A100.

- [**DetailFlow: 1D Coarse-to-Fine Autoregressive Image Generation via Next-Detail Prediction**](https://arxiv.org/pdf/2505.21473) (arXiv preprint, 2025).
  Organizes tokens from coarse semantic structure to finer details and uses parallel self-correction during autoregressive generation.

- [**DiSA: Diffusion Step Annealing in Autoregressive Image Generation**](https://arxiv.org/pdf/2505.20297v1) (arXiv preprint, 2025).
  Progressively reduces diffusion-head sampling steps as autoregressive generation advances.

- [**Distilled Decoding 1: One-step Sampling of Image Auto-regressive Models with Flow Matching**](https://arxiv.org/pdf/2412.17153v3) (ICLR, 2025).
  Distills AR sampling into a few-step flow generator.

- [**Distilled Decoding 2: One-step Sampling of Image Auto-regressive Models with Conditional Score Distillation**](https://proceedings.neurips.cc/paper_files/paper/2025/file/085f2a21d3f0cef1585fceaa6dacdc15-Paper-Conference.pdf) (NeurIPS, 2025).
  Conditional score distillation trains a one-step replacement.

- [**Effective and Efficient Masked Image Generation Models**](https://raw.githubusercontent.com/mlresearch/v267/main/assets/you25d/you25d.pdf) (ICML, 2025).
  Combines an exponential masked-position schedule with reduced solver updates and classifier-free guidance restricted to selected intervals.

- [**Fast Autoregressive Models for Continuous Latent Generation**](https://arxiv.org/pdf/2504.18391) (arXiv preprint, 2025).
  Replaces the iterative conditional sampler in masked autoregressive generation with a learned few-step shortcut sampler.

- [**Fast Inference of Visual Autoregressive Model with Adjacency-Adaptive Dynamical Draft Trees**](https://arxiv.org/pdf/2512.21857) (arXiv preprint, 2025).
  Adapts draft-tree depth and branching to spatial adjacency during speculative image decoding.

- [**FastVAR: Linear Visual Autoregressive Modeling via Cached Token Pruning**](https://openaccess.thecvf.com/content/ICCV2025/papers/Guo_FastVAR_Linear_Visual_Autoregressive_Modeling_via_Cached_Token_Pruning_ICCV_2025_paper.pdf) (ICCV, 2025).
  Prunes tokens within a scale and recovers features from the preceding scale. The Infinity configuration also skips the last two scales.

- [**FlexTok: Resampling Images into 1D Token Sequences of Flexible Length**](https://raw.githubusercontent.com/mlresearch/v267/main/assets/bachmann25a/bachmann25a.pdf) (ICML, 2025).
  Uses variable-length code prefixes to control autoregressive prediction work, followed by a learned rectified-flow decoder.

- [**FlexVAR: Flexible Visual Autoregressive Modeling without Residual Prediction**](https://proceedings.neurips.cc/paper_files/paper/2025/file/0d0d75da30e2d81b928d793afe389ad4-Paper-Conference.pdf) (NeurIPS, 2025).
  Ground-truth scale prediction supports variable inference-stage budgets.

- [**FPQVAR: Floating Point Quantization for Visual Autoregressive Model with FPGA Hardware Co-design**](https://arxiv.org/pdf/2505.16335) (arXiv preprint, 2025).
  Uses asymmetric low-bit floating-point formats with learned transformations and an FPGA implementation for visual autoregressive inference.

- [**FreqExit: Enabling Early-Exit Inference for Visual Autoregressive Models via Frequency-Aware Guidance**](https://papers.neurips.cc/paper_files/paper/2025/file/95cb60b65d9f2c0cd78b567ffebde9e6-Paper-Conference.pdf) (NeurIPS, 2025).
  Uses frequency-aware training to make an intermediate prediction and skip later layers when the exit criterion is met.

- [**Frequency-Aware Autoregressive Modeling for Efficient High-Resolution Image Synthesis**](https://arxiv.org/pdf/2507.20454) (ICCV, 2025).
  Frequency-guided token omission and recovery.

- [**Grouped Speculative Decoding for Autoregressive Image Generation**](https://openaccess.thecvf.com/content/ICCV2025/papers/So_Grouped_Speculative_Decoding_for_Autoregressive_Image_Generation_ICCV_2025_paper.pdf) (ICCV, 2025).
  Groups spatially related token candidates for verification.

- [**HART: Efficient Visual Generation with Hybrid Autoregressive Transformer**](https://proceedings.iclr.cc/paper_files/paper/2025/file/ab4e1e704c68b0f476c265996f08d283-Paper-Conference.pdf) (ICLR, 2025).
  Combines discrete autoregressive structure prediction with lightweight continuous residual sampling. Residual sampling adds work relative to discrete-only generation.

- [**Hawk: Leveraging Spatial Context for Faster Autoregressive Text-to-Image Generation**](https://proceedings.neurips.cc/paper_files/paper/2025/file/cba5f2c37ed6599fb9338e470a05e05a-Paper-Conference.pdf) (NeurIPS, 2025).
  Spatial-context drafting improves candidate prediction.

- [**Hierarchical Masked Autoregressive Models with Low-Resolution Token Pivots**](https://raw.githubusercontent.com/mlresearch/v267/main/assets/zheng25i/zheng25i.pdf) (ICML, 2025).
  Low-resolution pivots condition later high-resolution groups.

- [**HMAR: Efficient Hierarchical Masked Auto-Regressive Image Generation**](https://openaccess.thecvf.com/content/CVPR2025/papers/Kumbong_HMAR_Efficient_Hierarchical_Masked_Auto-Regressive_Image_Generation_CVPR_2025_paper.pdf) (CVPR, 2025).
  Hierarchical ordering and IO-aware block-sparse attention kernels.

- [**ImageFolder: Autoregressive Image Generation with Folded Tokens**](https://proceedings.iclr.cc/paper_files/paper/2025/file/82519a9d318f39096ea507615c61c340-Paper-Conference.pdf) (ICLR, 2025).
  Folds spatially aligned token streams and predicts paired codes from shared AR states, reducing inference FLOPs with latency close to VAR in the reported configuration.

- [**Infinity: Scaling Bitwise AutoRegressive Modeling for High-Resolution Image Synthesis**](https://openaccess.thecvf.com/content/CVPR2025/papers/Han_Infinity_Scaling_Bitwise_AutoRegressive_Modeling_for_High-Resolution_Image_Synthesis_CVPR_2025_paper.pdf) (CVPR, 2025).
  Bitwise prediction avoids a very large categorical classifier.

- [**LANTERN++: Enhancing Relaxed Speculative Decoding with Static Tree Drafting for Visual Auto-regressive Models**](https://arxiv.org/pdf/2502.06352) (ICLR SCOPE Workshop, 2025).
  Combines static draft trees with relaxed speculative acceptance for visual autoregressive decoding.

- [**LANTERN: Accelerating Visual Autoregressive Models with Relaxed Speculative Decoding**](https://proceedings.iclr.cc/paper_files/paper/2025/file/5e1c255653eb98cef13f45b2d337c882-Paper-Conference.pdf) (ICLR, 2025).
  Relaxes draft verification over neighborhoods of visually similar codes. The relaxation can change the sampling distribution.

- [**LazyMAR: Accelerating Masked Autoregressive Models via Feature Caching**](https://openaccess.thecvf.com/content/ICCV2025/papers/Yan_LazyMAR_Accelerating_Masked_Autoregressive_Models_via_Feature_Caching_ICCV_2025_paper.pdf) (ICCV, 2025).
  Reuses stable token features and caches the difference between conditional and unconditional outputs.

- [**Make It Efficient: Dynamic Sparse Attention for Autoregressive Image Generation**](https://arxiv.org/pdf/2506.18226) (arXiv preprint, 2025).
  Combines dynamic sparse attention with selective KV-cache updates for visual autoregressive decoding.

- [**Memory-Efficient Visual Autoregressive Modeling with Scale-Aware KV Cache Compression**](https://proceedings.neurips.cc/paper_files/paper/2025/file/14550b451b65682b09f9080026d00a7e-Paper-Conference.pdf) (NeurIPS, 2025).
  Layer-dependent retention of scales and cache entries.

- [**MergeVQ: A Unified Framework for Visual Generation and Representation with Disentangled Token Merging and Quantization**](https://arxiv.org/pdf/2504.00999) (CVPR, 2025).
  Merges redundant visual latents and removes duplicate tokens from the MergeAR KV cache, retaining their positional information.

- [**Neighboring Autoregressive Modeling for Efficient Visual Generation**](https://openaccess.thecvf.com/content/ICCV2025/papers/He_Neighboring_Autoregressive_Modeling_for_Efficient_Visual_Generation_ICCV_2025_paper.pdf) (ICCV, 2025).
  Neighbor expansion with dimension-oriented parallel prediction heads.

- [**NFIG: Multi-Scale Autoregressive Image Generation via Frequency Ordering**](https://proceedings.neurips.cc/paper_files/paper/2025/file/24aa1508f9bdb2c2894c00963ce39f18-Paper-Conference.pdf) (NeurIPS, 2025).
  Organizes multiscale autoregressive generation from low to high frequencies. Reported runtime comparisons also vary model capacity.

- [**Numerical Pruning for Efficient Autoregressive Models**](https://arxiv.org/pdf/2412.12441) (AAAI, 2025).
  Numerical-score structured pruning.

- [**Parallelized Autoregressive Visual Generation**](https://openaccess.thecvf.com/content/CVPR2025/papers/Wang_Parallelized_Autoregressive_Visual_Generation_CVPR_2025_paper.pdf) (CVPR, 2025).
  Generates spatially distant groups concurrently.

- [**Plug-and-Play Context Feature Reuse for Efficient Masked Generation**](https://proceedings.neurips.cc/paper_files/paper/2025/file/2e628a90ac4accdbcc67e8c960c1817f-Paper-Conference.pdf) (NeurIPS, 2025).
  Alternates full evaluations with low-cost cached-context steps.

- [**RandAR: Decoder-only Autoregressive Visual Generation in Random Orders**](https://openaccess.thecvf.com/content/CVPR2025/papers/Pang_RandAR_Decoder-only_Autoregressive_Visual_Generation_in_Random_Orders_CVPR_2025_paper.pdf) (CVPR, 2025).
  Position instruction tokens enable parallel decoding.

- [**Scalable Autoregressive Image Generation with Mamba**](https://arxiv.org/pdf/2408.12245v5) (arXiv preprint, 2025).
  Uses a Mamba-based image predictor with linear sequence processing and recurrent generation.

- [**SkipVAR: Accelerating Visual Autoregressive Modeling via Adaptive Frequency-Aware Skipping**](https://arxiv.org/pdf/2506.08908v3) (arXiv preprint, 2025).
  Uses sample-dependent frequency statistics to skip later scales or omit selected unconditional guidance evaluations.

- [**Spectral Image Tokenizer**](https://openaccess.thecvf.com/content/ICCV2025/papers/Esteves_Spectral_Image_Tokenizer_ICCV_2025_paper.pdf) (ICCV, 2025).
  Uses spectral image codes for autoregressive generation at multiple resolutions. Reported throughput benefits depend on the requested resolution.

- [**SpectralAR: Spectral Autoregressive Visual Generation**](https://openaccess.thecvf.com/content/ICCV2025/papers/Huang_SpectralAR_Spectral_Autoregressive_Visual_Generation_ICCV_2025_paper.pdf) (ICCV, 2025).
  Uses compact spectral tokens with sequential or grouped prediction. Grouped configurations trade generation time against image quality.

- [**Speculative Jacobi-Denoising Decoding for Accelerating Autoregressive Text-to-image Generation**](https://proceedings.neurips.cc/paper_files/paper/2025/file/726ab29b61a749b36d2593648716ae3c-Paper-Conference.pdf) (NeurIPS, 2025).
  Fine-tunes noisy embeddings for next-clean-token prediction.

- [**SSD: Spatial-Semantic Head Decoupling for Efficient Autoregressive Image Generation**](https://arxiv.org/pdf/2510.18716v1) (arXiv preprint, 2025).
  Retains a recent window for spatial-locality heads and selected historical tokens for semantic-sink heads.

- [**Switti: Designing Scale-Wise Transformers for Text-to-Image Synthesis**](https://arxiv.org/pdf/2412.01819v4) (arXiv preprint, 2025).
  Conditions each scale on the preceding token map and omits selected unconditional guidance evaluations during refinement.

- [**Token-Shuffle: Towards High-Resolution Image Generation with Autoregressive Models**](https://arxiv.org/pdf/2504.17789) (arXiv preprint, 2025).
  Merges neighboring token embeddings along the channel dimension to shorten the Transformer sequence, then restores spatial positions with token-unshuffle.

- [**Towards Better & Faster Autoregressive Image Generation: From the Perspective of Entropy**](https://proceedings.neurips.cc/paper_files/paper/2025/file/2d1c26fa38f31aca8712055758194bac-Paper-Conference.pdf) (NeurIPS, 2025).
  Entropy controls temperature and relaxed acceptance.

- [**Vision Foundation Models as Effective Visual Tokenizers for Autoregressive Generation**](https://proceedings.neurips.cc/paper_files/paper/2025/file/5a829e299ebc1c1615ddb09e98fb6ce8-Paper-Conference.pdf) (NeurIPS, 2025).
  Uses region-adaptive quantization of foundation-model features to reduce AR token count and supports generation without classifier-free guidance.

- [**When Worse is Better: Navigating the Compression Generation Trade-off In Visual Tokenization**](https://proceedings.neurips.cc/paper_files/paper/2025/file/b6425ecad28e4960cb4a622beb338ffe-Paper-Conference.pdf) (NeurIPS, 2025).
  Regularizes tokenization with an autoregressive prediction objective, enabling comparable generation quality with fewer tokens and a smaller predictor.

- [**ZipAR: Parallel Autoregressive Image Generation through Spatial Locality**](https://raw.githubusercontent.com/mlresearch/v267/main/assets/he25b/he25b.pdf) (ICML, 2025).
  Spatially parallel decoding with local context windows.

- [**Customize Your Visual Autoregressive Recipe with Set Autoregressive Modeling**](https://arxiv.org/pdf/2410.10511) (arXiv preprint, 2024).
  Predicts sets of image tokens conditioned on completed sets, allowing flexible group sizes and fewer sequential generation stages.

- [**E-CAR: Efficient Continuous Autoregressive Image Generation via Multistage Modeling**](https://arxiv.org/pdf/2412.14170v2) (arXiv preprint, 2024).
  Distributes a continuous flow trajectory across increasing resolutions, limiting high-resolution denoising work.

- [**LiteVAR: Compressing Visual Autoregressive Modelling with Efficient Attention and Quantization**](https://arxiv.org/pdf/2411.17178) (NeurIPS Workshop on Machine Learning and Compression, 2024).
  Combines scale-dependent attention windows with guidance-branch attention sharing and mixed-precision quantization.

- [**Visual Autoregressive Modeling: Scalable Image Generation via Next-Scale Prediction**](https://proceedings.neurips.cc/paper_files/paper/2024/file/9a24e284b187f662681440ba15c416fb-Paper-Conference.pdf) (NeurIPS, 2024).
  Next-scale prediction replaces raster next-token progression.

- [**Efficient-VQGAN: Towards High-Resolution Image Generation with Efficient Vision Transformers**](https://openaccess.thecvf.com/content/ICCV2023/papers/Cao_Efficient-VQGAN_Towards_High-Resolution_Image_Generation_with_Efficient_Vision_Transformers_ICCV_2023_paper.pdf) (ICCV, 2023).
  Combines global and local prediction with block-wise autoregressive generation to reduce sequential sampling work.

- [**Not All Image Regions Matter: Masked Vector Quantization for Autoregressive Image Generation**](https://openaccess.thecvf.com/content/CVPR2023/papers/Huang_Not_All_Image_Regions_Matter_Masked_Vector_Quantization_for_Autoregressive_CVPR_2023_paper.pdf) (CVPR, 2023).
  Omits redundant region codes, predicts retained codes and positions, and restores dense features before image decoding.

- [**Towards Accurate Image Coding: Improved Autoregressive Image Generation With Dynamic Vector Quantization**](https://openaccess.thecvf.com/content/CVPR2023/papers/Huang_Towards_Accurate_Image_Coding_Improved_Autoregressive_Image_Generation_With_Dynamic_CVPR_2023_paper.pdf) (CVPR, 2023).
  Allocates variable-length codes across image regions and predicts their positions and contents to reduce autoregressive sampling cost.

- [**Autoregressive Image Generation Using Residual Quantization**](https://openaccess.thecvf.com/content/CVPR2022/papers/Lee_Autoregressive_Image_Generation_Using_Residual_Quantization_CVPR_2022_paper.pdf) (CVPR, 2022).
  Reduces the spatial code grid through residual quantization and predicts code stacks. Reported sampling times exclude image decoding.

- [**Locally Hierarchical Auto-Regressive Modeling for Image Generation**](https://proceedings.neurips.cc/paper_files/paper/2022/file/67d60c2694f4fecd18fa04d1fa8c0a5c-Paper-Conference.pdf) (NeurIPS, 2022).
  Models local code pyramids and samples fine-code groups in parallel after their coarse code is generated.

- [**Accelerating Feedforward Computation via Parallel Nonlinear Equation Solving**](https://proceedings.mlr.press/v139/song21a/song21a.pdf) (ICML, 2021).
  Parallel nonlinear fixed-point solving.

- [**Anytime Sampling for Autoregressive Models via Ordered Autoencoding**](https://arxiv.org/pdf/2102.11495) (ICLR, 2021).
  Orders latent dimensions by reconstruction importance so AR sampling can stop before all codes are generated.

- [**PixelPyramids: Exact Inference Models from Lossless Image Pyramids**](https://openaccess.thecvf.com/content/ICCV2021/papers/Mahajan_PixelPyramids_Exact_Inference_Models_From_Lossless_Image_Pyramids_ICCV_2021_paper.pdf) (ICCV, 2021).
  Uses lossless image pyramids and local conditional dependencies to parallelize block-autoregressive pixel generation.

- [**Predictive Sampling with Forecasting Autoregressive Models**](https://proceedings.mlr.press/v119/wiggers20a/wiggers20a.pdf) (ICML, 2020).
  Uses fixed-point updates and learned forecasts to sample future image variables with fewer sequential AR evaluations.

- [**Axial Attention in Multidimensional Transformers**](https://arxiv.org/pdf/1912.12180) (arXiv preprint, 2019).
  Factorizes attention across image axes and supports semi-parallel autoregressive sampling.

- [**Blockwise Parallel Decoding for Deep Autoregressive Models**](https://proceedings.neurips.cc/paper_files/paper/2018/file/c4127b9194fe8562c64dc0f5bf2c93bc-Paper.pdf) (NeurIPS, 2018).
  Predicts a provisional block and commits its verified prefix. The image experiment concerns super-resolution.

- [**Fast Generation for Convolutional Autoregressive Models**](https://openreview.net/references/pdf?id=rkdF0ZNKl) (ICLR Workshop, 2017).
  Caches intermediate convolutional states to avoid repeated receptive-field computation during PixelCNN++ image generation.

- [**Parallel Multiscale Autoregressive Density Estimation**](https://proceedings.mlr.press/v70/reed17a/reed17a.pdf) (ICML, 2017).
  Uses a learned multiscale pixel-group factorization for parallel image sampling, changing the original PixelCNN dependencies.


## License

[CC BY 4.0](../../../LICENSE.md). Linked papers retain their original licenses.
