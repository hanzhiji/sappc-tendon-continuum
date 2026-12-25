
# Supplementary Material for

## *Saturation-Aware Prescribed-Performance Control of Nonuniform Tendon-Driven Continuum Manipulators*

---

## 1. What this document is

The supplementary material supports the main manuscript in six complementary aspects:

- **S1 – Auxiliary Inequalities and Detailed Proofs:** Presents auxiliary mathematical inequalities and detailed proofs of the main theoretical results, including strict prescribed-performance invariance, Lyapunov estimates, global solvability, and convergence properties.

- **S2 – Local Well-Posedness:** Establishes local existence and uniqueness through characteristic analysis, weak internal-force reconstruction, and the Banach fixed-point theorem, and derives the corresponding energy identities.

- **S3 – Global Existence:** Establishes finite-time amplitude bounds and proves global continuation using Lyapunov estimates and Gronwall's inequality.

- **S4 – Numerical Implementation:** Provides the detailed assembly of the semidiscrete model and verifies its discrete energy balance.

- **S5 – Additional Numerical Verification and Reproducibility:** Provides performance-index definitions, supplementary controller comparisons, randomized initial-condition tests, robustness and sensitivity evaluations, mesh-refinement and time-integration studies, and additional checks of the Lyapunov estimate and directional saturation-residual gate.

- **S6 – Hardware Implementation and Experimental Validation:** Presents quasi-static hardware calibration and command conversion, residual-direction and gate-activation analyses, digital implementation of the proposed controller, and repeated experimental evaluations of envelope adaptation and post-saturation tracking recovery.

Overall, S1–S3 provide the mathematical foundation for the well-posedness, prescribed-performance guarantees, and global existence of the closed-loop continuum manipulator dynamics, while S4–S5 support the numerical implementation and evaluation of the proposed control framework. S6 provides complementary experimental evidence for its practical implementation and saturation-aware envelope-adaptation mechanism.

## 2. Contents

| Section | Topic |
|---|---|
| S1 | Auxiliary inequalities and detailed proofs |
| S2 | Local well-posedness via characteristic construction and energy identities |
| S3 | Finite-time amplitude bounds and global continuation |
| S4 | Spatial discretization and assembly of the semidiscrete model |
| S5 | Additional numerical verification and reproducibility |
| S5-A | Performance indices |
| S5-B | Additional Case D comparison |
| S5-C | Random initial-condition tests |
| S5-D | Robustness and sensitivity tests |
| S5-E | Mesh refinement and numerical integration |
| S5-F | Additional theoretical and mechanism checks |
| S6 | Hardware implementation and experimental validation |
| S6-A | Calibration and command conversion |
| S6-B | Residual direction and gate activation |
| S6-C | Digital implementation and repeatability |

The six sections follow the logical development of the analysis, numerical implementation, and experimental validation. S1 presents the auxiliary inequalities and detailed proofs of the main theoretical results. S2 establishes local existence and uniqueness of characteristic solutions through weak internal-force reconstruction, characteristic boundary relations, and a fixed-point argument, and derives the energy identities used in the subsequent analysis. S3 uses the Lyapunov estimates to establish finite-time amplitude bounds and then proves global continuation of the closed-loop solution. S4 details the spatial discretization and assembly of the semidiscrete model, together with the verification of its discrete energy balance. S5 provides additional numerical verification of the proposed control framework and information supporting reproducibility. S6 details the hardware calibration and command conversion, examines residual-direction consistency and gate activation, and presents the digital implementation and repeated experimental results, including performance-envelope recovery and comparisons with AW-PID and fixed PPC.

The theoretical assumptions and proposed control law follow those of the main manuscript. Any changes introduced for controller comparisons, ablation studies, or sensitivity tests are explicitly stated in the corresponding numerical setups.

Section and equation numbers prefixed with S refer to the supplementary material; references to the main theoretical results retain their numbering in the main manuscript.

**Full document:** [Supplementary Material (PDF)](./Supplementary%20Material.pdf)

## 3. Contact

Questions about the derivations: Zhiji Han, [hanzhiji@ouc.edu.cn](mailto:hanzhiji@ouc.edu.cn).
