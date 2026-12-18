# Level 2 Bioinformatics Assignment: 16S rRNA Sequence Similarity Search Using NCBI BLAST

## 1. Aim
To search a public nucleotide database using a query 16S rRNA sequence, record the search parameters, examine the sequence matches, and prepare an annotation table of the best hits.

## 2. Introduction
BLAST (Basic Local Alignment Search Tool) is used to compare a nucleotide or protein query sequence against sequences stored in a database. It identifies regions of local similarity and ranks matches using alignment scores and statistical significance.

The 16S ribosomal RNA (16S rRNA) gene is commonly used in bacterial identification and comparison because it is present in bacteria and contains both conserved and variable regions. However, closely related bacterial species can have highly similar 16S rRNA sequences. Therefore, 16S rRNA similarity is useful for preliminary identification but may not always provide definitive species-level identification.

## 3. Query sequence details

| Field | Information |
|---|---|
| Organism | *Escherichia coli* strain U 5/41 |
| Gene | 16S ribosomal RNA |
| NCBI accession | [NR_024570.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_024570.1) |
| Query length | 1,450 bp |
| Sequence type | Nucleotide |
| Database searched | `rRNA_typestrains/16S_ribosomal_RNA` |

The query was entered using its NCBI accession number rather than manually copying the nucleotide sequence.

## 4. Tools and database
- **NCBI BLASTN:** nucleotide-versus-nucleotide sequence similarity search.
- **Megablast:** optimized for finding highly similar nucleotide sequences.
- **NCBI 16S rRNA type-strain database:** used as the search database.
- **NCBI Nucleotide/RefSeq:** source of the query reference sequence.

## 5. Search parameters

| Parameter | Value |
|---|---|
| Search RID | `JA950PJU016` |
| Program | BLASTN |
| Algorithm | Megablast |
| Database | `rRNA_typestrains/16S_ribosomal_RNA` |
| Query accession | `NR_024570.1` |
| Query length | 1,450 bp |
| Organism filter | None evident |
| Returned records in supplied hit table | 99 |
| Expect threshold | Not preserved in the exported Hit Table CSV |
| Maximum target sequence setting | Not preserved in the exported Hit Table CSV |

The exported Hit Table does not preserve every search-form setting. Unavailable settings are identified as such rather than being assumed. The saved BLAST result identifier is `JA950PJU016`.

## 6. Methodology
1. Opened the NCBI Nucleotide record for accession `NR_024570.1`.
2. Selected **Run BLAST** to compare the query against database sequences.
3. Selected the nucleotide BLAST search (BLASTN) and the 16S rRNA type-strain database.
4. Used the Megablast search mode to identify highly similar sequences.
5. Submitted the search and obtained the NCBI BLAST results page.
6. Downloaded the alignment Hit Table as a CSV file.
7. Processed the 99 returned records and retained the top 10 for the annotation table.
8. Calculated query coverage from the query start and end coordinates using:

   `Query coverage (%) = (Aligned query length / Total query length) × 100`

9. Interpreted the results using percent identity, query coverage, E-value and bit score.

## 7. Results: best matching sequences

The first result is the query sequence matching itself. This is an expected self-hit and confirms that the query record is represented in the searched database. The next hits show very high similarity to other *Escherichia* and *Shigella* 16S rRNA records.

| Rank | Accession | Organism / record annotation | Identity | Alignment (bp) | Query cover | E-value | Bit score |
|---:|---|---|---:|---:|---:|---:|---:|
| 1 | NR_024570.1 | Escherichia coli strain U 5/41 (query/reference) | 100.000% | 1450 | 100.00% | 0.0 | 2667 |
| 2 | NR_074902.1 | Escherichia fergusonii ATCC 35469 | 99.242% | 1452 | 100.00% | 0.0 | 2625 |
| 3 | NR_026331.1 | Shigella flexneri ATCC 29903 | 99.237% | 1442 | 99.31% | 0.0 | 2606 |
| 4 | NR_114042.1 | Escherichia coli NBRC 102203 | 99.233% | 1434 | 98.76% | 0.0 | 2597 |
| 5 | NR_104826.1 | Shigella sonnei CECT 4887 | 99.098% | 1441 | 99.24% | 0.0 | 2593 |
| 6 | NR_114079.1 | Escherichia fergusonii NBRC 102419 | 98.954% | 1434 | 98.76% | 0.0 | 2580 |
| 7 | NR_027549.1 | Escherichia fergusonii ATCC 35469 | 99.089% | 1427 | 98.28% | 0.0 | 2569 |
| 8 | NR_104901.1 | Shigella boydii strain P288 | 98.815% | 1434 | 98.76% | 0.0 | 2558 |
| 9 | NR_119109.1 | Pseudescherichia vulneris ATCC 33821 | 98.135% | 1448 | 99.72% | 0.0 | 2545 |
| 10 | NR_136472.1 | Escherichia marmotae HT073016 | 98.209% | 1452 | 100.00% | 0.0 | 2542 |

**Note:** Organism names were matched to the listed NCBI accession records. Numerical values are transcribed from the uploaded NCBI Hit Table CSV. Query coverage is calculated from the query start and end coordinates using the 1,450 bp query length. Alignment length can be slightly greater than query length when gaps or insertions are present.

## 8. Interpretation of BLAST parameters

- **Percent identity:** The percentage of identical nucleotides in the aligned region. Higher values indicate greater sequence similarity.
- **Query coverage:** The percentage of the query sequence included in the alignment. High coverage indicates that most of the query is represented in the match.
- **E-value:** The expected number of alignments with a similar score that could occur by chance in the database search. An E-value displayed as `0.0` indicates an extremely small value rounded to zero in the report; it does not mean the probability is literally zero.
- **Bit score:** A normalized alignment score. Higher bit scores indicate stronger alignments.
- **Alignment length:** The number of positions included in the local alignment.

## 9. Biological interpretation
The highest-ranked match was the query reference itself, *Escherichia coli* strain U 5/41 (NR_024570.1), with 100.000% identity, 1,450 bp alignment length, 100% query coverage, an E-value displayed as 0.0, and a bit score of 2667.

The next match was *Escherichia fergusonii* ATCC 35469 (NR_074902.1), with 99.242% identity and 100% query coverage. Other highly similar records included *Shigella flexneri*, another *E. coli* strain, *Shigella sonnei*, and other related enteric bacteria.

The high identity values, high query coverage and E-values displayed as 0.0 indicate strong sequence similarity among these 16S rRNA records. The matches to more than one named species demonstrate an important limitation of 16S rRNA-based identification: closely related members of the Enterobacteriaceae can have very similar 16S rRNA sequences. Therefore, these results should not be interpreted as proof that all listed organisms are the same species. Additional genetic markers or whole-genome analysis may be needed for confident species-level discrimination.

Because the query itself is a known *E. coli* reference sequence, this exercise is a database similarity-search and reference-verification exercise, not the identification of an unknown clinical or environmental isolate.

## 10. Conclusion
The NCBI BLASTN search successfully compared the 1,450 bp 16S rRNA reference sequence of *Escherichia coli* strain U 5/41 against the NCBI 16S rRNA type-strain database. The downloaded hit table contained 99 matches. The top hit was the query reference itself, followed by closely related *Escherichia* and *Shigella* sequences with high sequence identity and query coverage. The results demonstrate how BLAST can be used to retrieve and compare homologous nucleotide sequences, while also highlighting the need for caution when using a conserved gene such as 16S rRNA for species-level identification.

## 11. Files included in this repository
- `README.md` — assignment report and interpretation.
- `blast_hit_table_all_99.csv` — all 99 rows from the downloaded BLAST Hit Table, with column names added.
- `annotation_table_top10.csv` — annotation table for the top 10 matches.
- `search_parameters.txt` — recorded search details and BLAST RID.

## 12. References
1. NCBI Nucleotide. *Escherichia coli* strain U 5/41 16S ribosomal RNA, accession [NR_024570.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_024570.1).
2. National Center for Biotechnology Information. [BLAST: Basic Local Alignment Search Tool](https://blast.ncbi.nlm.nih.gov/Blast.cgi).
3. NCBI Nucleotide records: [NR_074902.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_074902.1), [NR_026331.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_026331.1), [NR_114042.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_114042.1), [NR_104826.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_104826.1), [NR_114079.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_114079.1), [NR_027549.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_027549.1), [NR_104901.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_104901.1), [NR_119109.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_119109.1), [NR_136472.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_136472.1), and [NR_025569.1](https://www.ncbi.nlm.nih.gov/nuccore/NR_025569.1).
4. Biopython documentation (background reference): https://biopython.org/

---
**Search result identifier:** `JA950PJU016`  
**Source of numerical result data:** NCBI BLAST Hit Table CSV supplied for this assignment.
