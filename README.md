# SPHY Molecular Engine

**4-Dimensional Molecular Modeler for Real-Time Complex Substance Research**

*Executive Documentation, Black-Box Architecture Specification & Forensic Proof Repository*

---

## 1. Overview

The **SPHY Molecular Engine** is a **4-dimensional** molecular modeling platform (three spatial axes plus continuous temporal evolution) designed for the research, visual inspection, and structural validation of **complex substances and molecules in real time**.

Unlike conventional static viewers, the system takes an input molecular geometry and transforms it into a deterministic sequence of dynamic states. Each simulation step generates synchronized spatial configurations, phase oscillations, bond dynamics, and a chained cryptographic record that guarantees the integrity of published data.

---

## 2. Industrial Black-Box Architecture

To preserve intellectual property and operational rigor, the platform enforces a strict separation across three independent layers:

| Layer | Nature | Responsibility |
| :--- | :--- | :--- |
| **Mathematical Core** | Proprietary / Protected (Black-Box) | Executes the 4D evolution operator, phase coupling, and deterministic state generation. |
| **Evidence Layer (Ledger)** | Open and Verifiable (Parquet) | Stores the resulting frames and the SHA-256 cryptographic chain for independent auditing. |
| **Forensic Auditor** | Distributable / Local (`forensic.html`) | Loads Parquet files directly in the browser, validates the integrity chain, and renders the molecule in real time. |

This architecture allows researchers, partners, and auditors to fully inspect and reproduce visual and structural results without requiring access to the engine's source code or internal equations.

---

## 3. Generic Mathematical Formulation (Black-Box Level)

Without exposing proprietary constants, coupling matrices, or internal activation functions, the functional behavior of the **SPHY Molecular Engine** can be summarized as a deterministic discrete-time dynamical system.

Let $\mathcal{G}_0 = (\mathcal{A}, \mathcal{B})$ be the initial molecular geometry, composed of the set of atomic coordinates $\mathcal{A}$ and the set of structural bonds $\mathcal{B}$. The internal state at discrete time step $t \in \mathbb{N}$ is represented by $\mathbf{S}_t \in \mathbb{R}^{d}$.

1. **State Initialization:** A proprietary mapping operator $\mathcal{I}$ projects the static geometry into the dynamic state space:

   $$
   \mathbf{S}_0 = \mathcal{I}(\mathcal{G}_0)
   $$

2. **4D Temporal Evolution:** At each step, a nonlinear, deterministic operator $\Phi_\Theta$ (parameterized by the secret set $\Theta$) updates the molecular state:

   $$
   \mathbf{S}_{t} = \Phi_{\Theta}(\mathbf{S}_{t-1}, t)
   $$

3. **Observable Projection:** An output operator $\mathcal{O}$ extracts the dynamic three-dimensional coordinates, bond dynamics, and visual modulation factors that comprise the public frame $\mathbf{F}_t$:

   $$
   \mathbf{F}_t = \mathcal{O}(\mathbf{S}_t)
   $$

4. **Integrity Chaining:** Each emitted frame is linked to the previous state via a one-way cryptographic hash function $H$ (SHA-256), forming an immutable ledger:

   $$
   h_t = H(h_{t-1} \parallel t \parallel \mathbf{F}_t)
   $$

The user and external auditor consume only the pair $(\mathbf{F}_t, h_t)$. Because $\Phi_\Theta$ remains encapsulated, the model guarantees reproducibility and forensic verifiability while keeping the mathematical core protected.

---

## 4. Repository Structure & Proof Datasets

This repository provides the standalone forensic auditor, executive documentation, and proof datasets packaged in columnar **Parquet** format.

### Root Files

* `forensic.html` — Standalone, client-side forensic viewer and SHA-256 chain auditor.
* `SPHY Molecular Engine - Executive Documentation.pdf` — Official executive and architectural specification.
* `MoleculesA.zip` — Compressed archive containing the first batch of molecular ledgers (14 files).
* `MoleculesB.zip` — Compressed archive containing the second batch of molecular ledgers (13 files).

### Archive Contents

```text
├── MoleculesA.zip
│   └── MoleculesA/
│       ├── sphy_acido_ascorbico_ledger.parquet
│       ├── sphy_adamantano_ledger.parquet
│       ├── sphy_agua_ledger.parquet
│       ├── sphy_aneis_borromeu_moleculares_ledger.parquet
│       ├── sphy_c60_ledger.parquet
│       ├── sphy_clorofila_a_ledger.parquet
│       ├── sphy_coranuleno_ledger.parquet
│       ├── sphy_cubano_ledger.parquet
│       ├── sphy_cucurbit10uril_ledger.parquet
│       ├── sphy_cucurbit8uril_ledger.parquet
│       ├── sphy_dendrimero_polifenileno_ledger.parquet
│       ├── sphy_dipirona_ledger.parquet
│       ├── sphy_dodecaedrano_ledger.parquet
│       └── sphy_ferroceno_ledger.parquet
└── MoleculesB.zip
    └── MoleculesB/
        ├── sphy_ftalocianina_de_zinco_ledger.parquet
        ├── sphy_fullereno_c70_ledger.parquet
        ├── sphy_heme_b_ledger.parquet
        ├── sphy_hepta_heliceno_ledger.parquet
        ├── sphy_mof_5_ledger.parquet
        ├── sphy_nanotubo_carbono_ledger.parquet
        ├── sphy_ozonio_ledger.parquet
        ├── sphy_paclitaxel_ledger.parquet
        ├── sphy_sumaneno_ledger.parquet
        ├── sphy_tetraedrano_ledger.parquet
        ├── sphy_tris_bipiridina_rutenio_ledger.parquet
        ├── sphy_vancomicina_ledger.parquet
        └── sphy_vitamina_b12_ledger.parquet
```

---

## 5. How to Audit the Datasets

1. Download or clone this repository and extract `MoleculesA.zip` and/or `MoleculesB.zip`.
2. Open `forensic.html` in any modern web browser.
3. Click **"Selecionar .parquet"** and choose any `.parquet` ledger file from the extracted folders.
4. The auditor will automatically:
   * mathematically verify the continuity of the **SHA-256** hash chain;
   * faithfully reconstruct the 3D/4D geometry from the published frames;
   * render the molecular dynamics in real time with camera, bloom, exposure, atom scale, and playback speed controls.

> **Note:** `forensic.html` runs entirely locally in your browser without depending on backend servers, APIs, or access to the protected core. An internet connection is only required to load public rendering/Parquet libraries (Three.js and Hyparquet).

---

## 6. Applications and Scope

* **Complex substance research:** continuous visualization of rearrangements, oscillations, and structural dynamics in 4D.
* **Technical and scientific demonstrations:** sharing lightweight, reproducible simulations in any compatible browser.
* **Integrity auditing:** proving the chronological order and non-tampering of generated frames via cryptographic chaining.

---

**Deywe Okabe**\
*Harpia Quantum Black Swan Research*\
*Signed technical and executive document*
