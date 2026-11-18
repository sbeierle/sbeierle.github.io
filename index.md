# Stefan Beierle

**Systems Architect | AI Inference Failure Forensics & Mechanistic Interpretability**

Independent systems architect and researcher focusing on sovereign runtime resilience, bare-metal accelerator telemetry (`CUDA` / `ROCm`), and mechanistic interpretability. My work bridges the abstraction boundaries between Python serving schedulers and low-level GPU kernels (`C++` / `Triton` / `CuTeDSL` / `ASM`).

---

### 🔬 Primary Work & Public Audits

- **[Inference Fail-Lab (`sbeierle/inference-fail-lab`)](https://github.com/sbeierle/inference-fail-lab)**  
  Cross-layer root-cause audits, bare-metal verification matrices, and standalone kernel reproducers for **vLLM**, **SGLang**, and **FlashInfer** across NVIDIA Blackwell (`GB10` / `GB300 NVL`, `SM103`/`SM121`) and AMD CDNA/RDNA (`gfx90a`, `gfx950`/MI355X, `gfx1100`, `gfx1201`).
- **[Mechanistic Interpretability & Latent Control (`BlackSky-Havarie` / `mistral-downproj-rlhf-patch`)](https://github.com/sbeierle/mistral-downproj-rlhf-patch)**  
  Neural weight patching (`down_proj`, `lm_head`), activation steering, and deterministic runtime safety verification.
- **[Kolibri-1 Enterprise Evaluation (`kolibri1-praxistest`)](https://github.com/sbeierle/kolibri1-praxistest)**  
  Empirical evaluation of Aleph Alpha Kolibri-1 (78B MoE) on NVIDIA H200: throughput, prompt injection resilience, and regulatory compliance.

---

### 🛠️ Technical Scope

- **Serving & Kernel Stacks:** vLLM, SGLang, FlashInfer, Triton, CuTeDSL, PyTorch, llama.cpp
- **Hardware & Fabrics:** NVIDIA Blackwell / Hopper (`CUDA`, `MNNVL`, `CUDA Graphs`), AMD Instinct & Radeon (`ROCm`, `CDNA`, `RDNA`)
- **Focus:** Scheduler-to-kernel contract violations, memory lifecycle & module eviction bugs, register-spill & split-reduction forensics

---

### 🌐 Profiles & Verification

- **GitHub:** [github.com/sbeierle](https://github.com/sbeierle)
- **ORCID:** [0009-0005-8512-3839](https://orcid.org/0009-0005-8512-3839)
- **LinkedIn:** [linkedin.com/in/stefan-beierle](https://www.linkedin.com/in/stefan-beierle/)
- **X:** [@stefanab77](https://x.com/stefanab77)
- **Locations:** Karlsruhe, Germany | Makkah, Saudi Arabia

---

# ستيفان بيرله

**مهندس معماري للأنظمة | تحليل أعطال بيئات الاستدلال والتفسير الميكانيكي للذكاء الاصطناعي**

مهندس وباحث مستقل يركز على موثوقية البنى التحتية لتشغيل نماذج اللغة الكبيرة محلياً (Bare-Metal)، وتحليل التفاعلات بين طبقات الجدولة وأنوية المعالجات الرسومية (`CUDA` / `ROCm`)، بالإضافة إلى التفسير الميكانيكي وتوجيه التنشيط العصبي.

- **مختبر تحليل أعطال الاستدلال:** [github.com/sbeierle/inference-fail-lab](https://github.com/sbeierle/inference-fail-lab) — دراسات تشخيصية معمقة لمحركات `vLLM` و `SGLang` و `FlashInfer` على معماريات NVIDIA Blackwell و AMD MI355X.
- **الهوية البحثية (ORCID):** [0009-0005-8512-3839](https://orcid.org/0009-0005-8512-3839)
