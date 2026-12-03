---
layout: single
title: "vLLM"
permalink: /notes/vllm/
author_profile: true
---

<style>
  .dg { width: 100%; height: auto; display: block; margin: 8px 0 2px; }
  .dg .b  { fill: #eef3fd; stroke: #7a97d4; stroke-width: 1.2; }
  .dg .ba { fill: #fff3e0; stroke: #e0a04a; stroke-width: 1.4; }
  .dg .bg { fill: #e9f6ee; stroke: #59a97c; stroke-width: 1.2; }
  .dg .bb { fill: #f2f2f4; stroke: #b9bcc4; stroke-width: 1; }
  .dg text { fill: #333; font-family: inherit; }
  .dg .ts { fill: #666; }
  .dg .ln { stroke: #7a879d; stroke-width: 1.4; fill: none; }
  .dg .arrp { fill: #7a879d; }
  .dg .cell  { fill: #c9d7f2; stroke: #7a97d4; }
  .dg .cellx { fill: #e3e5ea; stroke: #b9bcc4; }
  .dg .hi    { fill: #f7c8a8; stroke: #d97c2b; }
  html[data-theme="dark"] .dg .b  { fill: #2b3550; stroke: #6f8cc9; }
  html[data-theme="dark"] .dg .ba { fill: #41321b; stroke: #d9a04b; }
  html[data-theme="dark"] .dg .bg { fill: #1f3a2a; stroke: #5cb987; }
  html[data-theme="dark"] .dg .bb { fill: #2c2f36; stroke: #565b66; }
  html[data-theme="dark"] .dg text { fill: #ddd; }
  html[data-theme="dark"] .dg .ts { fill: #999; }
  html[data-theme="dark"] .dg .ln { stroke: #8a97ad; }
  html[data-theme="dark"] .dg .arrp { fill: #8a97ad; }
  html[data-theme="dark"] .dg .cell  { fill: #3b4a75; stroke: #6f8cc9; }
  html[data-theme="dark"] .dg .cellx { fill: #33363d; stroke: #565b66; }
  html[data-theme="dark"] .dg .hi    { fill: #5c3a1e; stroke: #e08b3d; }
  details.prwiki {
    border: 1px solid #ddd; border-radius: 8px; padding: 10px 16px;
    margin: 16px auto; max-width: 800px; background: #fff;
  }
  html[data-theme="dark"] details.prwiki { border-color: #444; background: #26282c; }
.diagram-fig { background:#fff; border:1px solid #ddd; border-radius:8px; padding:12px; margin:10px auto; max-width:860px; }
.diagram-fig img { width:100%; height:auto; display:block; }
html[data-theme="dark"] .diagram-fig { border-color:#444; }
.wk-why { font-size:0.9rem; color:#555; border-left:3px solid #7a97d4; padding:2px 0 2px 10px; margin:8px 0 10px; }
html[data-theme="dark"] .wk-why { color:#aaa; border-left-color:#6f8cc9; }
</style>

<p>
  <a href="/notes/"><span class="i18n-zh">← 返回学习笔记</span><span class="i18n-en">← Back to Study Notes</span></a>
</p>

<div class="i18n-en">
  <p><em>English quick summary: this page is a <strong>weekly tracker of upstream vLLM mechanisms</strong> — each week I read the newly merged PRs, pick the interesting mechanisms, and explain them in Chinese with a structure diagram and PR links. This week (2026-11-02 → 11-09): a fused GDN MTP kernel for DSpark K=8 with idle-SM split-V, standalone-draft prefill reclassified as decode in MRv2, a fix restoring DeepSeek-V4 MTP acceptance under PP2 by sharing the target embedding, and halved per-block CPU cost of async KV loads. (Diagrams are labeled in Chinese.)</em></p>
</div>

<h2 id="追踪说明">
  <span class="i18n-zh">追踪说明</span>
  <span class="i18n-en">How this tracker works</span>
</h2>

<ul>
  <li><span class="i18n-zh"><strong>每周一篇</strong>：覆盖最近 7 天（UTC）合入的 PR，最新的一期放最上面；往期归档在页底。</span></li>
  <li><span class="i18n-zh"><strong>来源</strong>：vllm-project/vllm 的 merged PR，按标题 + 正文人工筛选；每个机制都附 PR 链接，可溯源。</span></li>
  <li><span class="i18n-zh"><strong>筛选标准</strong>：新机制 / 性能机制优先；bugfix 只挑影响面大的；CI / 文档类只在快讯里带一句。</span></li>
  <li><span class="i18n-zh"><strong>图</strong>：每个机制配一张结构图（SVG，适配深色模式）；图与文中的数字均来自 PR 正文的自测数据，我未亲自复现。</span></li>
</ul>

<h2 id="week-2026-11-09">
  <span class="i18n-zh">本周：2026-11-02 → 11-09</span>
  <span class="i18n-en">This week: 2026-11-02 → 11-09</span>
</h2>

<p>
  <span class="i18n-zh">窗口内合入 604 个 PR。本周<strong>投机解码</strong>照旧是主线：DSpark 的融合内核补到 K=8、独立草稿模型的 prefill 归类修正、以及一条很值得看的 bugfix——<strong>DeepSeek-V4 的 MTP 在 PP2 下接受率从 0.820 崩到 0.030</strong>，原因是草稿没共享目标的输入 embedding。另有一条 KV 块分配的 CPU 成本优化。</span>
<span class="i18n-en">604 PRs merged in the window. <strong>Speculative decoding</strong> stays the main thread: the fused DSpark kernel reaches K=8, the standalone-draft prefill classification is fixed, and one bugfix is well worth a look — <strong>DeepSeek-V4's MTP acceptance under PP2 collapsed from 0.820 to 0.030</strong>, because the drafter did not share the target's input embedding. Plus a CPU-cost cut for KV block allocation.</span></p>

<h3 id="gdn-mtp-k8"><span class="i18n-zh">1 · Fused GDN MTP 内核：DSpark K=8 ＋ 小 batch 的 split-V · </span><span class="i18n-en">1 · Fused GDN MTP kernel: DSpark K=8 + split-V at small batch · </span><a href="https://github.com/vllm-project/vllm/pull/65874">#65874</a></h3>

<p class="wk-why">
  <span class="i18n-zh"><strong>解决什么问题：</strong>DSpark K=8 意味着每请求 9 个 token，超出融合内核「最多 8 token」的上限，每层都静默回退到 Triton delta-rule ＋ gated RMSNorm 的慢路径；小 batch 时 GPU 大量 SM 在旁观。<strong>目的是什么：</strong>内核支持 9 token；小 batch 把每个 value head 拆到多个线程块簇，用空闲 SM 把时延压下来。</span>
<span class="i18n-en"><strong>What problem it solves:</strong> DSpark K=8 means 9 tokens per request, past the fused kernel's 8-token cap, so every layer silently fell back to the slower Triton delta-rule + gated RMSNorm path; at small batch sizes many GPU SMs sit idle. <strong>What it is for:</strong> let the kernel take 9 tokens, and at small batch split each value head across several thread-block clusters so idle SMs bring the latency down.</span></p>

<p>
  <span class="i18n-zh">两处改动：① 内核支持 9 token，K=8 不再回退；② <strong>split-V</strong>——batch 小的时候把每个 value head 拆到 2 或 4 个线程块簇并行算（SM90+）。实测（Qwen3.6-35B-A3B ＋ DSpark K=8，PR 自测未复现）：单请求吞吐 <strong>＋18%</strong>（B300）/ ＋13%（H100）；融合内核 c1 22.3 → 10.2µs（B300）；≥8 并发时改用不拆簇路径，仍有 6~9%（B300）；K=7 顺带提速 8%；MTP3 不回退；GSM8K 与接受长度不变。</span>
<span class="i18n-en">Two changes: (1) the kernel takes 9 tokens, so K=8 no longer falls back; (2) <strong>split-V</strong> — at small batch sizes each value head is split over a cluster of 2 or 4 thread blocks (SM90+). Measured (Qwen3.6-35B-A3B + DSpark K=8, PR-reported, not reproduced): single-request throughput <strong>+18%</strong> on B300 / +13% on H100; the fused kernel at c1 goes 22.3 → 10.2µs on B300; from 8 concurrent requests on, where it does not split, gains are 6–9% on B300; K=7 also gets 8% faster; MTP3 does not regress; GSM8K and acceptance length are unchanged.</span></p>

<div class="diagram-fig">
  <img src="/files/diagrams/export/vllm-10-d.svg" alt="Fused GDN MTP 内核：K=8 支持与 split-V 小 batch 优化">
</div>

<h3 id="draft-prefill-as-decode"><span class="i18n-zh">2 · 草稿 prefill 归类差一位：K＋2 的批被判成 prefill · </span><span class="i18n-en">2 · Draft prefill off by one: the K+2 batch was classified as prefill · </span><a href="https://github.com/vllm-project/vllm/pull/65804">#65804</a></h3>

<p class="wk-why">
  <span class="i18n-zh"><strong>解决什么问题：</strong>独立草稿模型（<code>method: "draft_model"</code>）的草稿 prefill 每请求 K＋2 个 token、批形状均匀，但 <code>max_decode_query_len()</code> 旧值是 1＋K——差一位，这个批被判成 prefill，FULL graph 捕的是 prefill 注意力路径：UNIFORM_BATCH 后端只保证 decode 批的图安全（GB200 上 FlashInfer TRTLLM 直接崩），decode 形状的批跑 prefill kernel 也浪费。<strong>目的是什么：</strong>把「多出来的槽位」计入 decode 阈值，让草稿批按 decode 走。</span>
<span class="i18n-en"><strong>What problem it solves:</strong> the standalone draft model's (<code>method: "draft_model"</code>) draft prefill carries K+2 tokens per request in a uniform batch, but the old <code>max_decode_query_len()</code> returned 1+K — one short — so the batch was classified as prefill and the FULL graph captured the prefill attention path: UNIFORM_BATCH backends only promise graph safety for decode batches (FlashInfer TRTLLM crashed on GB200), and a decode-shaped batch running the prefill kernel is also wasteful. <strong>What it is for:</strong> count the extra drafting slots in the decode threshold so draft batches take the decode path.</span></p>

<p>
  <span class="i18n-zh">修法很克制：MRv2 上 <code>max_decode_query_len()</code> 加上 <code>max_num_new_slots_for_drafting</code>——这个量调度器本来就在输入预算里预留过，独立草稿模型为 1、其余 V2 方法为 0；阈值、varlen 图边界等所有读者读同一函数，自然保持一致；V1 的 parallel-drafting 分支改成 <code>elif</code>，两处修正不会叠加。实测（GB200 · Qwen3-8B ＋ 0.6B 草稿 · k=3，nsys，PR 自测未复现）：TRTLLM prefill 内核 4,172 次 / 754.9ms → <strong>448 次 / 133.7ms</strong>；attention GPU 总时长 <strong>−25%</strong>；GSM8K 不变。副作用是良性的：目标模型的 K＋2 token 尾巴 prompt 也改走 decode kernel。</span>
<span class="i18n-en">The fix is restrained: on MRv2, <code>max_decode_query_len()</code> adds <code>max_num_new_slots_for_drafting</code> — a quantity the scheduler already reserves in its input budget; 1 for the standalone draft model, 0 for every other V2 method. Thresholds, varlen graph bounds and every other reader use the same function, so they stay consistent; the V1 parallel-drafting branch becomes an <code>elif</code>, so the two adjustments never stack. Measured (GB200 · Qwen3-8B + 0.6B draft · k=3, nsys, PR-reported, not reproduced): TRTLLM prefill kernel launches 4,172 / 754.9ms → <strong>448 / 133.7ms</strong>; total attention GPU time <strong>−25%</strong>; GSM8K unchanged. A benign side effect: target prompt tails of exactly K+2 tokens also switch to the decode kernel.</span></p>

<div class="diagram-fig">
  <img src="/files/diagrams/export/vllm-11-d.svg" alt="草稿 prefill 归类修复：max_decode_query_len 补上 drafting 槽位后 K+2 批按 decode 走">
</div>

<h3 id="dsv4-mtp-pp-embedding"><span class="i18n-zh">3 · PP2 下 DeepSeek-V4 MTP 接受率 0.820 → 0.030 的修复 · </span><span class="i18n-en">3 · Fixing DeepSeek-V4 MTP acceptance under PP2: 0.820 → 0.030 · </span><a href="https://github.com/vllm-project/vllm/pull/65816">#65816</a></h3>

<p class="wk-why">
  <span class="i18n-zh"><strong>解决什么问题：</strong>DeepSeek-V4 的 MTP 在 PP2 下草稿接受率从 0.820 崩到 <strong>0.030</strong>（草稿几乎全被拒）——draft 带的是自己的输入 embedding，与目标不同源。<strong>目的是什么：</strong>复用既有的 embedding 共享机制（#58648），让 drafter 共享目标的输入 embedding。</span>
<span class="i18n-en"><strong>What problem it solves:</strong> under PP2, DeepSeek-V4's MTP draft acceptance collapsed from 0.820 to <strong>0.030</strong> (almost every draft rejected) — the drafter carried its own input embedding, out of step with the target. <strong>What it is for:</strong> reuse the existing embedding-sharing mechanism (#58648) so the drafter shares the target's input embedding.</span></p>

<p>
  <span class="i18n-zh">修复后 PP2 接受率回到 <strong>0.820</strong>，追平 PP1 基线；GSM8K 0.949 vs main 的 0.948（不变）。配置：DeepSeek-V4-Flash，B300，TP2＋EP＋MegaMoE，MRv2，MTP k=2。<strong>一句话：PP ＋ 投机解码的组合里，草稿器输入的一致性是接受率的生命线——embedding 不同源，草稿分布就整体漂移。</strong>这与本站「PP 流水线交错执行」页讨论的 PP ＋ 投机解码机制（decode_stagger、采样 token 回传）是同一主题的两面。</span>
<span class="i18n-en">After the fix PP2 acceptance returns to <strong>0.820</strong>, matching the PP1 baseline; GSM8K 0.949 vs 0.948 on main (unchanged). Setup: DeepSeek-V4-Flash, B300, TP2 + EP + MegaMoE, MRv2, MTP k=2. <strong>In one sentence: in PP + speculative decoding, the consistency of the drafter's inputs is the lifeline of acceptance — embeddings from a different source shift the whole draft distribution.</strong> This is the same subject as the PP + speculative-decoding mechanics (decode_stagger, sampled-token return) on this site's PP pipeline page, seen from the other side.</span></p>

<div class="diagram-fig">
  <img src="/files/diagrams/export/vllm-12-d.svg" alt="PP2 下 MTP 接受率修复：草稿共享目标 embedding，0.030 恢复到 0.820">
</div>

<h3 id="kv-alloc-cpu"><span class="i18n-zh">4 · KV 块分配的每块 CPU 成本砍半 · </span><span class="i18n-en">4 · Halving the per-block CPU cost of KV block allocation · </span><a href="https://github.com/vllm-project/vllm/pull/65831">#65831</a></h3>

<p class="wk-why">
  <span class="i18n-zh"><strong>解决什么问题：</strong>async KV load 从开始、转入 running 到完成，每块的 Python 工作随 prompt 长度线性上涨；DP decode 实例上一个 rank 的慢 <code>schedule()</code> 会拖住每步 all-reduce。<strong>目的是什么：</strong>把这三个阶段的每块成本砍半，让调度器主线程轻下来。</span>
<span class="i18n-en"><strong>What problem it solves:</strong> from start, through promotion to running, to finish, an async KV load's per-block Python work grows linearly with prompt length; on a DP decode instance one rank's slow <code>schedule()</code> holds up the per-step all-reduce. <strong>What it is for:</strong> halve the per-block cost of these three phases and lighten the scheduler's main thread.</span></p>

<p>
  <span class="i18n-zh">实测（GB200 主机 · 140K token 请求 · NIXL connector，PR 自测未复现）：Start ＋ Promote ＋ Finish 合计 <strong>2.66 → 1.34ms（−50%）</strong>（DSv4.1 布局）；block size 16 单组布局 10.55 → 5.79ms（−45%）；驱逐缓存块的 Start 也降 17–27%。实现只有 ＋51/−49 行、删两个属性、行为不变；这些路径所有请求共享，非 P/D 流量同样受益。作者自己标注了边界：<strong>尚未证明端到端收益</strong>（只有调度器侧数字，没有真实 P/D serving 实测）。</span>
<span class="i18n-en">Measured (GB200 host · 140K-token request · NIXL connector, PR-reported, not reproduced): Start + Promote + Finish total <strong>2.66 → 1.34ms (−50%)</strong> on the DSv4.1 layout; a single-group block-size-16 layout goes 10.55 → 5.79ms (−45%); Start with cached-block eviction also drops 17–27%. The change is +51/−49 lines, removes two properties, and is behavior-neutral; these paths are shared by all requests, so non-P/D traffic benefits too. The author marks the boundary honestly: <strong>no end-to-end gain shown yet</strong> (scheduler-side numbers only, no real P/D serving run).</span></p>

<div class="diagram-fig">
  <img src="/files/diagrams/export/vllm-13-d.svg" alt="KV 块分配三阶段 CPU 成本：Start / Promote / Finish 合计减半">
</div>

<h3 id="quick-hits-w3">
  <span class="i18n-zh">快讯</span>
  <span class="i18n-en">Quick hits</span>
</h3>

<ul>
  <li><span class="i18n-zh"><strong>投机解码竞态</strong>：<a href="https://github.com/vllm-project/vllm/pull/66048">#66048</a> — 重采样 token 插入的竞态修复。</span><span class="i18n-en"><strong>Spec-decode race</strong>: <a href="https://github.com/vllm-project/vllm/pull/66048">#66048</a> — fixes the race when inserting resampled tokens.</span></li>
  <li><span class="i18n-zh"><strong>MTP 配置</strong>：<a href="https://github.com/vllm-project/vllm/pull/66000">#66000</a> — MTP draft 配置跳过 VllmConfig 重校验；<a href="https://github.com/vllm-project/vllm/pull/66165">#66165</a> — level-2 sleep 丢弃草稿权重时告警。</span><span class="i18n-en"><strong>MTP config</strong>: <a href="https://github.com/vllm-project/vllm/pull/66000">#66000</a> — the MTP draft config skips VllmConfig re-validation; <a href="https://github.com/vllm-project/vllm/pull/66165">#66165</a> — warn when level-2 sleep discards draft weights.</span></li>
  <li><span class="i18n-zh"><strong>新模型</strong>：<a href="https://github.com/vllm-project/vllm/pull/66030">#66030</a> — Kimi K3.1 模型文件 ＋ NVIDIA 专用 decode（5 拆分第 1 个）。</span><span class="i18n-en"><strong>New model</strong>: <a href="https://github.com/vllm-project/vllm/pull/66030">#66030</a> — Kimi K3.1 model files + NVIDIA-specialized decode (split 1 of 5).</span></li>
  <li><span class="i18n-zh"><strong>内核</strong>：<a href="https://github.com/vllm-project/vllm/pull/65746">#65746</a> — GLM5.3：fp8 MoE TMA 扩到 SM100，内核 1.03–1.60×；<a href="https://github.com/vllm-project/vllm/pull/65883">#65883</a> — MiniMax-M3 稀疏注意力 prefill 元数据构建去掉 device sync。</span><span class="i18n-en"><strong>Kernels</strong>: <a href="https://github.com/vllm-project/vllm/pull/65746">#65746</a> — GLM5.3: fp8 MoE TMA extended to SM100, 1.03–1.60× kernel speedup; <a href="https://github.com/vllm-project/vllm/pull/65883">#65883</a> — MiniMax-M3 drops the device sync when building sparse-attention prefill metadata.</span></li>
  <li><span class="i18n-zh"><strong>依赖</strong>：<a href="https://github.com/vllm-project/vllm/pull/65930">#65930</a> — FlashInfer 升 0.7.3。</span><span class="i18n-en"><strong>Dependency</strong>: <a href="https://github.com/vllm-project/vllm/pull/65930">#65930</a> — FlashInfer upgraded to 0.7.3.</span></li>
</ul>

<h2 id="archive">
  <span class="i18n-zh">往期周报</span>
  <span class="i18n-en">Past weeks</span>
</h2>

<details class="prwiki" markdown="1">
<summary><strong><span class="i18n-zh">第 2 期 · 2026-10-27 → 11-03</span><span class="i18n-en">Issue 2 · 2026-10-27 → 11-03</span></strong>（<span class="i18n-zh">PP 广播修复 · 批分片采样第二季 · DSpark 草头 lm_head 量化 · NIXL 异构 TP KV 重切 —— 点开展开</span><span class="i18n-en">PP broadcast fixes, batch-sharded sampling S2, DSpark lm_head quant, NIXL heterogeneous-TP KV re-shard</span>）</summary>

<h2 id="week-2026-11-03">
  <span class="i18n-zh">本周：2026-10-27 → 11-03</span>
  <span class="i18n-en">This week: 2026-10-27 → 11-03</span>
</h2>

<p>
  <span class="i18n-zh">窗口内合入 533 个 PR。本周<strong>投机解码</strong>持续刷屏：上周的批分片采样出了两集续作（归属重构 ＋ DSpark 起草块分片），PP 的草稿/采样广播补上竞态与同步，草稿 lm_head 也接上了量化；另有一条 PD 分离的 KV 页面跨 TP 重切。这些机制会进 v0.32.0（10-18 发布）之后的下一个 release。</span>
<span class="i18n-en">533 PRs merged in the window. <strong>Speculative decoding</strong> keeps flooding the feed: last week's batch-sharded sampling got two sequels (ownership refactor + DSpark drafting-block sharding), PP's draft/sampled-token broadcast got race and sync fixes, and the draft lm_head gained quantization; plus a cross-TP re-shard of KV pages for P/D disaggregation. These land in the release after v0.32.0 (shipped 10-18).</span></p>

<h3 id="pp-broadcast-fix"><span class="i18n-zh">1 · PP 投机解码广播：竞态、同步与空列三处修复 · </span><span class="i18n-en">1 · PP spec-decode broadcast: fixes for a race, a sync, and empty columns · </span><a href="https://github.com/vllm-project/vllm/pull/64458">#64458</a></h3>

<p class="wk-why">
  <span class="i18n-zh"><strong>解决什么问题：</strong>PP 下草稿/采样 token 的广播跑在多条 CUDA 流上，流序错了会读到被覆写的行——输出悄悄出错；非末级 rank 还有 GPU↔CPU 同步拖节奏、恒定 padding 的空列浪费带宽。<strong>目的是什么：</strong>把流序修正、同步去掉、广播按需定宽，让 PP＋投机解码的广播既正确又省。</span>
<span class="i18n-en"><strong>What problem it solves:</strong> under PP the draft/sampled-token broadcast runs on several CUDA streams; with the wrong stream order a gather reads rows that were already overwritten — silently wrong output — and non-last ranks also paid a GPU↔CPU sync plus constant padding of empty columns. <strong>What it is for:</strong> fix the stream order, remove the sync, and size the broadcast to need, so PP + spec-decode broadcasting is both correct and cheap.</span></p>

<p>
  <span class="i18n-zh">本 PR 修 <code>#50514</code> 引入的 sampled-token / draft 广播：① <strong>竞态修复</strong>——草稿更新时从共享 <code>req_states.draft_tokens</code> buffer 做 gather 原来跑在 broadcast stream 上，主 stream 可能先覆写这些行，gather 挪回 main stream 串行化；② <strong>去掉非末级 rank 的 GPU↔CPU 同步</strong>——原来用 <code>torch.as_tensor</code> 建 boolean mask 过滤收到的草稿，现在挪进 post_update 内核、复用 <code>idx_mapping</code>（-1 ＝ 排除行）；③ <strong>按需广播</strong>——本步没有草稿提案（skip_drafts）就直接跳过草稿广播，并改由「本步是否广播了采样 token」来门控；④ <strong>按需定宽</strong>——采样 token 广播按本步实际宽度开（无草稿 1 列），不再固定 pad 到 <code>num_speculative_tokens+1</code>；⑤ EAGLE3 aux hidden state 的 PP 支持检查挪进 <code>set_eagle3_aux_hidden_state_layers</code>。</span>
<span class="i18n-en">This PR fixes the sampled-token / draft broadcast introduced by <code>#50514</code>: (1) <strong>race fix</strong> — the gather from the shared <code>req_states.draft_tokens</code> buffer ran on the broadcast stream while the main stream could overwrite those rows first; it moves back to the main stream; (2) <strong>no GPU↔CPU sync on non-last ranks</strong> — the boolean-mask filter built with <code>torch.as_tensor</code> moves into the post_update kernel, reusing <code>idx_mapping</code> (−1 = excluded row); (3) <strong>on-demand broadcast</strong> — skip the draft broadcast when no drafts were proposed (skip_drafts), gated on whether sampled tokens were broadcast this step; (4) <strong>size to need</strong> — the sampled-token broadcast is only as wide as the step needs (1 column without drafts) instead of always padding to <code>num_speculative_tokens+1</code>; (5) the EAGLE3 aux-hidden-state PP support check moves into <code>set_eagle3_aux_hidden_state_layers</code>.</span></p>

<div class="diagram-fig">
  <img src="/files/diagrams/export/vllm-05-d.svg" alt="PP 投机解码广播修复前后对照：竞态、GPU-CPU 同步、空列 padding 三处">
</div>

<h3 id="sharded-draft-s2"><span class="i18n-zh">2 · 批分片采样第二季：归属按 batch 位置、DSpark 起草块也分片 · </span><span class="i18n-en">2 · Batch-sharded sampling, season 2: ownership by batch position, and the DSpark drafting block shards too · </span><a href="https://github.com/vllm-project/vllm/pull/64356">#64356</a> ＋ <a href="https://github.com/vllm-project/vllm/pull/63886">#63886</a></h3>

<p class="wk-why">
  <span class="i18n-zh"><strong>解决什么问题：</strong>上周 #63554 的按槽位归属让 rank 负载跟着槽位分配器漂、每 rank 行数每步在变（CUDA graph 捕不了）；DSpark 的 Markov 起草块还全量复制，每 rank 算全词表、采所有请求。<strong>目的是什么：</strong>改成按 batch 位置归属——形状固定、图可捕获——并把起草侧沿同一规则分片。</span>
<span class="i18n-en"><strong>What problem it solves:</strong> last week's #63554 assigned requests by slot, so per-rank load drifted with the slot allocator and each rank's row count changed every step (not CUDA-graph capturable); DSpark's Markov drafting block was still replicated — every rank computed the full vocabulary and sampled every request. <strong>What it is for:</strong> switch ownership to batch position — fixed shapes, graph-capturable — and shard the drafting side by the same rule.</span></p>

<p>
  <span class="i18n-zh"><strong>#64356（归属重构）</strong>：归属从 <code>req_state_idx % tp_size</code> 改为 <strong>batch 位置 i</strong>——rank ＝ <code>i % tp_size</code>、row ＝ <code>i // tp_size</code>，每 rank 至多 ⌈num_reqs/tp⌉ 行、形状只依赖批大小，现有草稿 CUDA graph 直接捕获。缓存与三个映射表（<code>row_mapping / shard_mapping / inverse_row_mapping</code>）收口进新对象 <code>DraftLogitsCache</code>。一个细节：行是每步重排的，被调度器跳过的请求会发现自己的行被覆写——<code>stale_drafts</code>（Triton 内核）把换了主的行标 stale，RejectionSampler 走既有 invalid-drafts 路径<strong>从目标分布重采</strong>，无损，只降那一步的接受率。选入条件不变：speculator 支持、无 draft watermarker、PCP ＝ 1（PCP 下的越界 bug 由 #64151 直接禁用兜住）。</span>
<span class="i18n-en"><strong>#64356 (ownership refactor)</strong>: ownership moves from <code>req_state_idx % tp_size</code> to <strong>batch position i</strong> — rank = <code>i % tp_size</code>, row = <code>i // tp_size</code>; each rank holds at most ⌈num_reqs/tp⌉ rows and shapes depend only on batch size, so the existing draft CUDA graphs capture directly. The cache and its three mappings (<code>row_mapping / shard_mapping / inverse_row_mapping</code>) are collected in a new object, <code>DraftLogitsCache</code>. One detail: rows are reassigned every step, so a request the scheduler skipped can find its row overwritten — <code>stale_drafts</code> (a Triton kernel) marks rows that changed hands, and RejectionSampler takes the existing invalid-drafts path to <strong>resample from the target distribution</strong>; lossless, only that step's acceptance drops. Opt-in conditions are unchanged: speculator support, no draft watermarker, PCP = 1 (the PCP out-of-bounds bug is guarded by disabling it in #64151).</span></p>

<div class="diagram-fig">
  <img src="/files/diagrams/export/vllm-06-d.svg" alt="批分片 draft logits 归属重构：槽位取模改为 batch 位置，TP2 落位示例与 stale 行处理">
</div>

<p>
  <span class="i18n-zh"><strong>#63886（DSpark 起草块分片）</strong>：把 DSpark 的串行 Markov 块沿同一归属规则分片，四步走：① 各 rank 给所有请求算词表分片的基座 draft logits（owner-major 排列，padding 槽读请求 0 的行再丢弃）；② <strong>all-to-all 把分片从词表维重切成 batch 维</strong>——每个 rank 拿到自己请求的全词表 logits；③ Markov 循环只跑自己请求的行；④ all-gather 草稿（自适应验证时含置信度）恢复 batch 顺序。所有形状只依赖 <code>num_reqs</code>，不用第二套 CUDA graph。通信上收敛到<strong>单一 PyNCCL communicator</strong>：验证的 logits 交换也走同一条 TP comm（<code>all_to_all_vocab_shards</code> 取代 <code>all_to_all_logits</code>）——独立 c10d all-to-all 会让 NCCL 多配一套 P2P buffer，GB200 上每 GPU 约 1.1 GiB；PyNCCL 不可用时回退 c10d。</span>
<span class="i18n-en"><strong>#63886 (DSpark drafting block sharding)</strong>: shards DSpark's sequential Markov block by the same ownership rule, in four steps: (1) each rank computes its vocabulary shard of the base draft logits for all requests (owner-major order; padding slots read request 0's rows and are discarded); (2) an <strong>all-to-all re-shards the slices from the vocabulary dimension to the batch dimension</strong> — each rank now holds full-vocabulary logits for its own requests; (3) the Markov loop runs only its own requests' rows; (4) an all-gather of drafts (with confidences under adaptive verification) restores batch order. All shapes depend only on <code>num_reqs</code>, so no second CUDA-graph set is needed. Communication converges on <strong>a single PyNCCL communicator</strong>: verification's logits exchange also goes through the same TP comm (<code>all_to_all_vocab_shards</code> replaces <code>all_to_all_logits</code>) — a separate c10d all-to-all would make NCCL allocate a second set of P2P buffers, about 1.1 GiB per GPU on GB200; it falls back to c10d when PyNCCL is unavailable.</span></p>

<div class="diagram-fig">
  <img src="/files/diagrams/export/vllm-07-d.svg" alt="DSpark Markov 块分片四步：词表分片 → all-to-all 重切 batch 维 → 只算自己的行 → all-gather 恢复顺序">
</div>

<h3 id="dspark-lmhead-quant"><span class="i18n-zh">3 · DSpark 草稿头量化：共享 lm_head 配私有 FP8 副本 · </span><span class="i18n-en">3 · DSpark draft-head quantization: a private FP8 copy of the shared lm_head · </span><a href="https://github.com/vllm-project/vllm/pull/64368">#64368</a></h3>

<p class="wk-why">
  <span class="i18n-zh"><strong>解决什么问题：</strong>共享目标 lm_head 的起草器，每步基座 logits 都要过一遍 BF16 大 GEMM（词表 × hidden），起草时延被它拖住。<strong>目的是什么：</strong>草稿头用 FP8/NVFP4 私有副本算基座 logits，目标验证仍用自己的 BF16 头——起草提速而精度路径不动。</span>
<span class="i18n-en"><strong>What problem it solves:</strong> a drafter sharing the target lm_head pushes its base logits through a large BF16 GEMM (vocab × hidden) every step, and that drags drafting latency. <strong>What it is for:</strong> compute base logits through a private FP8/NVFP4 copy of the draft head while the target still verifies with its own BF16 head — faster drafting, accuracy path untouched.</span></p>

<p>
  <span class="i18n-zh"><code>draft_lm_head_quantization</code>（<a href="https://github.com/vllm-project/vllm/pull/59973">#59973</a>）此前只支持 EAGLE / MTP，本 PR 把 DeepSeek-V4 / V4.1 的 DSpark 起草器接上（对应 sglang#39622 的 vLLM 实现）：<code>--speculative-config '{"method": "dspark", "num_speculative_tokens": 5, "draft_lm_head_quantization": "fp8"}'</code>。实测（MI355X · DeepSeek-V4.1-Flash · AgentX，PR 自测未复现）：draft-head GEMM <strong>348µs → 60µs / 步</strong>；ITL P50 在 TP2 c1 <strong>−4.0%</strong>、TP4 c1 −2.4%，c8 起中性；接受长度与 GSM8K 在噪声内不变——因为验证仍用目标自己的头。实现上没有新机制：EAGLE / DSpark 共享 lm_head 的逻辑抽成 <code>share_target_lm_head</code> 一个 helper，DSpark 经 <code>DSparkSpeculatorConfig.supported_options</code> 接入，默认关闭。</span>
<span class="i18n-en"><code>draft_lm_head_quantization</code> (<a href="https://github.com/vllm-project/vllm/pull/59973">#59973</a>) previously supported only EAGLE / MTP; this PR wires up the DSpark drafters of DeepSeek-V4 / V4.1 (vLLM's counterpart of sglang#39622): <code>--speculative-config '{"method": "dspark", "num_speculative_tokens": 5, "draft_lm_head_quantization": "fp8"}'</code>. Measured (MI355X · DeepSeek-V4.1-Flash · AgentX, PR-reported, not reproduced): draft-head GEMM <strong>348µs → 60µs per step</strong>; ITL P50 <strong>−4.0%</strong> at TP2 c1 and −2.4% at TP4 c1, neutral from c8; acceptance length and GSM8K unchanged within noise — verification still uses the target's own head. No new mechanism under the hood: the lm_head-sharing logic common to EAGLE / DSpark is extracted into one helper, <code>share_target_lm_head</code>, and DSpark opts in through <code>DSparkSpeculatorConfig.supported_options</code>; off by default.</span></p>

<div class="diagram-fig">
  <img src="/files/diagrams/export/vllm-08-d.svg" alt="DSpark 草稿头量化：起草走 FP8 私有副本、验证仍走目标 BF16 头">
</div>

<h3 id="nixl-hetero-tp"><span class="i18n-zh">4 · NIXL 跨异构 TP 搬 NVFP4 KV 页：按 KV 头重切 · </span><span class="i18n-en">4 · NIXL moves NVFP4 KV pages across heterogeneous TP: re-shard by KV head · </span><a href="https://github.com/vllm-project/vllm/pull/64475">#64475</a></h3>

<p class="wk-why">
  <span class="i18n-zh"><strong>解决什么问题：</strong>PD 分离里 prefill 和 decode 常想用不同 TP（P=TP1 省通信、D=TP4 提吞吐），但 KV 页布局沿 TP 切，页面不兼容就传不了——NVFP4 页此前在异构 TP 下一律被拒。<strong>目的是什么：</strong>对「按 KV 头为主序」布局的页，NIXL 传输时按目标 TP 重排头部，异构 TP 的 KV 复用打通。</span>
<span class="i18n-en"><strong>What problem it solves:</strong> in P/D disaggregation, prefill and decode often want different TP (P=TP1 to save communication, D=TP4 for throughput), but KV page layouts are sliced along TP — incompatible pages cannot be transferred, and NVFP4 pages were rejected outright under heterogeneous TP. <strong>What it is for:</strong> for pages laid out KV-head-major, NIXL reorders the heads by the target TP during transfer, opening up KV reuse across heterogeneous TP.</span></p>

<p>
  <span class="i18n-zh">当 attention spec 声明页面按 KV head 布局（<code>AttentionSpec.kv_head_major_slots</code>）时，NIXL 即可在异构 TP 间重切搬运；MiniMax-M3 的 MSA NVFP4 后端已声明该布局，FlashInfer 的 NVFP4 页因为头内字节不连续仍被拒（#61865 行为不变）。GB200 单测通过（nixl_connector / desc_geometry / kv_cache_utils）。该 PR 出自 MiniMax-M3.1-Flash 系列（<a href="https://github.com/vllm-project/vllm/pull/63232">#63232</a>）的独立拆分。</span>
<span class="i18n-en">When the attention spec declares a KV-head-major page layout (<code>AttentionSpec.kv_head_major_slots</code>), NIXL can re-shard and move pages across heterogeneous TP; MiniMax-M3's MSA NVFP4 backend already declares it, while FlashInfer's NVFP4 pages stay rejected because the bytes within a head are not contiguous (#61865 behavior unchanged). Unit tests pass on GB200 (nixl_connector / desc_geometry / kv_cache_utils). The PR is an independent split of the MiniMax-M3.1-Flash series (<a href="https://github.com/vllm-project/vllm/pull/63232">#63232</a>).</span></p>

<div class="diagram-fig">
  <img src="/files/diagrams/export/vllm-09-d.svg" alt="NIXL 跨异构 TP 传输：prefill TP1 的 KV 页按 decode TP4 重排头部">
</div>

<h3 id="quick-hits-w2">
  <span class="i18n-zh">快讯</span>
  <span class="i18n-en">Quick hits</span>
</h3>

<ul>
  <li><span class="i18n-zh"><strong>批分片 ＋ PCP 不兼容</strong>：<a href="https://github.com/vllm-project/vllm/pull/64151">#64151</a> — 批分片 draft logits 在 PCP（prefill 上下文并行）下禁用：PCP 用 req_state_idx 索引、没算分片偏移，先关掉保正确。</span><span class="i18n-en"><strong>Batch sharding × PCP incompatibility</strong>: <a href="https://github.com/vllm-project/vllm/pull/64151">#64151</a> — batch-sharded draft logits are disabled under PCP (prefill context parallelism): PCP indexes by req_state_idx without the shard offset, so it is switched off to stay correct.</span></li>
  <li><span class="i18n-zh"><strong>草稿侧省显存</strong>：<a href="https://github.com/vllm-project/vllm/pull/64612">#64612</a> — GLM5.3：草稿模型切 dlfash FP8 KV cache，每 rank 省 2.85 GB。</span><span class="i18n-en"><strong>Draft-side memory</strong>: <a href="https://github.com/vllm-project/vllm/pull/64612">#64612</a> — GLM5.3: the draft model switches to a dlfash FP8 KV cache, saving 2.85 GB per rank.</span></li>
  <li><span class="i18n-zh"><strong>PP ＋ KV 传输</strong>：<a href="https://github.com/vllm-project/vllm/pull/64733">#64733</a> — MiniMax-M3.1 PP 优化：NIXL 从 PP prefill stage 拉 KV（pull 模式）＋ SM10x 上 Q8KV4 prefill workspace。</span><span class="i18n-en"><strong>PP + KV transfer</strong>: <a href="https://github.com/vllm-project/vllm/pull/64733">#64733</a> — MiniMax-M3.1 PP optimization: NIXL pulls KV from PP prefill stages (pull mode) + a Q8KV4 prefill workspace on SM10x.</span></li>
  <li><span class="i18n-zh"><strong>前缀缓存 ＋ 滑窗</strong>：<a href="https://github.com/vllm-project/vllm/pull/64094">#64094</a> — ROCm DSv4.1 在 gfx950 开 prefix-cache SWA replay（滑窗注意力的前缀缓存重放）。</span><span class="i18n-en"><strong>Prefix cache + sliding window</strong>: <a href="https://github.com/vllm-project/vllm/pull/64094">#64094</a> — ROCm DSv4.1 enables prefix-cache SWA replay on gfx950 (prefix-cache replay for sliding-window attention).</span></li>
  <li><span class="i18n-zh"><strong>TP ＋ MegaMoE</strong>：<a href="https://github.com/vllm-project/vllm/pull/64659">#64659</a> — MiniMax-M3：序列并行 ＋ GEMM-RS（reduce-scatter 融进 GEMM）；<a href="https://github.com/vllm-project/vllm/pull/64852">#64852</a> — fused norm+quant MXFP8（NVIDIA）。</span><span class="i18n-en"><strong>TP + MegaMoE</strong>: <a href="https://github.com/vllm-project/vllm/pull/64659">#64659</a> — MiniMax-M3: sequence parallelism + GEMM-RS (reduce-scatter fused into the GEMM); <a href="https://github.com/vllm-project/vllm/pull/64852">#64852</a> — fused norm+quant MXFP8 (NVIDIA).</span></li>
</ul>

</details>

<details class="prwiki" markdown="1">
<summary><strong><span class="i18n-zh">第 1 期 · 2026-10-20 → 10-27</span><span class="i18n-en">Issue 1 · 2026-10-20 → 10-27</span></strong>（<span class="i18n-zh">AV 预算选择内核化 · 批分片 draft logits · Kimi-K3 KV 均衡 MLA · Fast Start 缓存 key —— 点开展开</span><span class="i18n-en">AV Triton-ization, batch-sharded draft logits, Kimi-K3 KV-balanced MLA, Fast Start cache key</span>）</summary>

<h2 id="week-2026-10-27">
  <span class="i18n-zh">本周：2026-10-20 → 10-27</span>
  <span class="i18n-en">This week: 2026-10-20 → 10-27</span>
</h2>

<p>
  <span class="i18n-zh">窗口内合入 500+ 个 PR（拉取上限 500，实际更多）。本周焦点是<strong>投机解码</strong>：自适应验证的性能与显存各补了一块。版本背景：<a href="https://github.com/vllm-project/vllm/releases/tag/v0.32.0">v0.32.0</a> 已于 10-18 发布，下面这些机制会进下一个 release。</span>
<span class="i18n-en">500+ PRs merged in the window (fetch cap of 500; actually more). This week's focus is <strong>speculative decoding</strong>: adaptive verification got one performance fix and one memory fix. Version context: v0.32.0 shipped on 10-18; the mechanisms below land in the next release.</span></p>

<h3 id="av-triton"><span class="i18n-zh">1 · 自适应验证的「草稿预算选择」内核化 · </span><span class="i18n-en">1 · Kernelizing adaptive verification's draft-budget selection · </span><a href="https://github.com/vllm-project/vllm/pull/63421">#63421</a></h3>

<p class="wk-why">
  <span class="i18n-zh"><strong>解决什么问题：</strong>投机解码每步「草稿多少个」的选择逻辑会在 serving 中途现场编译，卡住进程还拖慢每步调度。<strong>目的是什么：</strong>把这段选择逻辑变成 warmup 时一次性编译的 Triton 内核——运行时不再编译，每步 host 开销大降。</span>
<span class="i18n-en"><strong>What problem it solves:</strong> the per-step decision of how many tokens to draft in speculative decoding compiled on the fly mid-serving, stalling the process and slowing each step's scheduling. <strong>What it is for:</strong> turn that selection logic into a Triton kernel compiled once at warmup — no runtime compilation, much lower host overhead per step.</span></p>

<p>
  <span class="i18n-zh"><strong>自适应验证（Adaptive Verification, AV）</strong>是投机解码里每步<strong>动态决定草稿多少个 token</strong>的机制：预算 k′ 随上一步的接受情况变化，而不是固定草稿深度。问题在于预算选择原来用 <code>torch.compile(dynamic=True)</code> 实现——serving 中途会现场编译 4–5 个 Dynamo 图（每进程卡 1.8–4.7 秒），且每个预算绑定步的 host 开销高达 76–90µs。本 PR 把预算选择换成<strong>单次启动的 Triton 内核</strong>（Triton＝用 Python 写 GPU kernel 的编译工具），warmup（预热）时一次性 JIT（即时编译）：serving 中不再有编译，host 开销 ~15µs（约 6×），GPU 端 85–100µs → 22–30µs。实测 Qwen3-4B + DSpark（一种草稿模型方案）、GSM8K 数据集、并发 16（H200）：4,783 → 6,803 tok/s（每秒生成 token 数；+42%），精度不变。</span>
<span class="i18n-en"><strong>Adaptive Verification (AV)</strong> is the mechanism that <strong>decides per step how many tokens to draft</strong>: the budget k′ changes with the previous step's acceptance instead of using a fixed draft depth. The problem: budget selection was implemented with <code>torch.compile(dynamic=True)</code> — mid-serving it compiled 4–5 Dynamo graphs on the spot (1.8–4.7 s per process) and each budget-bound step cost 76–90µs of host overhead. This PR replaces budget selection with <strong>a single-launch Triton kernel</strong> (Triton = a tool for writing GPU kernels in Python), JIT-compiled once at warmup: no compilation during serving, host overhead ~15µs (about 6× lower), GPU side 85–100µs → 22–30µs. Measured with Qwen3-4B + DSpark (a drafter scheme), GSM8K, concurrency 16 (H200): 4,783 → 6,803 tok/s (+42%), accuracy unchanged.</span></p>

<div class="diagram-fig">
  <img src="/files/diagrams/export/vllm-01-d.svg" alt="自适应验证闭环结构图">
</div>

<h3 id="sharded-draft-logits"><span class="i18n-zh">2 · 批分片采样下，draft logits 缓存也跟着分片 · </span><span class="i18n-en">2 · Under batch-sharded sampling, the draft-logits cache shards too · </span><a href="https://github.com/vllm-project/vllm/pull/63554">#63554</a></h3>

<p class="wk-why">
  <span class="i18n-zh"><strong>解决什么问题：</strong>批分片采样下每个 rank 只服务 1/TP 的请求，draft logits 缓存却仍按全量行数分配，显存大头被白占。<strong>目的是什么：</strong>让各 rank 只为自己拥有的请求分配 draft logits，把省下的显存还给 KV cache。</span>
<span class="i18n-en"><strong>What problem it solves:</strong> under batch-sharded sampling each rank serves only 1/TP of the requests, yet the draft-logits cache was still allocated with the full row count — most of that memory was wasted. <strong>What it is for:</strong> let each rank allocate draft logits only for the requests it owns, returning the saved memory to the KV cache.</span></p>

<p>
  <span class="i18n-zh">vLLM 正在推进<strong>批分片采样（batch-sharded sampling）</strong>：目标模型的 logits 沿请求维分片到各 TP rank，请求按 <code>req_state_idx % tp_size</code> 归属，每个 rank 只对<strong>自己拥有的请求</strong>做采样与投机验证。但草稿模型的 logits 缓存此前仍按全量 <code>max_num_seqs</code> 行在每个 rank 上分配——批分片下每 rank 实际只用到 1/TP，其余全是白占的显存。本 PR 让每个 rank 只为自己要验证的请求分配 draft logits：行数 <code>max_num_seqs → ⌈max_num_seqs/tp⌉</code>，起草仍全量复制（保证 rank 间一致），读写统一走 <code>shard_owner / shard_row</code> 两个 Triton helper（单 TP 时编译退化回原行为）；省出的显存直接还给 KV cache。</span>
<span class="i18n-en">vLLM is rolling out <strong>batch-sharded sampling</strong>: the target's logits are sharded along the request dimension across TP ranks, each request belongs to the rank given by <code>req_state_idx % tp_size</code>, and each rank samples and verifies only <strong>the requests it owns</strong>. But the draft model's logits cache was still allocated on every rank with the full <code>max_num_seqs</code> rows — under sharding each rank actually uses only 1/TP, the rest pure waste. This PR lets each rank allocate draft logits only for the requests it verifies: rows <code>max_num_seqs → ⌈max_num_seqs/tp⌉</code>; drafting stays replicated (so ranks stay consistent), and reads and writes go through two Triton helpers, <code>shard_owner / shard_row</code> (single-TP compilation falls back to the original behavior); the freed memory goes straight back to the KV cache.</span></p>

<div class="diagram-fig">
  <img src="/files/diagrams/export/vllm-02-d.svg" alt="draft logits 分片前后对比图">
</div>

<h3 id="kv-balanced-mla"><span class="i18n-zh">3 · Kimi-K3「按请求长度均衡」的 FP8 MLA decode · </span><span class="i18n-en">3 · Kimi-K3's "balanced by request length" FP8 MLA decode · </span><a href="https://github.com/vllm-project/vllm/pull/63638">#63638</a></h3>

<p class="wk-why">
  <span class="i18n-zh"><strong>解决什么问题：</strong>agent 负载同批请求的上下文长短悬殊，decode attention 负载失衡，整批被最长的请求拖住。<strong>目的是什么：</strong>按每个请求自身的长度比例切分它的 KV，让各 GPU 的 decode 工作量重新均衡。</span>
<span class="i18n-en"><strong>What problem it solves:</strong> in agent workloads the context lengths within one batch differ wildly, so decode-attention load is lopsided and the whole batch is held back by the longest request. <strong>What it is for:</strong> split each request's KV in proportion to its own length so decode work is rebalanced across GPUs.</span></p>

<p>
  <span class="i18n-zh">Agent 类负载的特点是<strong>同一批里请求的上下文长度差异极大</strong>（有的刚开头、有的已经滚了几万 token），decode attention 的负载随之失衡，整批被最长的请求拖住。新后端 <code>--attention-backend KIMI_K3_KV_BALANCED_MLA</code>（Blackwell，opt-in）按<strong>每个请求自身的长度比例</strong>切分它的 KV，让各 GPU 的 decode 工作量重新均衡。实测（GB300，AgentX 长度分布）：decode attention 相对 TOKENSPEED_MLA（min_split_kv=8）1.34–1.59×、相对其默认配置 1.91–2.67×；端到端 DEP16 decode（3P1D）：+7.8% TPS/GPU、p90 交互时延改善 20%。</span>
<span class="i18n-en">Agent-style workloads mix <strong>wildly different context lengths in one batch</strong> (some just started, some already tens of thousands of tokens in), so decode-attention load skews and the longest request drags the batch. The new backend <code>--attention-backend KIMI_K3_KV_BALANCED_MLA</code> (Blackwell, opt-in) splits each request's KV <strong>by its own length ratio</strong>, rebalancing decode work across GPUs. Measured (GB300, AgentX length distribution): decode attention 1.34–1.59× vs TOKENSPEED_MLA (min_split_kv=8) and 1.91–2.67× vs its default config; end-to-end DEP16 decode (3P1D): +7.8% TPS/GPU and 20% better p90 interactive latency.</span></p>

<div class="diagram-fig">
  <img src="/files/diagrams/export/vllm-03-d.svg" alt="KV 均衡切分前后对比图">
</div>

<h3 id="fast-start-cache-key"><span class="i18n-zh">4 · Fast Start：权重缓存 key 补上「内核后端」维度 · </span><span class="i18n-en">4 · Fast Start: the weight-cache key gains a "kernel backend" dimension · </span><a href="https://github.com/vllm-project/vllm/pull/63506">#63506</a></h3>

<p class="wk-why">
  <span class="i18n-zh"><strong>解决什么问题：</strong>权重缓存的 key 没记录内核后端，不同后端的 engine 可能错拿布局不对的预处理权重——输出全错还不报错。<strong>目的是什么：</strong>把后端维度补进缓存 key，不匹配就回退磁盘加载，保证拿到的权重一定是自己后端的布局。</span>
<span class="i18n-en"><strong>What problem it solves:</strong> the weight-cache key did not record the kernel backend, so an engine with a different backend could map preprocessed weights in the wrong layout — every output wrong, with no error. <strong>What it is for:</strong> add the backend dimension to the cache key and fall back to disk loading on a mismatch, so the weights you get always match your own backend's layout.</span></p>

<p>
  <span class="i18n-zh"><strong>Fast Start</strong>（路线图 <a href="https://github.com/vllm-project/vllm/pull/56049">#56049</a>）的思路：由常驻守护进程（daemon）把权重<strong>预处理一次</strong>（<code>process_weights_after_loading</code>：量化、shuffle、repack 成所选内核后端的布局），后续 engine 启动直接走 IPC 共享内存映射，跳过加载与预处理。坑在于：<code>WeightCacheKey</code> 里没有 <code>--moe-backend / --linear-backend</code>——daemon 用 CUTLASS 布局处理好的权重，可能被一个解析成 TRT-LLM 后端的 engine 映射走，<code>/health</code> 照样 200，但<strong>每个输出都是错的</strong>。本 PR 把 <code>moe_backend、linear_backend、linear_backend_per_quant</code> 加进 key（取「配置值」而非「解析值」，保守策略），后端不匹配时先报 key miss，再按默认 <code>fallback=true</code> 回退磁盘加载。</span>
<span class="i18n-en">The idea of <strong>Fast Start</strong> (roadmap <a href="https://github.com/vllm-project/vllm/pull/56049">#56049</a>): a resident daemon <strong>preprocesses the weights once</strong> (<code>process_weights_after_loading</code>: quantize, shuffle, repack into the selected kernel backend's layout); later engine starts map them directly via IPC shared memory, skipping load and preprocessing. The pitfall: <code>WeightCacheKey</code> had no <code>--moe-backend / --linear-backend</code> — weights the daemon processed in CUTLASS layout could be mapped by an engine that resolves to the TRT-LLM backend; <code>/health</code> still returns 200 but <strong>every output is wrong</strong>. This PR adds <code>moe_backend, linear_backend, linear_backend_per_quant</code> to the key (using the configured value rather than the resolved one — conservative), so a backend mismatch first reports a key miss and then falls back to disk loading per the default <code>fallback=true</code>.</span></p>

<div class="diagram-fig">
  <img src="/files/diagrams/export/vllm-04-d.svg" alt="Fast Start 权重缓存结构图">
</div>

<h3 id="quick-hits">
  <span class="i18n-zh">快讯</span>
  <span class="i18n-en">Quick hits</span>
</h3>

<ul>
  <li><span class="i18n-zh"><strong>MRv2（Model Runner V2）<span class="i18n-zh">基建</span></strong>：<a href="https://github.com/vllm-project/vllm/pull/63633">#63633</a> — StagedWriteTensor 按<strong>引用 staging + UVA 直读</strong>：numpy / array.array 零拷贝进 UVA buffer，写内核对 GPU 侧目标也走 UVA，mrope positions 的 stage+apply 从 4–13ms 降到 ~65µs（GB200）。</span><span class="i18n-en"><strong>MRv2 (Model Runner V2) infrastructure</strong>: <a href="https://github.com/vllm-project/vllm/pull/63633">#63633</a> — StagedWriteTensor switches to <strong>reference staging + direct UVA reads</strong>: numpy / array.array go zero-copy into the UVA buffer, and the write kernel also uses UVA for GPU-side targets; stage+apply of mrope positions drops from 4–13ms to ~65µs (GB200).</span></li>
  <li><span class="i18n-zh"><strong>KV Offload P2P 提速失败判定</strong>：<a href="https://github.com/vllm-project/vllm/pull/63781">#63781</a> — 卡死对端的故障判定从 ~40s 压到 ~15s（symmetric-P2P load 30→10s、abort-ack 10→5s、lookup 无进展 30→8s；PD 负载保留 30s 给完整 prefill），失败后本地重算。</span><span class="i18n-en"><strong>KV offload P2P failure detection</strong>: <a href="https://github.com/vllm-project/vllm/pull/63781">#63781</a> — detecting a stuck peer drops from ~40s to ~15s (symmetric-P2P load 30→10s, abort-ack 10→5s, no-progress lookup 30→8s; PD loads keep 30s for a full prefill), followed by local recomputation.</span></li>
  <li><span class="i18n-zh"><strong>Rust 前端对齐周</strong>：<a href="https://github.com/vllm-project/vllm/pull/63313">#63313</a>–<a href="https://github.com/vllm-project/vllm/pull/63318">#63318</a> 等 8+ 个 PR，把 Rust 版 API server 的行为逐项对齐 Python 前端（bad words、logit_bias 校验、LoRA、Mooncake 指标……）。</span><span class="i18n-en"><strong>Rust frontend alignment week</strong>: 8+ PRs such as <a href="https://github.com/vllm-project/vllm/pull/63313">#63313</a>–<a href="https://github.com/vllm-project/vllm/pull/63318">#63318</a> bring the Rust API server's behavior in line with the Python frontend item by item (bad words, logit_bias validation, LoRA, Mooncake metrics, …).</span></li>
  <li><span class="i18n-zh"><strong>退役</strong>：结构化输出后端 <strong>LM Format Enforcer</strong> 被弃用（<a href="https://github.com/vllm-project/vllm/pull/63423">#63423</a>）；实验性的 <strong>vLLM IR</strong> 开始做移除前的清理（<a href="https://github.com/vllm-project/vllm/pull/63371">#63371</a>）。</span><span class="i18n-en"><strong>Retirements</strong>: the structured-output backend <strong>LM Format Enforcer</strong> is deprecated (<a href="https://github.com/vllm-project/vllm/pull/63423">#63423</a>); the experimental <strong>vLLM IR</strong> starts pre-removal cleanup (<a href="https://github.com/vllm-project/vllm/pull/63371">#63371</a>).</span></li>
  <li><span class="i18n-zh"><strong>生态</strong>：NIXL（NVIDIA 的 KV 传输库）升 1.5.1（<a href="https://github.com/vllm-project/vllm/pull/63817">#63817</a>）；DeepGEMM MegaMoE、AgentX 调优 preset（AgentX＝官方部署调优预设体系；preset / recipe＝针对「模型 × 硬件」预先调好的参数组合；Kimi-K3 / DeepSeek-V4.1 / MiniMax-M3 等型号持续更新）。</span><span class="i18n-en"><strong>Ecosystem</strong>: NIXL (NVIDIA's KV transfer library) upgraded to 1.5.1 (<a href="https://github.com/vllm-project/vllm/pull/63817">#63817</a>); DeepGEMM MegaMoE and AgentX tuning presets (AgentX = the official deployment-tuning preset system; a preset / recipe = a pre-tuned parameter set for a "model × hardware" pair; continuously updated for Kimi-K3 / DeepSeek-V4.1 / MiniMax-M3 and others).</span></li>
</ul>

</details>

<details class="prwiki" markdown="1">
<summary><strong><span class="i18n-zh">背景速览</span><span class="i18n-en">Background primer</span></strong>（<span class="i18n-zh">PagedAttention / 连续批处理 / 架构 / 常用参数 / 学习路线 —— 点开查看</span><span class="i18n-en">PagedAttention, continuous batching, architecture, parameters, learning path</span>）</summary>

### 一句话定位

vLLM 由 UC Berkeley 开源，凭借 <strong>PagedAttention</strong> 一战成名，是目前工业界应用最广的开源 LLM 推理引擎之一，主打高吞吐服务（throughput-oriented serving）。

### 核心机制

- <strong>PagedAttention（SOSP 2023）</strong>：把 KV cache 切成固定大小的 block（典型 16 token/块），用「逻辑块 → 物理块」映射表分页管理、按需分配，几乎消灭显存碎片（论文数据：KV 显存浪费从 60–80% 降到 4% 以下）；序列间相同前缀通过 copy-on-write 共享物理块。
- <strong>Continuous batching（连续批处理）</strong>：调度粒度是引擎的每一步（iteration 级）：请求随到随进批、做完立刻退出、空位马上补新请求。思路源自 Orca。
- <strong>Automatic Prefix Caching（APC）</strong>：对每个 KV block 按内容哈希，相同前缀的请求直接复用已算好的 KV（新版本默认开启）。
- <strong>Chunked prefill</strong>：超长 prompt 的 prefill 切成多个 chunk 与 decode 混批，避免一个长请求阻塞其他请求的时延。
- <strong>投机解码</strong>：内置 ngram、draft model、Medusa、EAGLE、DSpark、DFlash 等方案，以及自适应验证（AV）等增强——本页周报持续追踪这块。
- <strong>量化与并行</strong>：FP8/INT8/AWQ/GPTQ/NVFP4/MXFP8 等量化；TP/PP/EP/DP（张量 / 流水线 / 专家 / 数据并行）与 PD（prefill/decode）分离等（以官方文档为准）。

### 架构与源码入口（V1 引擎）

- <code>AsyncLLM</code>：异步 API 层；<code>EngineCore</code>：独立引擎进程，主循环 = schedule → execute → update。
- <code>Scheduler</code>（<code>vllm/v1/core/sched/</code>）：每步决定哪些请求进批、分配/回收哪些 block。
- <code>Executor / Worker / ModelRunner</code>：多进程执行；GPU 侧负责前向、采样与 CUDA Graph 捕获（MRv2 正在重构这一层）。
- <code>vllm/entrypoints/openai/</code>：OpenAI 兼容 API server。

### 上手与常用参数

```bash
pip install vllm
# 启动 OpenAI 兼容服务
vllm serve Qwen/Qwen2.5-7B-Instruct --tensor-parallel-size 2 --max-model-len 32768
# 压测（新版本）：vllm bench serve；旧版本用仓库内 benchmarks/benchmark_serving.py
```

| <span class="i18n-zh">参数</span><span class="i18n-en">Parameter</span> | <span class="i18n-zh">作用</span><span class="i18n-en">Effect</span> |
| --- | --- |
| `--tensor-parallel-size` | 张量并行卡数 |
| `--gpu-memory-utilization` | 显存占用上限（KV cache 预算由此而来） |
| `--max-model-len` / `--max-num-seqs` | 最大上下文 / 最大并发序列 |
| `--enable-prefix-caching` | 前缀缓存（新版本默认开启） |
| `--speculative-config` | 投机解码配置（方法/草稿模型/步长等） |
| `--attention-backend` / `--moe-backend` | 选择 attention / MoE 内核后端（本周 #63638、#63506 都和它有关） |

### 学习路线

1. 精读 PagedAttention 论文（SOSP 2023）。
2. 本地跑通 serve + 压测（<code>vllm bench serve</code>），观察 TTFT / ITL / 吞吐的相互制约。
3. 读 <code>vllm/v1/core/sched/</code> 调度器源码，跟一遍「一个请求的一生」。
4. 对照本页周报，挑一个新机制去源码里找实现——周报里的 PR 号就是入口。

### 论文与资料

- <em>Efficient Memory Management for Large Language Model Serving with PagedAttention</em>（SOSP 2023）
- 官方文档：docs.vllm.ai；release notes（双周节奏）

</details>

<p><em><span class="i18n-zh">追踪窗口 2026-10-20 → 10-27（UTC）；文中数字来自各 PR 正文自测，未亲自复现。引擎迭代快，以官方文档为准。</span></em></p>
