# 06. Mathematical Foundation

## 1. Which mathematics, and why
| Area | Use in MOLI |
|---|---|
|Discrete maths, Boolean algebra|Logic, bit-vectors|
|Graph theory|Netlists, dependence graphs|
|Linear algebra, calculus, ODE/DAE|Circuit simulation|
|Automata, formal languages|State machines, IR grammar|
|Operational semantics|Executable meaning (primary)|
|Denotational semantics|Specifications of pure operations|
|Abstract interpretation|Sound over-approximation|
|Bisimulation, refinement|Comparing behaviours|
|Temporal logic|Properties over executions|
|Probability, system identification, control|Noisy observation, experiment choice|
|Information theory|Limits of observation|
|Complexity, constraint solving|Cost of checking|

## 2. Established background [EXISTING]
A labelled transition system is M = (S, S₀, Λ, →), with →  ⊆ S × Λ × S.

A circuit in modified nodal form obeys d/dt q(x) + f(x) = u(t), where x holds node voltages and some branch currents and q holds charges and fluxes.

A Galois connection (α, γ) satisfies α(c) ⊑ a ⇔ c ⊑ γ(a).

## 3. States [MOLI definitions]
| State | Definition |
|---|---|
|Physical|sₚ = (x ∈ ℝⁿ, θ) : circuit variables and parameters (temperature, process). A model, not reality itself|
|Circuit|s_c : Nets ∪ Elements → {0, 1, X, Z}|
|Architectural|s_a = (registers, pc, memory, control/status, devices)|
|Software|s_s = (threads, stacks, heap, globals, environment)|

## 4. Observation
ω : S → D(Obs) gives a distribution over observations (a single value if noiseless).

States s₁, s₂ are **indistinguishable** under experiment set E, written s₁ ≈_E s₂, if every experiment in E gives the same observation distribution from both.

**Proposition 1 (limit of reconstruction).** No procedure using only E can separate s₁ and s₂ when s₁ ≈_E s₂. The inputs to the procedure have identical distributions. Therefore the honest output is the class [s]_E.

**Proposition 2 (unbounded black boxes).** For any finite experiment on a deterministic black box with unbounded state, there are two machines that agree on it and differ afterwards. Bounds or other assumptions are therefore mandatory.

## 5. Bridges [MOLI]
A bridge from low system L to high system H is B = (α, ρ, P, I, ε):

- α : S_L ⇀ S_H, the partial state abstraction,
- ρ : observation mapping,
- P : preconditions (voltage range, clock period, no overflow),
- I : invariant on low states,
- ε : evidence record.

**Forward simulation condition.** For every s with I(s) ∧ P, and every step s → s′, either α(s′) = α(s) (stuttering) or α(s) → α(s′) in H, and I(s′) holds.

Stuttering steps need a progress measure so that L cannot stutter forever unnoticed.

**Composition.** B₂ ∘ B₁ = (α₂∘α₁, ρ₂∘ρ₁, P₁ ∧ α₁⁻¹(P₂), I₁ ∧ α₁⁻¹(I₂), ε₁ ⊓ ε₂). Forward simulations compose (established). The evidence tracking is the MOLI part.

## 6. Equivalence
Always relative to (observables Π, preconditions P, environment model Env):

- **Equivalence:** Beh_Π(A) = Beh_Π(B) under P and Env.
- **Refinement:** Beh_Π(Target) ⊆ Beh_Π(Source). This is the right notion for translation, because the source may permit nondeterminism or undefined behaviour.

Termination, traps and divergence are observables unless explicitly excluded.

## 7. Semantic reconstruction
Given observations D and a declared hypothesis class 𝓗:

V(D) = { h ∈ 𝓗 : h is consistent with D }

- |V| = 0: the class or assumptions are wrong. Report it.
- |V| > 1 up to equivalence: report all, and propose a distinguishing input.
- |V| = 1: unique **within 𝓗**, not unique in the world.

## 8. Uncertainty
| Grade | Meaning |
|---|---|
|P|Machine-checked proof or complete decision, under P|
|B(k)|Exhaustive up to bound k|
|T(n)|Passed n tests with recorded coverage|
|S(p)|Calibrated probability under a stated model|
|H|Unverified hypothesis|
|R|Refuted, with counterexample|

The order is P > B > T for logical support. S is **not** on that line: it is kept as a separate field. A composed claim takes the weakest logical grade. Probabilities are multiplied only if independence is justified, otherwise use the union bound on error: e ≤ Σ eᵢ.

Bayesian posteriors P(h | D) ∝ P(D | h) P(h) are meaningful only relative to 𝓗 and the prior.

## 9. Physical to logical abstraction
Map voltage v to 0 if v ≤ V_IL, to 1 if v ≥ V_IH, else X. A logic value is claimed only when it is stable through the sampling window that satisfies setup and hold time.

First-order estimates for a CMOS inverter: delay t_p ≈ 0.69 R C; energy drawn from the supply per 0→1 output transition ≈ C V_DD². Leakage and short-circuit current are ignored here.
