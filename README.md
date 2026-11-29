# Cao Dong

大模型推理引擎 / GPU kernel 工程师。

关注大模型推理的性能与正确性：MoE、MLA、DCP、长上下文 KVCache、分布式推理，以及 CUDA / CUTLASS / PTX 级别的 kernel 优化。

## 方向

- **推理引擎**：RTP-LLM、vLLM、SGLang
- **GPU kernel**：CUDA、CUTLASS、PTX、PDL、CUDA Graph + Multistream
- **分布式推理**：EP / TP / CP、All-to-All、MegaMoE

## 写作

技术文章发布在知乎，以 kernel 和推理系统的源码分析、实测数据为主：

- [乱谈 kernel 之 large EP is not all you need](https://zhuanlan.zhihu.com/p/2101054133134537189)：EP 规模与 MegaMoE
- [乱谈 kernel 之 MegaTopk：一个 DSA DCP 场景的分布式 topk](https://zhuanlan.zhihu.com/p/2100688853468291655)
- [乱谈推理之在 RTP-LLM 中为 K3 MLA 实现 DCP 及通算融合](https://zhuanlan.zhihu.com/p/2091626447597261642)
- [乱谈 kernel 之 mega 向左，pdl 向右](https://zhuanlan.zhihu.com/p/2071311590117396655)：megakernel vs CUDA Graph + Multistream + PDL
- [vLLM persistent_topk 的三个破绽](https://zhuanlan.zhihu.com/p/2067258611198432541)
- [PDL 遇上 `__ldg()`：Bug 还是 Feature？](https://zhuanlan.zhihu.com/p/2067263583239533156)

更多见 [知乎主页](https://www.zhihu.com/people/shi-nian-zhi-yue-20)。

目前主要工作在大模型推理与 GPU kernel，大部分代码在内部仓库，公开内容以上面的文章为主。