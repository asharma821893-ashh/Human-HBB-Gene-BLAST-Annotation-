# Database Search and Sequence Annotation: Human HBB

## Project objective
Use the human hemoglobin subunit beta (HBB) protein sequence as a query for a protein sequence similarity search, then interpret the strongest matches and summarize their biological functions.

## Query sequence
- Protein: Hemoglobin subunit beta (beta-globin)
- Organism: *Homo sapiens*
- RefSeq protein accession supplied in the project brief: `NP_000509.1`
- Sequence length: 147 amino acids (verified by counting the FASTA sequence in this repository)
- FASTA file: `query_HBB.fasta`

## Search method and parameters
The mentor-provided example specifies:
- Database: NCBI non-redundant protein database (nr)
- Tool: NCBI Protein BLAST (BLASTp)
- Substitution matrix: BLOSUM62
- Gap costs: existence 11, extension 1
- Expect threshold: 0.05
- Word size: 6
- Low-complexity filtering/compositional adjustment: enabled

**Important reproducibility note:** These are the parameters stated in the mentor's example. The hit rows currently included in `blast_output.csv` were also transcribed from that example; they are not an independently retrieved or exported NCBI BLAST result. Do not describe this CSV as raw NCBI output until you run the query at NCBI and replace it with the actual downloaded result. BLAST defaults and parameter labels can vary by interface/version, so record the settings shown on the run you actually perform.

## How to reproduce the search
1. Open NCBI Protein BLAST: https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastp
2. Paste the sequence from `query_HBB.fasta` into the protein query field (or upload the FASTA file).
3. Select the `nr` database.
4. Set the parameters listed above where the interface allows them; retain the exact values displayed by the current interface.
5. Run BLASTp.
6. Save/export the results table (including accession, description, query cover, percent identity, and E-value) and replace the example rows in `blast_output.csv`.
7. Review the top hits and update `annotation_table.csv` if the actual output differs.
8. Save the BLAST results page or export alongside the CSV if your mentor expects evidence of the run.

## Interpretation of the mentor-provided example
- The human HBB hit is the self-match and is presented as a 100% identity, full-coverage match.
- The chimpanzee and gorilla entries are presented as close primate beta-globin matches, consistent with strong sequence conservation.
- The rhesus macaque entry is presented as a more distant primate match.
- Human HBD (delta-globin) is a related human globin paralog, rather than an HBB ortholog. Its similarity illustrates relatedness within the beta-globin gene family.
- Very small E-values in the example indicate that the reported alignments are highly unlikely to arise by chance under the BLAST statistical model.

These interpretations are based on the example values supplied by the mentor. Confirm them against the actual BLAST alignments before final submission.

## Repository files
- `query_HBB.fasta` — HBB protein query in FASTA format.
- `blast_output.csv` — mentor-example hit table, clearly marked as not independently verified.
- `annotation_table.csv` — concise functional annotation table based on the same example.
- `README.md` — method, parameters, interpretation, and reproducibility notes.

## Before submission
- [ ] Run BLASTp yourself and replace example hit rows with the real exported results.
- [ ] Update annotations to match the real hits.
- [ ] Check that accession IDs, coverage, identity, and E-values match the BLAST report.
- [ ] Keep the README honest about the source and method.
- [ ] Push the four files to a **public** GitHub repository and submit its URL.
