Human HBB Gene: Database Search and Annotation

1. Project Overview

This project involves the identification and annotation of the human Hemoglobin Subunit Beta (HBB) gene using the NCBI nucleotide database and BLASTN.

The objective was to compare a query DNA sequence with publicly available nucleotide sequences and interpret the resulting sequence similarities.

2. Tools and Database Used

* Database: NCBI Nucleotide (nt)
* Tool: NCBI BLAST
* Program: BLASTN
* Query accession: NM_000518.5
* Organism: Homo sapiens
* Molecule type: mRNA
* Query length: 628 bp

3. BLAST Search Parameters

Parameter	Value
Program	BLASTN
Word size	28
Expect value	0.05
Hitlist size	100
Match/Mismatch	1 / -2
Gap costs	0, 2.5
Low complexity filter	Enabled
Genetic code	1

4. Methodology

1. Obtained the human HBB query sequence.
2. Opened the NCBI BLAST nucleotide search tool.
3. Submitted the query sequence for BLASTN analysis.
4. Examined the resulting sequence matches.
5. Downloaded the alignment and hit table files.
6. Examined selected GenBank records to collect biological annotation information.
7. Interpreted the sequence similarities and prepared an annotation table.

5. Results and Interpretation

The BLAST search identified highly similar nucleotide sequences associated with the human beta-globin gene.

The top self-match showed 100% sequence identity and an E-value of 0.0.

Other highly similar matches included human beta-globin mRNA records. These results support the identification of the query sequence as the HBB gene transcript.

6. Files Included

* K9S9YYR7014-Alignment.txt – Detailed BLAST alignment output.
* K9S9YYR7014-Alignment-HitTable.csv – Tabular BLAST results.
* annotation_table.csv – Biological annotation of selected matching sequences.

7. Conclusion

The NCBI BLASTN analysis successfully identified highly similar sequences corresponding to the human HBB gene.

The alignment results and GenBank records provided information about sequence identity, query coverage, accession numbers and gene annotation.

8. References

* NCBI BLAST: https://blast.ncbi.nlm.nih.gov/Blast.cgi
* NCBI Nucleotide: https://www.ncbi.nlm.nih.gov/nuccore/
* NCBI GenBank: https://www.ncbi.nlm.nih.gov/genbank/
  
