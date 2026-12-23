# Why study AR image generation efficiency separately?

**To the best of our knowledge, this is the first systematic survey devoted specifically to inference efficiency in autoregressive (AR) image generation across different generation paradigms.**

The same image can be generated one token at a time, one scale at a time or by filling in masked positions. Each choice changes which predictions can run in parallel and which computations the generator can reuse. These differences explain why an acceleration strategy can work well for one generator yet offer little benefit for another. We examine when computational savings translate into faster generation of a complete image at comparable quality.

| Survey | Central research question | Coverage of AR image generation acceleration |
| --- | --- | --- |
| [Xiong et al. · TMLR 2025](https://arxiv.org/abs/2411.05902) | How do autoregressive models generate visual content? | Efficiency is one aspect of visual AR modeling. The review organizes models by how they represent and predict visual content, so acceleration strategies across model families receive less systematic attention. |
| [Shi et al. · Preprint 2026](https://github.com/Shi-qingyu/Awesome-Visual-Tokenizer) | How can images and videos be represented as tokens? | Visual tokenization defines what an AR generator learns to predict. The review focuses on how tokenizers encode and reconstruct visual content. Accelerating the downstream AR generator is a separate research question. |
| [Ma et al. · TPAMI 2025](https://doi.org/10.1109/TPAMI.2025.3569700) | How can diffusion models be made more efficient throughout their life cycle? | The review covers the design, training and deployment of diffusion models. Its analysis of iterative denoising does not address how to accelerate successive AR predictions. |
| [Shen et al. · TMLR 2025](https://arxiv.org/abs/2502.06805) | How can algorithms and systems accelerate diffusion models? | The review examines how to execute diffusion workloads efficiently. The dependencies between successive groups of visual tokens in AR generation fall outside that framework. |
| [Xia et al. · Findings of ACL 2024](https://aclanthology.org/2024.findings-acl.456/) | How can speculative decoding accelerate language models? | The review examines one family of decoding methods for text generation. Its scope leaves open how visual representations and image generation schedules affect acceleration. |
| [Hu et al. · Findings of EMNLP 2025](https://aclanthology.org/2025.findings-emnlp.716/) | How do generation and refinement work across modalities? | The review includes speculative image generation as an instance of a broader strategy. Its organizing question concerns how to refine proposals across tasks, leaving other sources of AR inference cost outside the main comparison. |
| **This survey** | How can we accelerate AR image generation at comparable image quality? | Inference efficiency is the central question across token-wise, scale-wise and masked generation. We bring faster decoding and reduced conditional computation in existing models together with efficient generator design. We assess when each approach improves end-to-end efficiency and at what cost to image quality. |

## Selection criteria

The catalog covers inference work and memory use in autoregressive image generation. Representation and decoder designs qualify when the original study connects them to generation cost. Learned replacements qualify when evaluated against AR inference. Training efficiency or reconstruction quality alone is insufficient.

The survey paired autoregressive image generation terms with topics such as speculative decoding, KV caching and token compression, then followed citations. The collection was last updated on 18 December 2026. Related surveys are listed separately from the 151 method papers.

[Compare the 151 studies](methods.md)

## License

[CC BY 4.0](https://github.com/statusrank/awesome-ar-image-generation-acceleration/blob/main/LICENSE.md). Linked papers retain their original licenses.
