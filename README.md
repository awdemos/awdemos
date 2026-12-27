# Andrew White

<!-- product-intro-video -->
<a href="https://github.com/awdemos/awdemos/releases/download/intro-video/awdemos-awdemos-intro.mp4?v=3"><img src="https://github.com/awdemos/awdemos/releases/download/intro-video/awdemos-awdemos-preview.gif?v=3" alt="Andrew White intro video preview (click for full video with sound)" width="100%"></a>

<p align="center"><a href="https://github.com/awdemos/awdemos/releases/download/intro-video/awdemos-awdemos-intro.mp4?v=3">Watch or download the intro video with sound (MP4)</a> | <a href="https://github.com/awdemos/awdemos/releases/download/intro-video/awdemos-awdemos-poster.jpg?v=3">Poster image</a></p>
<!-- /product-intro-video -->


Personal portfolio repository for Andrew White, an AI infrastructure and DevOps engineer. It collects demos, reference architectures, documentation, certificates, and links to open source projects rather than shipping a single installable tool.

**[Discuss a project](https://vibecodingagency.com/strategy-call/)** · **[Consulting services](https://vibecodingagency.com/)** · **[Email](mailto:contact@vibecodingagency.com)**

## What is in this repository

Most of the top level is Markdown. The directories hold the rest:

| Path | Contents |
|---|---|
| [`demos/`](demos/) | Runnable and reference demos, including [`demos/dagger-go-ci/`](demos/dagger-go-ci/) (Go continuous integration with Dagger) and [`demos/kubernetes/`](demos/kubernetes/) (Kubernetes deployments across clouds and languages). Many demo directories include their own README with setup steps. |
| [`docs/`](docs/) | Written material, including project write-ups such as [oxidatedBSD](docs/projects/oxidatedbsd.md). |
| [`sre/`](sre/) | Site reliability engineering notes. |
| [`skills/`](skills/) | Skill and capability notes. |
| [`dotfiles/`](dotfiles/) | Shell and tool configuration. |
| [`security/`](security/) | Security notes and supply chain material. |
| [`certs/`](certs/) | Certificates and course completions as PDFs and images. |

Nothing at the repository root is installed or run as a whole. To run something, open the README inside that demo directory, for example [`demos/dagger-go-ci/README.md`](demos/dagger-go-ci/README.md), [`demos/eks-pulumi-go-demo/README.md`](demos/eks-pulumi-go-demo/README.md), or [`demos/cdebug/README.md`](demos/cdebug/README.md).

Other documents at the root worth knowing about:

- [PROJECTS.md](PROJECTS.md): index of demos and reference architectures.
- [Resume.md](Resume.md): roles, dates, and certifications.
- [ADVERSARIAL_REVIEW.md](ADVERSARIAL_REVIEW.md): the evidence-backed review standard applied to this repository.
- [BENCHMARKS.md](BENCHMARKS.md), [COMPARISONS.md](COMPARISONS.md), [SCREENSHOTS.md](SCREENSHOTS.md), [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md), [History.md](History.md), [Research.md](Research.md).

## How I can help

- **AI platform architecture:** design and operate platforms for deploying AI systems, from early technical decisions through production.
- **Inference and model routing:** private inference stacks, model gateways, routing policies, and evaluation loops that trade off quality, latency, cost, and control.
- **GPU and Linux systems:** graphics processing unit (GPU) configuration, CUDA environments, Linux performance, storage, networking, and difficult system behavior.
- **Production reliability:** observability, reproducibility, security boundaries, and operational readiness.

## My books on Leanpub

I write practical technical books for engineers building and running real systems. All are DRM-free (PDF and EPUB) with free samples on Leanpub, priced at $19 minimum ($29 suggested). Read launch posts and chapter highlights on [Andrew White Books](https://awdemos.github.io/books/).

| Book | What it covers | Links |
|---|---|---|
| **[Managing Linux NVIDIA Drivers](https://leanpub.com/managing-linux-nvidia-drivers)** | 25 chapters on kernel modules, DKMS/akmods, Secure Boot MOK, Wayland and HDMI/DRM debugging, power management, open-source GPU doctor tools, CUDA, and OOM-safe AI inference. | [Leanpub](https://leanpub.com/managing-linux-nvidia-drivers) · [Highlights](https://awdemos.github.io/books/posts/managing-linux-nvidia-drivers.html) |
| **[CUDA Rust in Practice](https://leanpub.com/cuda-rust-in-practice)** | 32 chapters plus 7 appendices on writing GPU kernels in Rust with `cuda-oxide` and `cuTile-rs`: ownership, SIMT, tensor cores, GEMM, and fused attention. | [Leanpub](https://leanpub.com/cuda-rust-in-practice) · [Highlights](https://awdemos.github.io/books/posts/cuda-rust-in-practice.html) |
| **[vLLM in Production](https://leanpub.com/vllm-in-production)** | 25 chapters on running vLLM in production: the V1 scheduler, PagedAttention and KV cache, quantization, parallelism, and disaggregated serving. | [Leanpub](https://leanpub.com/vllm-in-production) · [Highlights](https://awdemos.github.io/books/posts/vllm-in-production.html) |
| **[Booting the Unreachable](https://leanpub.com/booting-the-unreachable)** | 23 chapters on unlocking encrypted Fedora and RHEL servers remotely: Clevis/Tang, TPM2, FIDO2, WireGuard in initramfs, kexec, and layered recovery. | [Leanpub](https://leanpub.com/booting-the-unreachable) · [Highlights](https://awdemos.github.io/books/posts/booting-the-unreachable.html) |
| **[The Plan 9 and 9front Book](https://leanpub.com/the-plan-9-and-9front-book)** | 25 chapters on using and programming Plan 9 and 9front: namespaces, 9P, Rio, Acme, `rc`, C, `mk`, `libthread`, and native applications. | [Leanpub](https://leanpub.com/the-plan-9-and-9front-book) · [Highlights](https://awdemos.github.io/books/posts/the-plan-9-and-9front-book.html) |

## Projects and standards

| Project | What it is |
|---|---|
| [**Vibe Coding Agency**](https://vibecodingagency.com/) | AI infrastructure consulting and product engineering. |
| [**score-centering**](https://scorecentering.com/) | Rust library for differentiable per-token score centering in reinforcement learning trainers (GRPO, PPO, and REINFORCE), with a managed observability service. |
| [**Adversarial Review**](https://adversarial-review.com/) | An open standard for evidence-backed, severity-rated code review. |
| [**Loops and Graphs**](https://loopsandgraphs.dev/) | A control framework for AI coding agents built around deterministic checks and planned graphs. |
| [**RegicideOS**](https://regicideos.com/) | An AI-native Linux distribution built on Gentoo, Btrfs (a copy-on-write Linux file system), and the COSMIC desktop, with GPU and machine learning tooling integrated into the system. |
| [**RegicideOSArch / Asterinas harness**](https://github.com/awdemos/RegicideOSArch/tree/main/build-system/asterinas) | Experimental build, boot, and test harness for the [Asterinas](https://github.com/asterinas/asterinas) kernel with an Arch-based image. |
| [**Compactation**](https://compactation.dev/) | An open standard for agent context management: capture, projection, verification, and rehydration. |
| [**Neuron Engineering**](https://neuronengineering.dev/) | Research and engineering for inference-time model steering and neuron interventions. |
| [**Merlin**](https://github.com/awdemos/merlin) | Multi-provider large language model (LLM) routing in Rust, with semantic routing, policy controls, cost and latency awareness, and observability. |
| [**gpt2.s**](https://github.com/awdemos/gpt2.s) | GPT-2 small in handwritten AArch64 assembly (64-bit ARM) with raw syscalls, output checked against PyTorch. |
| [**needle-rs**](https://github.com/awdemos/needle-rs) | Pure Rust runtime for on-device tool calling: quantized model loading, incremental inference, and grammar-constrained decoding. |
| [**MAS-Steer**](https://github.com/awdemos/mas-steer) | Rust multi-agent search for activation-steering interventions, measuring the damage each one does to model behavior. |
| [**tiny-lm-rs**](https://github.com/awdemos/tiny-lm-rs) | Rust and WebAssembly GPT that trains in the browser using handwritten backpropagation checked with finite differences. |
| [**oxidatedBSD**](docs/projects/oxidatedbsd.md) | Unpublished `no_std` (no Rust standard library) amd64 operating system with an interactive shell, disk-loaded programs, per-process address spaces, and preemptible syscalls. |

More experiments and reference architectures are in the [project index](PROJECTS.md).

## Background

I am an AI Factory Lead at a Fortune 500 company, working with NVIDIA on infrastructure designed to ship reliably and quickly. Before that I was lead AI infrastructure engineer at the Helix Center for Applied AI, worked on symbolic AI at Cycorp under Dr. Doug Lenat, built Top 500 high performance computing (HPC) systems, and spent time at OpenDNS and the Wikimedia Foundation.

Roles, dates, and certifications are listed in [Resume.md](Resume.md), and the certificates themselves are in [`certs/`](certs/).

## For recruiters and hiring managers

- [Resume.md](Resume.md): roles, dates, and certifications.
- [PROJECTS.md](PROJECTS.md): the full map of demos and reference architectures.
- [Merlin](https://github.com/awdemos/merlin), [gpt2.s](https://github.com/awdemos/gpt2.s), and [vocab_surgery](demos/llm/vocab_surgery/): three places to start reading code.
- [ADVERSARIAL_REVIEW.md](ADVERSARIAL_REVIEW.md): the review standard used here.

## How I work

I prefer small, composable tools, clear interfaces, useful tests, and documentation that explains decisions. For AI systems that means models you can evaluate, data you can control, and infrastructure your team can read and maintain.

## Open source

Many experiments here are public, including rough drafts and research implementations. Open an issue or share an idea. To contribute, start with [CONTRIBUTING.md](CONTRIBUTING.md).

## Translations

This README is also available in [Welsh](README_cy.md), [German](README_de.md), [Greek](README_el.md), [Spanish](README_es.md), [French](README_fr.md), [Hindi](README_hi.md), [Japanese](README_ja.md), [Latin](README_la.md), [Portuguese](README_pt.md), [Russian](README_ru.md), [Swedish](README_sv.md), [Urdu](README_ur.md), and [Chinese](README_zh.md).

## License

See [LICENSE](LICENSE) for terms.

## Get in touch

- **Project discussion:** [strategy call](https://vibecodingagency.com/strategy-call/)
- **Consulting:** [Vibe Coding Agency](https://vibecodingagency.com/)
- **Email:** [contact@vibecodingagency.com](mailto:contact@vibecodingagency.com)
- **LinkedIn:** [linkedin.com/in/andrewwhite](https://linkedin.com/in/andrewwhite)
- **X (Twitter):** [@awdemos](https://x.com/awdemos)
- **Books:** [Andrew White Books](https://awdemos.github.io/books/)

---

*Quotidie est ratio plenae laetitiae in miraculo vitae*<br>
*Every day is the reason for complete joy in the miracle of life*

*My favorite song is "Rainbow Connection" by Kermit the Frog from The Muppet Movie.*
