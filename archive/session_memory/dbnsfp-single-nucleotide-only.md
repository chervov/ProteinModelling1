---
name: dbnsfp-single-nucleotide-only
description: dbNSFP only holds substitutions reachable by one nucleotide change; any value present on a 2-3 nt substitution is a mis-assigned join and must be blanked
metadata:
  type: reference
---

dbNSFP is keyed on **single-nucleotide** genomic variants, so a protein substitution needing two or
three nucleotide changes **cannot have a row**. In the ProteinModelling1 TYK2 table, an earlier
extraction nonetheless carried values for such rows (PolyPhen 290, SIFT 470, REVEL 470,
AlphaMissense 531), mis-assigned across alternate alleles at the same protein position - typically
reading ~0.07 where the true AlphaMissense score was ~0.99.

**Detection:** compute the minimum nucleotide distance between the WT and ALT codon sets. Among
true 1-nt rows 97% agreed with the source release within 0.05; among 2-nt rows 86% disagreed, among
3-nt rows 100%.

**How to apply:** when joining dbNSFP, always carry an `nt_changes` column and blank any value on a
row with `nt_changes > 1`. Prefer AlphaMissense's **source release**
(`AlphaMissense_aa_substitutions.tsv.gz`, keyed on UniProt accession + protein substitution) over
the dbNSFP copy: it gives 100% coverage for all four JAKs, so the 70.3% missingness the
Jeanpierre/Debeaupuis paper reports is a genomic-join artefact, not a property of AlphaMissense.
Related: [[verify-per-record-provenance]].
