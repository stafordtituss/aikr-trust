# Zero-knowledge proofs and knowledge representation of trust

**Status:** Draft technical note, open for discussion and comments
**Date:** 15 December 2026
**Editor:** Paola Di Maio, AIKR CG
**Parent document:** [KR of Trust (trust/kroftrust.md)](trust/kroftrust.md). This note belongs to the KR of Trust work and is offered to the Trust KR task force.
**How to comment:** open an issue or pull request against this file in [w3c-cg/aikr-trust](https://github.com/w3c-cg/aikr-trust), or post to public-aikr with the tag `[zkkr]`.

---

## Purpose

Zero-knowledge proofs (ZKPs) let a prover convince a verifier that a statement holds without revealing anything else. They now appear in digital credentials, graph queries, rule-based reasoning and machine learning. This note reviews recent literature on these uses, sets out what each one does and does not prove, and proposes vocabulary terms for the KR of Trust so that a trust record can say what kind of assurance a ZK-backed claim carries.

The vocabulary terms are proposals for the task force to discuss. They are not yet part of the KRT vocabulary.

## Findings from the literature

### Selective disclosure over RDF credentials

Braun and Käfer connect the Verifiable Credentials data model to ZKPs. A credential is an RDF dataset with a credential graph (claims and metadata) and a proof graph (the issuer's signature). A presentation hides terms by replacing them with blank nodes. The paper offers a schema-free route to ZKP input based on RDF canonicalisation, and a schema-based route using credential schemas.

- Their Theorem 1 states that every selectively disclosing graph can be entailed from the original graph under simple entailment. The abstract describes this as equivalence. The proof establishes the one direction only.
- Verifying a presentation amounts to a validity check on the processed dataset.
- In the schema-based route, predicates are public and cannot be hidden. The authors note that this can let a verifier draw inferences about the holder.
- A valid signature is not enough. The verifier must also trust the issuer to have attested the data accurately.

### Query results over hidden data

Braun, Wright and Käfer (zkRDF) prove properties of a signed RDF dataset so that a consumer can check a SPARQL result without seeing the whole dataset.

- Hidden: values of non-projected variables, linking identifiers, terms the answer does not need.
- Proven: signature provenance, numeric bounds (a range proof in place of a FILTER), equality of a hidden term across positions.
- Reported performance: proof generation in milliseconds, against tens of minutes for proving query execution in a zkVM. The benchmark is small and was modified for the comparison.
- Limits stated by the authors: non-existence cannot be proven (no MINUS, no false ASK); ORDER BY, OFFSET and string filters are unsupported; numeric filters are integer-only; proof counts and graph sizes leak metadata, so the method is not fully zero-knowledge in the strict cryptographic sense; a permissive query such as "show all" exposes the dataset, so permitted queries need restricting.

Wright's ISWC 2025 doctoral work runs full SPARQL 1.1 SELECT inside the RISC Zero zkVM. The prototype is too slow for production (about 7.5 minutes for one 23-triple credential). Planned work moves to BBS+ and circuits, and to secure multi-party computation for distributed queries.

### Rule-based reasoning in zero knowledge

Circuitree (Godden et al., IEEE Access, 2022) is a Datalog reasoner in zero knowledge built on a modified Bulletproofs. Applications state access or eligibility rules in Datalog. The prover supplies a reasoning path over committed or encrypted facts, and the circuit checks each step.

- Facts and permissions stay confidential. Rules are plaintext supplied by the application.
- Limits stated by the authors: a restricted Datalog fragment; no negation (citing Datalog restrictions, cost, and the open-world assumption); no arithmetic, lists or wildcards yet; the prover declares the maximum iteration count in cleartext.

### Inference leakage from ontologies

Grabarnik and Kershenbaum (IBM) define safe reasoning over ontologies. A set of statements is safe if its closure contains no sensitive fact. Their example is an ontology that never states that a person works for Enron, from which that fact can still be inferred using the concept definition and constraints on `isEmployedBy`. Three statements can together imply a sensitive fact that no pair of them implies. Finding the largest safe set to release is NP-complete.

### Zero-knowledge machine learning (ZKML)

Peng et al. survey ZKML from 2017 to 2025 and group it into three tasks.

- Verifiable training: model parameters come from the declared procedure on committed data.
- Verifiable testing: a reported metric was computed from the declared test set.
- Verifiable inference: a prediction is the output of the declared model on the declared input, with parameters kept confidential.

The guarantees are computational integrity and confidentiality of the witness. The survey lists verification of data authenticity as a future direction, and names limited circuit expressiveness, high proving cost and deployment complexity as obstacles.

### Standards in place

The W3C BBS Cryptosuite secures Verifiable Credentials with BBS signatures and provides selective disclosure and unlinkable derived proofs.

## Implications for KR of trust

**Assurance comes in distinct kinds.** Across the papers, a ZKP certifies one narrow thing: a signature is valid, a declared computation ran, a hidden value meets a bound. Trust in the issuer, authenticity of the data and validity of the content each need their own evidence. A trust record that marks a field as "verified" without saying which kind of verification took place will be read as claiming more than it does.

**Absence and negation are out of reach for now.** None of the methods reviewed can prove that something did not happen or does not exist. For the AIKR trust case of an agent acting outside its declared mandate, a ZKP could at best show that a given action satisfies mandate rules. The claim that no action fell outside the mandate needs other evidence, such as complete logs and audit. Our representation should keep positive ZK claims apart from claims of absence.

**Vocabulary can leak what was hidden.** Public predicates in credential schemas, and concept definitions in ontologies, can let a verifier infer what was hidden. Disclosure decisions for a trust record need to consider entailment under the published vocabulary as well as the cryptography.

**Proofs bind to a rule set.** A proof about reasoning holds for the rules used to build it. If the KRT vocabulary or a mandate rule set changes, earlier proofs say nothing about the new version. A trust record should name the rule set and version a proof was produced against.

**Open-world semantics.** Circuitree cites the open-world assumption as one reason for leaving out negation. KR of trust work using OWL/RDF inherits the same assumption, and should state where closed-world checks (for example, against an agent's complete action log) are required.

## Proposed vocabulary terms (draft, for discussion)

| Term | Applies to | Proposed values or range | Intent |
|---|---|---|---|
| `disclosureStatus` | any trust record field | `revealed`, `provenPredicate`, `withheld` | Say whether a field is shown, proven against a condition while hidden, or not provided |
| `assuranceType` | a verification event | `computationalIntegrity`, `issuerAttestation`, `contentValidity` | Say which kind of assurance a check supports |
| `proofMechanism` | a verification event | e.g. BBS selective disclosure, range proof, zkVM execution proof, ZK Datalog derivation | Record how the claim was proven |
| `boundRuleSet` | a proof over reasoning | IRI and version of the ontology or rule set | Tie the proof to the rules it was produced against |
| `claimPolarity` | a proven claim | `positive`, `absence` | Flag claims of absence, which current ZK methods cannot prove |

These would extend the AI Agent Trust Record fields (mandate, authority, policy, deployer and so on), so each field can carry a disclosure status and each check an assurance type.

## Questions for the task force

- Should `assuranceType` sit in the core KRT vocabulary or in a ZK extension?
- How should a trust record show a field as `provenPredicate` in the trust visualiser?
- Which of the agent trust protocols mapped in the Agentic Trust Initiative Explorer already use selective disclosure or ZKPs, and how do they label assurance?
  - One example: the W3C ATP CG [Privacy-First Interaction draft](https://w3c-cg.github.io/atp/specs/atp-privacy/), an early unofficial Community Group draft, covers selective disclosure through Merkle membership and separately describes experimental zero-knowledge range proofs, pending cryptographic review.
- What evidence, other than ZKPs, should the record require for claims of absence such as "no activity outside mandate"?
- Should safe-reasoning checks (inference leakage) be part of guidance for publishing trust records?

## References

- Braun, C. H.-J., Käfer, T. RDF-based Semantics for Selective Disclosure and Zero-knowledge Proofs on Verifiable Credentials. Karlsruhe Institute of Technology. https://publikationen.bibliothek.kit.edu/1000182104/160651221
- Braun, C. H.-J., Wright, J., Käfer, T. Proving Soundness of SPARQL Query Results using Selective Disclosure of RDF Datasets and Zero-Knowledge Proofs. https://publikationen.bibliothek.kit.edu/1000193675/182813207
- Wright, J. Towards Provable Provenance and Privacy-Preserving Queries in Decentralised Data Architectures. ISWC 2025 Companion Volume, CEUR-WS Vol-4085, paper 19. https://ceur-ws.org/Vol-4085/paper19.pdf
- Godden, T., De Smet, R., Debruyne, C., Vandervelden, T., Steenhaut, K., Braeken, A. Circuitree: A Datalog Reasoner in Zero-Knowledge. IEEE Access, vol. 10, 2022. https://orbi.uliege.be/bitstream/2268/288551/1/published-Circuitree_A_Datalog_Reasoner_in_Zero-Knowledge.pdf
- Grabarnik, G., Kershenbaum, A. Safe Reasoning Over Ontologies. IBM T.J. Watson Research Center. arXiv:0904.0228. https://arxiv.org/abs/0904.0228
- Peng, Z. et al. A Survey of Zero-Knowledge Proof Based Verifiable Machine Learning. arXiv:2502.18535v2, 2026. https://arxiv.org/abs/2502.18535
- W3C. BBS Cryptosuite v2023, Working Draft. https://www.w3.org/TR/vc-di-bbs/

## Contributions

Comments, corrections and additions are welcome. Contributors will be acknowledged here.
