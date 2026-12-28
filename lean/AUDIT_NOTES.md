# Reading the audit
<!-- version 1.00 - Explain the audit table. -->

The [audit](AUDIT.md) lists the axioms that Lean reports for each declaration of the [claim map](CLAIM_MAP.tsv). Only the three standard axioms of Lean occur. The main theorems have no hypotheses besides those that the paper prints. The intermediate theorems have their hypotheses in the Lean statement.

The three statements in `RegistryChallenge.lean` have open proofs on purpose. Their proofs are in the library. To write the table again after a build, run `python3 -B scripts/audit.py --markdown`.
