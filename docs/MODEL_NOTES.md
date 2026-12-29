# LAB 53 — Model Notes / ملاحظات النموذج

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · المطور مرتضى / Developer Mortada

Educational only: not safety certification, manufacturer data, or critical
maintenance decisions. تعليمي فقط: ليس اعتماد سلامة ولا بيانات مصنّع ولا قرارات صيانة حرجة.

## Assumptions & limits per section
1. **Life distributions** — iid lifetimes from the chosen family. Normal is not
   truncated at zero (labelled); with small μ/σ it assigns mass to negative
   life and is physically unsuitable. Weibull γ is a failure-free life.
2. **RBD** — components statistically independent; no common-cause failure,
   environment, load sharing, or standby switching failures. Exact 2^5 state
   enumeration; bridge is the standard 5-component bridge (A,B in; C bridge;
   D,E out).
3. **Availability/Markov/ROCOF** — MTBF here is mean up time between failures
   (so A inherent = MTBF/(MTBF+MTTR)); operational availability with MLDT is
   a labelled simplification (no spares/queueing model). Markov rates are
   constant (exponential sojourns); transient A(t) starts in the up state.
   ROCOF is the labelled power-law NHPP (Crow-AMSAA) model.
4. **Age replacement** — as-good-as-new renewal, constant Cp/Cf, no
   discounting, no scheduled downtime cost, single unit. Inspection is from new: F(τ) plus the exact conditional mean detection
   delay τ−E[t|t<τ] for the same Weibull in the first interval.
5. **Spares** — constant-rate Poisson demand, no repair/return loop, no
   variable lead time, μ capped at 500 for exact recurrence.
6. **FMEA** — RPN = S×O×D with known flaws; AP* is an educational simplified
   rule, **not** the official AIAG-VDA Action Priority table.
7. **Duane/Crow-AMSAA growth** — ln–ln least-squares fit of cumulative
   failures (not the AMSAA MLE); assumes continuous corrective action.
8. **Life-data CSV / Weibull MLE** — iid lifetimes, non-informative right
   censoring only (no left/interval censoring). Confidence intervals are
   labelled approximations from observed Fisher information (numeric Hessian
   on ln β, ln η). Kaplan-Meier points are approximate, display only.
   Synthetic samples are labelled in UI and exports.
