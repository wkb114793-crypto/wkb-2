# The Union-Closed Sets Conjecture for Families with at Most 78 Members

**Kaibo Wang · December 2026 · Latest manuscript: V20 (77 pages)**

This public repository records a candidate computer-assisted proof of the 78-member case of Frankl's union-closed sets conjecture. The manuscript states the theorem unconditionally; its mathematical and computational claims are offered for scrutiny, not as a claim of journal acceptance or formal certification.

## Manuscripts

- **[V20 — latest manuscript (extracted text)](manuscript/Frankl78_paper_v20.extracted.txt)** — 4,073 lines of available text extraction, 320,351 characters including line breaks.
- [V18 — previous manuscript (extracted text)](manuscript/Frankl78_paper_v18.extracted.txt) — retained for version history.

These are extracted-text copies; mathematical symbols and typesetting may differ from the original PDF.

### What's new in V20

Section 7.2 now specifies the crown case domain and the relationship between the theoretical list and the wider search range. Table 2 reports 537 positive-joint cases (479 closed at the first stage, 58 at the second stage), including the twelve cases with 65 or 67 members. Appendix B groups the 537 cases into 98 groups. Appendix A distinguishes independent implementations from reruns of archived source.

A separate Python enumeration during this update regenerated all 767 theoretical parameter keys (230 zero-joint and 537 positive-joint), all 982 keys in the enlarged positive-joint search domain, and matched the counts and parameter ranges of all 98 groups in Appendix B. This is a check of the stated scalar parameter domain and grouped table, not a replay of the 976 historical searches or a full proof audit.

## Historical computational evidence

- [V122 mathematical audit](evidence/V122/V122_PROOF.md)
- [V122 certification status](evidence/V122/GATE.json)

The V122 local ledger covers 679 residual scalar keys under its stated reductions. Its historical certification status and limitations are retained unchanged.

## Original files

The original binaries are not yet present in this repository. The following SHA-256 digests identify the files to be added.

| File | Bytes | SHA-256 |
|---|---:|---|
| Frankl78_paper_v20.pdf | 730739 | `d000f69682c08430999a5db78dbbfc7d1efa4d485b0e92b675c6f694716f8f59` |
| Frankl78_paper_v18.pdf | 720661 | `dbe6578d8d149f0b0817c89d6b92fcfa0744f05867f5a0619a28fc09cb5d2a0b` |
| Frankl78_V122_Local_679_Closure_Audit.zip | 3781852 | `7e3ae17b5cd2a801b7c2dc63b22d699533fdf158bff1df601b04f5b17110276b` |

The full executable evidence and original PDF are needed for complete reproduction. Publication on GitHub is not peer review. No license has been selected by the author in this repository.
