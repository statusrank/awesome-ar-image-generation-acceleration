# Paper Categories

[Home](../README.md) · [All image studies](by-task/image/README.md) · [By year](by-year.md) · [By venue](by-venue.md)

**151 papers.**

| Category | Papers |
|---|---:|
| [Accelerating Sampling and Decoding](sampling-and-decoding/README.md) | 34 |
| [Reducing Conditional Computation](conditional-computation/README.md) | 42 |
| [Designing Efficient Autoregressive Generators](efficient-generators/README.md) | 80 |

## Compare methods

[Scope and related surveys](scope.md) · [Compare all methods](methods.md)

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

The main operation a method changes determines its primary section. Additional links identify complementary mechanisms discussed elsewhere in the survey. The final column explains what to check when interpreting the reported gains.

| Method | Primary operation | Additional operation | Comparison caveat |
|---|---|---|---|
| ADSA | [Update selected KV entries (§4.1)](conditional-computation/README.md#41-feature-reuse-and-kv-cache-management) | [Restrict attention to selected entries (§4.2)](conditional-computation/README.md#42-selective-attention-and-network-computation) | Measure cache storage and attention work separately. |
| DetailFlow | [Predict details in parallel (§5.2)](efficient-generators/README.md#52-efficient-generation-structures-and-conditioning) | [Order semantic codes from coarse to fine (§5.3)](efficient-generators/README.md#53-efficient-visual-representations-and-reconstruction) | Parallel groups depend on the structure of the learned codes. |
| FastVAR | [Prune tokens within a scale (§4.2)](conditional-computation/README.md#42-selective-attention-and-network-computation) | [Skip late scales in Infinity (§3.2)](sampling-and-decoding/README.md#32-generation-scheduling) | Scale skipping is specific to the reported Infinity configuration. |
| GtR | [Schedule spatial groups (§3.2)](sampling-and-decoding/README.md#32-generation-scheduling) | [Allocate inner sampling updates (§4.3)](conditional-computation/README.md#43-guidance-and-conditional-sampling-reduction) | A fixed number of outer stages can entail different sampling costs. |
| HACK++ | [Budget cached keys and values by head (§4.1)](conditional-computation/README.md#41-feature-reuse-and-kv-cache-management) | [Limit current-scale attention (§4.2)](conditional-computation/README.md#42-selective-attention-and-network-computation) | Cache size alone does not determine attention cost. |
| LazyMAR | [Reuse stable token features (§4.1)](conditional-computation/README.md#41-feature-reuse-and-kv-cache-management) | [Reuse guidance differences (§4.3)](conditional-computation/README.md#43-guidance-and-conditional-sampling-reduction) | The latency savings from the two caches overlap. |
| LiteVAR | [Restrict attention windows (§4.2)](conditional-computation/README.md#42-selective-attention-and-network-computation) | [Share attention across guidance branches (§4.3)](conditional-computation/README.md#43-guidance-and-conditional-sampling-reduction)<br>[Use mixed precision (§4.4)](conditional-computation/README.md#44-numerical-precision-and-quantization) | Combined speedups depend on the precision supported by the hardware. |
| MergeVQ | [Merge redundant visual codes (§5.3)](efficient-generators/README.md#53-efficient-visual-representations-and-reconstruction) | [Remove duplicate KV entries in MergeAR (§4.1)](conditional-computation/README.md#41-feature-reuse-and-kv-cache-management) | The cache must retain positional information for merged tokens. |
| SkipVAR | [Skip selected scales (§3.2)](sampling-and-decoding/README.md#32-generation-scheduling) | [Omit selected guidance evaluations (§4.3)](conditional-computation/README.md#43-guidance-and-conditional-sampling-reduction) | The amount of work skipped depends on the sample. |
| Switti | [Condition on the preceding scale (§5.2)](efficient-generators/README.md#52-efficient-generation-structures-and-conditioning) | [Omit guidance in late refinement (§4.3)](conditional-computation/README.md#43-guidance-and-conditional-sampling-reduction) | The guidance change applies to selected scales. |

## License

[CC BY 4.0](../LICENSE.md). Linked papers retain their original licenses.
