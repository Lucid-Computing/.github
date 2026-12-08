<a href="https://lucidcomputing.ai">
  <img src="https://github.com/Lucid-Computing/.github/raw/main/lucid-media-kit/05-banners/3x1-header/lucid-banner-05-attacked-3000x1000.png" alt="Lucid Computing: attacked, not asserted." width="100%">
</a>

<p>
  <a href="https://lucidcomputing.ai"><img alt="lucidcomputing.ai" src="https://img.shields.io/badge/lucidcomputing.ai-07080C?style=for-the-badge"></a>
  <a href="https://lucidcomputing.substack.com"><img alt="Lucid Labs" src="https://img.shields.io/badge/research-Lucid%20Labs-1B3BFF?style=for-the-badge&labelColor=07080C"></a>
  <a href="https://www.inferenceproofs.ai"><img alt="Inference Proofs" src="https://img.shields.io/badge/benchmark-Inference%20Proofs-1B3BFF?style=for-the-badge&labelColor=07080C"></a>
  <a href="https://lucidcomputing.ai/studio"><img alt="Verifiable Studio" src="https://img.shields.io/badge/cluster-Verifiable%20Studio-1B3BFF?style=for-the-badge&labelColor=07080C"></a>
  <a href="https://lucidcomputing.ai/careers"><img alt="Careers" src="https://img.shields.io/badge/careers-hiring-1B3BFF?style=for-the-badge&labelColor=07080C"></a>
</p>

## Trust is the bottleneck for AI

Every reply from an AI service arrives on trust. Nobody outside the provider can check where it ran, which model produced it, or whether the hardware was doing what its operator declared. As AI grows more capable, labs, customers and governments need more than a provider's word: they need claims about AI compute that a third party can check without seeing the weights, the data or the prompts.

Lucid Computing builds that evidence layer. We design hardware-rooted verification mechanisms, hand them to people who did not build them and are paid to break them, and ship what survives in **the verifiable NeoCloud**: GPU compute where every customer can check, cryptographically, where their workload runs and what runs on it.

## The four questions

Every mechanism we build answers one of four questions, without disclosing what it measures.

| | Question | The threat | The evidence |
|---|---|---|---|
| **01** | **Where** is the hardware? | Chips diverted, smuggled, or run outside their licensed jurisdiction | Hardware-rooted identity and location proofs |
| **02** | **How** is it being used? | An undeclared training run on hardware declared for inference | Power, utilisation and traffic signatures checked against a declared workload |
| **03** | **What** model is serving? | Swapped or unevaluated weights behind a trusted name | The deployed model bound to its evaluation record: TEE attestation, proofs of inference |
| **04** | **Who** is using it? | Misuse by the operator or its users | Verified identities, scoped agent permissions, in-path policy checks |

Each check returns a signed receipt. A relying party verifies the receipt against the hardware, not against our word.

## How we work

```
   RESEARCH ──────▶ BUILD ──────▶ ATTACK ──────▶ SHIP
   Lucid Labs       Verifiable     independent     verifiable
   designs the      Studio         red teams on    NeoCloud
   mechanism        cluster        a red-team      runs what
                                   cluster         survived
      ▲                                              │
      └───────────── the product funds research ◀────┘
```

**The teams trying to break it are never the ones who built it.** Red teams keep full authority over their methods and their reporting. Results are published whether the mechanism holds or not.

## Lucid Labs: research directions

Lucid Labs is our research arm. It publishes designs and working notes in the open, and commits to publishing negative results.

| Direction | The question | Published work |
|---|---|---|
| **Chip location** | Can a chip prove where it is, and resist being moved quietly? | [Sovereignty Certificate specification](https://github.com/Lucid-Computing/sovereignty-certificate-specification), an open draft. *Hardware-Rooted Trust Anchors for Sovereign AI Processing*, ICDS 2025 |
| **Workload classification** | Is this cluster training or serving inference? | Power-to-compute estimation and network telemetry, under attack in the [adversarial testbed](https://lucidcomputing.substack.com/p/building-an-adversarial-testbed-for) |
| **Memory accounting** | Is accelerator memory really full of the declared workload? | [Forcing memory use in AI inference to prevent sandbagging in memory accounting](https://lucidcomputing.substack.com/p/forcing-memory-use-in-ai-inference) |
| **Model identity and proof of inference** | Did this reply come from the committed model? | [Inference Proofs](https://www.inferenceproofs.ai), the open benchmark for proof-of-inference systems |
| **Claim design** | What should a verifiable claim say, and to whom? | [From Assertions to Evidence](https://lucidcomputing.substack.com/p/from-assertions-to-evidence) |
| **Adversarial validation** | Which claims survive contact with a competent adversary? | [Building an adversarial testbed for AI verification in Europe](https://lucidcomputing.substack.com/p/building-an-adversarial-testbed-for) |

## The adversarial testbed

An 18-month experiment, run inside a government-funded research institute in Europe that operates clusters for domestic workloads. Lucid builds and remediates. The institute holds technical authority over adversarial testing: it sets the test plan independently, and we do not review it in advance. The publication protocol is agreed before testing starts, so results come out either way.

Configuration one retrofits two eight-GPU H100 servers, running live workloads, against three claims: where the compute runs, how it is used, and which model is loaded. An FPGA-based secure control module boots before the host and signs power telemetry, CPU and GPU TEEs attest the runtime and the model, a programmable NIC and traffic shaper constrain the I/O path, and an Assurance Node checks every signal against a signed job manifest and emits a chained receipt. Full traffic is never mirrored or kept.

<details>
<summary><b>What the red team attacks, and what the project leaves behind</b></summary>

<br>

**Targets:** JTAG and SPI-flash substitution, attestation spoofing, power-telemetry fraud, covert-channel network routing, flooding, side channels, physical tamper paths.

**Acceptance targets:** at most 10% error against H100 power-to-compute benchmarks; detection of an unauthorised GPU location change; detection of network traffic above approved thresholds; remediation of every High and Critical CVE found in the cycle.

**Open outputs:** a Verifiable Job Manifest schema, a signed hash-chained receipt schema with a working implementation, the red-team methodology and publication protocol as actually run, installation and assurance documentation for in-path devices, and an open reference architecture.

**Limits, stated up front:** sixteen GPUs is not a frontier cluster. Scaling to a hundred thousand accelerators is unsolved, undeclared compute stays out of reach, and side channels are bounded and measured, not eliminated. This is not a treaty-grade verification stack. It is a machine for finding out, in public, which verification claims survive.

</details>

Red teams, cluster operators and relying parties can [join the red-team programme](https://lucidcomputing.ai/research/red-teaming).

## Verifiable Studio: a cluster for verification research

Most questions in AI verification sit below the operating system, and no cloud gives you physical access to its GPUs. [Verifiable Studio](https://lucidcomputing.ai/studio) does: a multi-silicon cluster in the Bay Area (NVIDIA Hopper, Blackwell and Ampere, AMD Instinct MI355X), on bare metal or inside confidential computing, with optical fiber taps, side-channel probes, software-defined radios and network analyzers on site.

- **Full-stack access**, from workload behaviour through enclaves, fabric and firmware down to custom logic in the data path.
- **Slurm over SSH**, shared storage, and engineers who will design and run the measurement with you.
- **Free for qualifying researchers** through the Verifiable Compute Foundation's [Research Access Program](https://lucidcomputing.ai/studio).
- **Open office hours** every Tuesday, 10 to 11 AM Pacific. No sign-up, bring a half-formed experiment.

## An open field: the AI Verification Observatory

AI capability is measured in public, on shared benchmarks, and the measurement steers what gets built. Verification still happens in the dark: each team reports its own numbers on its own setup, and nobody can compare them. A field this young cannot afford to work in fragments.

Lucid convenes the [**AI Verification Observatory**](https://github.com/ai-verification-observatory), a neutral open-source organisation where teams from different organisations share benchmarks, experiments, prototypes and what they learn. It belongs to no one team's product. Lucid sponsors the benchmark compute; the rules for deciding together are written with the teams that join.

| Project | What it is |
|---|---|
| **[Inference Proofs](https://github.com/ai-verification-observatory/inference-proofs)** | The first project: an open benchmark that runs proof-of-inference systems under shared, public rules on the same hardware, with a map of what each system proves, what it costs and what it requires. Methodology by public RFC. Results at [inferenceproofs.ai](https://www.inferenceproofs.ai) |
| **[Experiments](https://github.com/ai-verification-observatory/poc-memory-exhaustion)** | One repository per research question, claim and adversary stated before any code. Competing approaches welcome |
| **[Knowledge base](https://github.com/ai-verification-observatory/knowledge-base)** | Every result becomes a finding, positive or negative, in Markdown that people and coding agents both read and write |
| **[Red team](https://github.com/ai-verification-observatory/redteam)** and **[autoresearch](https://github.com/ai-verification-observatory/autoresearch)** | Agent workflows that attack our own designs, and agent loops that run experiments under a fixed budget for human review |

Code is Apache-2.0; specifications, data and results are CC BY 4.0.

## Work with us

- **Verification researchers:** run your experiment on [Verifiable Studio](https://lucidcomputing.ai/studio), or bring it to the [Observatory](https://github.com/ai-verification-observatory/knowledge-base/issues).
- **Prover teams:** get a live row on [Inference Proofs](https://github.com/ai-verification-observatory/inference-proofs/blob/main/systems/README.md).
- **Security researchers and red teams:** attack our mechanisms through the [red-team programme](https://lucidcomputing.ai/research/red-teaming).
- **Engineers and researchers:** we are [hiring](https://lucidcomputing.ai/careers).

<sub>[Website](https://lucidcomputing.ai) · [Lucid Labs](https://lucidcomputing.substack.com) · [X](https://x.com/LucidCompute) · [LinkedIn](https://www.linkedin.com/company/lucidcomputing) · [Security](https://lucidcomputing.ai/security)</sub>
