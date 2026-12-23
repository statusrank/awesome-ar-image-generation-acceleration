# Paper Categories

[Home](../README.md) · [By output](by-task/README.md) · [By year](by-year.md) · [By venue](by-venue.md)

**151 papers.**

| Category | Papers |
|---|---:|
| [Accelerating Sampling and Decoding](sampling-and-decoding/README.md) | 34 |
| [Reducing Conditional Computation](conditional-computation/README.md) | 42 |
| [Designing Efficient Autoregressive Generators](efficient-generators/README.md) | 80 |
| [Video Generation Acceleration](video-generation/README.md) | 5 |

## Compare methods

Each section links to a comparison of the methods, their generation settings and the computation they change. Each paper has one primary section. The last column also counts secondary placements.

| Survey section | Primary | All discussions |
|---|---:|---:|
| [3.1 Parallel and Speculative Decoding](sampling-and-decoding/README.md#31-parallel-and-speculative-decoding) | 27 | 27 |
| [3.2 Generation Scheduling](sampling-and-decoding/README.md#32-generation-scheduling) | 6 | 7 |
| [4.1 Feature Reuse and KV-Cache Management](conditional-computation/README.md#41-feature-reuse-and-kv-cache-management) | 13 | 14 |
| [4.2 Selective Attention and Network Computation](conditional-computation/README.md#42-selective-attention-and-network-computation) | 14 | 16 |
| [4.3 Guidance and Conditional-Sampling Reduction](conditional-computation/README.md#43-guidance-and-conditional-sampling-reduction) | 3 | 8 |
| [4.4 Numerical Precision and Quantization](conditional-computation/README.md#44-numerical-precision-and-quantization) | 8 | 9 |
| [5.1 Efficient AR Predictors](efficient-generators/README.md#51-efficient-ar-predictors) | 16 | 16 |
| [5.2 Efficient Generation Structures and Conditioning](efficient-generators/README.md#52-efficient-generation-structures-and-conditioning) | 25 | 25 |
| [5.3 Efficient Visual Representations and Reconstruction](efficient-generators/README.md#53-efficient-visual-representations-and-reconstruction) | 31 | 32 |
| [5.4 Learned Sampling Acceleration](efficient-generators/README.md#54-learned-sampling-acceleration) | 8 | 8 |

## Methods spanning sections

| Method | Primary mechanism | Also discussed in |
|---|---|---|
| ADSA | [4.1 Feature Reuse and KV-Cache Management](conditional-computation/README.md#41-feature-reuse-and-kv-cache-management) | [4.2 Selective Attention and Network Computation](conditional-computation/README.md#42-selective-attention-and-network-computation) |
| DetailFlow | [5.2 Efficient Generation Structures and Conditioning](efficient-generators/README.md#52-efficient-generation-structures-and-conditioning) | [5.3 Efficient Visual Representations and Reconstruction](efficient-generators/README.md#53-efficient-visual-representations-and-reconstruction) |
| FastVAR | [4.2 Selective Attention and Network Computation](conditional-computation/README.md#42-selective-attention-and-network-computation) | [3.2 Generation Scheduling](sampling-and-decoding/README.md#32-generation-scheduling) |
| GtR | [3.2 Generation Scheduling](sampling-and-decoding/README.md#32-generation-scheduling) | [4.3 Guidance and Conditional-Sampling Reduction](conditional-computation/README.md#43-guidance-and-conditional-sampling-reduction) |
| HACK++ | [4.1 Feature Reuse and KV-Cache Management](conditional-computation/README.md#41-feature-reuse-and-kv-cache-management) | [4.2 Selective Attention and Network Computation](conditional-computation/README.md#42-selective-attention-and-network-computation) |
| LazyMAR | [4.1 Feature Reuse and KV-Cache Management](conditional-computation/README.md#41-feature-reuse-and-kv-cache-management) | [4.3 Guidance and Conditional-Sampling Reduction](conditional-computation/README.md#43-guidance-and-conditional-sampling-reduction) |
| LiteVAR | [4.2 Selective Attention and Network Computation](conditional-computation/README.md#42-selective-attention-and-network-computation) | [4.3 Guidance and Conditional-Sampling Reduction](conditional-computation/README.md#43-guidance-and-conditional-sampling-reduction) · [4.4 Numerical Precision and Quantization](conditional-computation/README.md#44-numerical-precision-and-quantization) |
| MergeVQ | [5.3 Efficient Visual Representations and Reconstruction](efficient-generators/README.md#53-efficient-visual-representations-and-reconstruction) | [4.1 Feature Reuse and KV-Cache Management](conditional-computation/README.md#41-feature-reuse-and-kv-cache-management) |
| SkipVAR | [3.2 Generation Scheduling](sampling-and-decoding/README.md#32-generation-scheduling) | [4.3 Guidance and Conditional-Sampling Reduction](conditional-computation/README.md#43-guidance-and-conditional-sampling-reduction) |
| Switti | [5.2 Efficient Generation Structures and Conditioning](efficient-generators/README.md#52-efficient-generation-structures-and-conditioning) | [4.3 Guidance and Conditional-Sampling Reduction](conditional-computation/README.md#43-guidance-and-conditional-sampling-reduction) |

## License

[CC BY 4.0](../LICENSE.md). Linked papers retain their original licenses.
