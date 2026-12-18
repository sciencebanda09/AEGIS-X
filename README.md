<div align="center">

# AEGIS-X: An Integrated, Auditable Decision Engine for Counter-Drone Defense Combining Multi-Model Tracking, Physics-Based Engagement, and Consequence-Aware Learning

### Accepted for Oral Presentation at **RAAI 2026**
**2026 6th International Conference on Robotics, Automation, and Artificial Intelligence &nbsp;&middot;&nbsp; December 18–20, 2026 &nbsp;&middot;&nbsp; Singapore**

[**Shashank Dev**](https://orcid.org/0009-0008-7568-4036) [![ORCID](https://img.shields.io/badge/ORCID-0009--0008--7568--4036-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0008-7568-4036)  
Independent Researcher, Patna, Bihar, India &nbsp;|&nbsp; `coderperson043@gmail.com`

[![Project Page](https://img.shields.io/badge/Project_Page-Live_Paper_View-0f4c81?style=for-the-badge&logo=googlechrome&logoColor=white)](https://sciencebanda09.github.io/AEGIS-X/)
[![Paper PDF](https://img.shields.io/badge/Paper-Download_PDF-b31b1b?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](paper/AEGIS-X_RAAI2026_paper.pdf)
[![Acceptance](https://img.shields.io/badge/RAAI_2026_(ID:_SG148)-Accepted_(Oral)-00629B?style=for-the-badge)](assets/raai2026_acceptance_letter.png)
[![Peer Review](https://img.shields.io/badge/Official_Review-Publish_Unaltered-2ea44f?style=for-the-badge)](assets/raai2026_review_p1.png)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=eY7K5-sAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--7568--4036-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0009-0008-7568-4036)

</div>

---

> **Conference Selection & Official Review:** Accepted at **RAAI 2026** (**Paper ID: SG148**) for **Oral Presentation & Publication** following Technical Committee peer review.  
> **Reviewer Recommendation:** ***Publish Unaltered*** (*Match to Conference Topic: **Excellent**; Originality, Innovation, Technical Merit, Applicability, Presentation & English: **Very Good***).
>
> *Note: This repository hosts the accepted paper, official acceptance & review records, architecture summary, and citation metadata only (no source code is distributed here).*

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="assets/raai2026_acceptance_letter.png">
        <img src="assets/raai2026_acceptance_letter.png" alt="RAAI 2026 Official Acceptance Letter (Paper ID: SG148)" width="100%">
      </a>
      <br><sub><b>Official Acceptance Letter (SG148)</b><br>Accepted for Oral Presentation at RAAI 2026</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="assets/raai2026_review_p1.png">
        <img src="assets/raai2026_review_p1.png" alt="RAAI 2026 Official Review Form — Page 1" width="100%">
      </a>
      <br><sub><b>Official Review Form (Page 1)</b><br>Overall Evaluation: <em>Publish Unaltered</em></sub>
    </td>
    <td align="center" width="33.3%">
      <a href="assets/raai2026_review_p2.png">
        <img src="assets/raai2026_review_p2.png" alt="RAAI 2026 Official Review Form — Page 2" width="100%">
      </a>
      <br><sub><b>Official Review Form (Page 2)</b><br>Technical Committee Reviewer Comments</sub>
    </td>
  </tr>
</table>

---

## Operator Interface Overview

<p align="center">
  <img src="assets/aegis_x_operator_ui.png" alt="AEGIS-X Operator Interface" width="100%">
</p>
<p align="center">
  <em><b>AEGIS-X Tactical Operator View:</b> Real-time multi-sensor fused tracks, threat queue with time-to-impact and risk scores, prospective kill probability (P<sub>k</sub>) and interceptor allocation rationale, ROE state, electronic warfare status, and auditable decision stream.</em>
</p>

---

## Abstract

Counter-drone research usually treats tracking, interceptor allocation, and safety as separate problems, which leaves operators without an auditable, end-to-end record of why an engagement was ordered. **AEGIS-X** is an air-gapped, NumPy/SciPy decision-support engine that integrates the whole chain behind one validated data contract. It combines an **Interacting Multiple Model (IMM) Kalman tracker** with four motion models, per-track Dirichlet adaptation, and innovation-driven process noise; a **physics-based kill-probability model**; a **global Hungarian assignment** whose fully itemised 18-term cost matrix includes a learned consequence penalty from a NumPy advisor (**ACPL**) with a hand-derived GRU/double-DQN training branch; a **rules-of-engagement (ROE) filter** and a **fail-closed safety gate** (kill switch, geofence, ROE); and a **hash-chained, HMAC-signed audit log** that makes every decision tamper-evident. The software is covered by **471 automated tests** (**469 pass**; 2 hardware-only tests are skipped). In simulation over eight seeds the system achieves a **mean success rate of 94.6%** (95% interval $\pm 3.4$ points) with an untrained advisor, and in a controlled experiment the advisor's penalty learns a synthetic consequence signal (held-out correlation **0.11 to 0.94**). The simulation is a functional demonstration without baselines or ablations, and we state explicitly which components are validated and which remain future work.

---

## End-to-End Decision Pipeline

```mermaid
flowchart LR
    subgraph Perception["1. Perception"]
        S1["Multi-Modal Sensors (Radar, IRST, RF, EO/Lidar, ADS-B)"] --> S2["Track Fusion (25 m Association Gate)"]
        S2 --> S3["4-Mode IMM Tracker (CV / CA / CT / Singer + Dirichlet Adaptation)"]
    end

    subgraph Understanding["2. Understanding"]
        S4["Threat Assessment (Manoeuvre-Informed Class & Risk Score)"] --> S5["EW State Manager (Jamming & Directed Energy)"]
    end

    subgraph Decision["3. Decision & Learning"]
        S6["Global Hungarian Assignment (18-Term Itemised Cost Matrix)"]
        ACPL["ACPL NumPy Advisor (Bounded Uncertainty-Aware Penalty pi)"]
        S6 -->|"Pair State s_ij"| ACPL
        ACPL -->|"Bounded Penalty pi"| S6
    end

    subgraph Safety["4. Control, Safety & Audit"]
        S7["ROE Filter (MANUAL / SEMI_AUTO / AUTO)"]
        OP["Human Operator (Confirm / Override)"]
        S8["Fail-Closed Safety Gate (< 2 ms: Kill Switch -> Geofence -> ROE)"]
        AUD["Tamper-Evident Audit Log (SHA-256 Hash Chain + HMAC)"]
        OP <-->|"HMAC-Auth Commands"| S7
        S7 --> S8
        S8 -.->|"Every Decision"| AUD
    end

    S3 -->|"Confirmed Tracks (>= 3 Hits)"| S4
    S5 --> S6
    S6 --> S7
    S8 --> C2["C2 / MAVLink Effector Bridges"]
    C2 -.->|"Delayed Engagement Outcomes"| ACPL
```

### Core Contributions

- **Contract-First Four-Layer Architecture:** Strictly isolates `Engine`, `Gateway`, `Simulation`, and `Interfaces` behind one self-validating schema boundary (`SensorTrack`, `EngagementDecision`, `SystemStatus`) in an air-gapped Python/NumPy/SciPy runtime with zero cloud or deep-learning framework dependencies.
- **Numerically Hardened 4-Model IMM Tracker:** Fuses Constant Velocity (CV), Constant Acceleration (CA), Coordinated Turn (CT), and Singer ($\alpha = 0.4$) models with online per-track Dirichlet transition-matrix adaptation, innovation-driven process-noise inflation, Joseph-form symmetrised covariance updates, $\chi^2$-gated association, and a 3-hit confirmation lifecycle gating assignability.
- **ACPL (Adaptive Consequence-Penalised Learning):** Preserves an exact, inspectable 18-term Hungarian allocator by injecting a bounded, floor-protected, uncertainty-aware penalty $\pi$ rather than replacing allocation with an opaque black-box policy. Implemented entirely in pure NumPy—including a hand-derived GRU backward pass, double-DQN targets with Polyak averaging, smooth hindsight experience relabeling, and online curriculum management.
- **Fail-Closed Safety & Cryptographic Accountability:** Enforces an ordered `< 2 ms` rule-based safety gate (`Kill Switch → Geofence → ROE`) independent of the learner, supervised by a separate-process watchdog, HMAC-authenticated operator controls, and a constant-time-verified SHA-256 hash-chained + HMAC-signed audit trail.

---

## Validation & Quantitative Results

### System Verification Summary

| Verification Dimension | Measured Outcome |
| :--- | :--- |
| Automated unit & integration test suite | **469 passed / 471 total** (2 hardware-only skipped, 0 failed) |
| Fail-closed safety gate execution latency | **< 2 ms** (asserted by automated test) |
| Per-tick simulation latency (16 interceptors × 16 threats) | **p95 ≈ 60 ms, p99 ≈ 65 ms** (80 ms tick budget; < 200 ms track-to-decision target) |
| Recorded tamper-evident decision audit trail | **35,000+ hash-chained, HMAC-signed records** verified |

### Multi-Seed Simulation Outcomes (Default Scenario, 800 Ticks, Untrained Advisor)

| Seed | Kills | Misses | Breaches | Success Rate |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 64 | 5 | 0 | 92.8% |
| 1 | 67 | 4 | 0 | 94.4% |
| 2 | 63 | 1 | 2 | 95.5% |
| 3 | 66 | 4 | 2 | 91.7% |
| 4 | 65 | 0 | 0 | **100.0%** |
| 5 | 73 | 2 | 2 | 94.8% |
| 6 | 69 | 0 | 0 | **100.0%** |
| 7 | 57 | 7 | 1 | 87.7% |
| **Pooled / Mean** | **524** | **23** | **7** | **94.6% ($\pm 3.4\%$ 95% CI)** |

### ACPL Controlled Learning Verification (600 Held-Out States, 5 Seeds)

| Experiences | Gradient Updates | Pearson $r$ ($\pi$ vs. $C^\ast$) | Spearman $\rho$ | Consequence-Head MSE |
| :---: | :---: | :---: | :---: | :---: |
| 0 (untrained) | 0 | $0.11 \pm 0.08$ | $0.12 \pm 0.07$ | $0.078 \pm 0.020$ |
| 2,000 | 399 | $0.55 \pm 0.07$ | $0.55 \pm 0.07$ | $0.028 \pm 0.008$ |
| 5,000 | 999 | $0.80 \pm 0.04$ | $0.81 \pm 0.04$ | $0.013 \pm 0.003$ |
| 10,000 | 1,999 | $0.89 \pm 0.03$ | $0.90 \pm 0.03$ | $0.008 \pm 0.001$ |
| **20,000** | **3,999** | **$0.94 \pm 0.01$** | **$0.95 \pm 0.01$** | **$0.004 \pm 0.001$** |
| *Constant (mean) predictor* | — | — | — | *$0.032$* |

---

## Scope & Future Empirical Work

As stated explicitly in the paper, current performance figures are simulation-only functional demonstrations using open-literature sensor/engagement parameters and an untrained advisor during full-loop runs, while ACPL's learning machinery is verified in a controlled synthetic-consequence setting. Principal next milestones are closed-loop trained-vs.-untrained engagement comparisons, subsystem ablation and baseline studies, 100-seed Monte Carlo evaluation, and hardware-in-the-loop validation.

---

## Paper

- **Download Accepted Paper (PDF):** [`paper/AEGIS-X_RAAI2026_paper.pdf`](paper/AEGIS-X_RAAI2026_paper.pdf)

---

## Citation

If you reference this work in your research, please cite:

```bibtex
@inproceedings{dev2026aegisx,
  title     = {{AEGIS-X}: An Integrated, Auditable Decision Engine for Counter-Drone Defense Combining Multi-Model Tracking, Physics-Based Engagement, and Consequence-Aware Learning},
  author    = {Dev, Shashank},
  booktitle = {Proceedings of the 2026 6th International Conference on Robotics, Automation, and Artificial Intelligence (RAAI)},
  address   = {Singapore},
  year      = {2026},
  note      = {Accepted at RAAI 2026 (Paper ID: SG148; Official Review: Publish Unaltered)}
}
```

## Contact

For questions or correspondence regarding the paper, please reach out to **Shashank Dev** (`coderperson043@gmail.com` · [Google Scholar](https://scholar.google.com/citations?user=eY7K5-sAAAAJ) · [ORCID: 0009-0008-7568-4036](https://orcid.org/0009-0008-7568-4036)).
