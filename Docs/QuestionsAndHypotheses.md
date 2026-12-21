# 04. Research Questions and Hypotheses

Thresholds are targets chosen in advance so that each hypothesis can fail.

| ID | Question | Testable hypothesis | Refuted if |
|---|---|---|---|
|RQ1|Can bridges compose across levels?|H1: For combinational arithmetic up to 32 bits, gate-to-source bridges can be checked automatically in under 10 min each.|Under 80% of benchmark items succeed|
|RQ2|Can one core represent different languages faithfully?|H2: A bit-vector, memory and effect core plus explicit failure behaviour matches native results on 100% of differential tests for the chosen subsets.|Any mismatch that needs a redesign of the core|
|RQ3|Can structure be recovered from anonymous netlists?|H3: Word-level operators and registers are recovered with F1 ≥ 0.85 on held-out synthesized designs.|F1 < 0.85, or collapse under a different synthesis setting|
|RQ4|Do active experiments beat random ones?|H4: Disagreement-guided inputs need at most 50% as many queries as random inputs to separate hypotheses.|Median saving below 50%|
|RQ5|Does ML help without harming soundness?|H5: Learned candidate ranking reduces verification time by at least 30% with no change in verdicts.|Speedup below 30% or any verdict change|
|RQ6|What do physical traces reveal?|H6: On a simple microcontroller, power traces identify instruction classes well above chance on unseen programs and a second board.|Accuracy near chance on the second board|
|RQ7|Do evidence grades help?|H7: Claims graded P or B show no false results on seeded faults; S-grade probabilities are calibrated (expected calibration error ≤ 0.05).|A false P/B claim, or ECE > 0.05|

A false **P** claim means a bug in a model, assumption or tool. It must be investigated, not averaged into a score.
