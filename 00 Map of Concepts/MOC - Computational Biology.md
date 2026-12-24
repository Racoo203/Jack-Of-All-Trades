---
subject: Computational Biology
type: MOC
course_code: BT1013
course_name_es: "Biología computacional"
domain: Computer Science & Data Engineering
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - biology
  - computational-biology
---
> [!note] One-page overview
> A foundations course in molecular biology with R. The biology is summarised here and has no notes of its own. The links go to the statistics and algorithms that are already in the vault.

## Concept narrative

A genome is a long text over four letters, and the course treats it as one. Reading, counting, comparing and grouping sequences is enough to answer real questions: how similar two viruses are, which one came first, and which species it may have come from.

The biology says what the text means. DNA is **transcribed** to RNA and RNA is **translated** to protein, three letters (a codon) for each amino acid. There are $4^3=64$ codons for 20 amino acids and the stop signal, so several codons mean the same, and some mutations change nothing in the protein.

## Concept map

### Molecular biology
- **DNA**: a double helix of A, C, G and T. A pairs with T, and C with G. The strands run in opposite directions, so the other strand is read as the **reverse complement**
- **RNA**: one strand, with U instead of T
- **Gene**: a segment that codes for a protein or an RNA. A coding region starts at ATG and ends at TAA, TAG or TGA. **Genome**: all the genetic material, with the regulatory and non-coding parts too
- **Virus**: a genome of DNA or RNA in a protein capsid, which needs a cell to reproduce. The genome of SARS-CoV-2 is RNA, of about 30,000 bases, and in the databases it is written with T

### R
- Vectors hold a single class (mixing classes converts them all). Then come factors, matrices, arrays, data frames and lists
- `sd()` and `var()` divide by $n-1$

### Biological databases
- **Nucleotides**: NCBI GenBank, EMBL, DDBJ. **Proteins**: UniProt, PDB. **Pathways**: KEGG. **Genetic diseases**: OMIM. **Articles**: PubMed
- **FASTA**: a line that starts with `>` and has the name, and then the sequence. One file can have many

### Comparing sequences
- **Alignment**: put gaps so that the letters coincide as much as possible. The best global alignment is found with [[Dynamic programming]] (Needleman-Wunsch):
<!-- ADDED: canonical, not in source notes -->
$$
D_{i,j}=\max\{\,D_{i-1,j-1}+s(a_i,b_j),\;D_{i-1,j}-g,\;D_{i,j-1}-g\,\}
$$
- **Distance**: the fraction $p$ of positions that differ. It falls short when a position has changed twice. The Jukes-Cantor correction is $d=-\frac34\ln\left(1-\frac43p\right)$
- **Phylogenetic tree**: group by distance. With average linkage it is a [[Hierarchical Cluster Analysis]] (UPGMA), and it assumes that all the branches evolve at the same rate. Neighbour-joining does not

### Gene expression and mutations
- Normalise, filter, and test each gene ([[Two-Sample t-Test]]). With 20,000 genes at 5%, a thousand come out by chance alone, so the p-values have to be corrected

### Challenge: where does SARS-CoV-2 come from?
- Download the genomes, compare length and base composition, align, build the tree, and interpret which species or variants are close

## Key dependency chains

```text
DNA -> transcription -> RNA -> translation (codons) -> protein
database -> FASTA -> alignment -> distance matrix -> hierarchical clustering -> phylogenetic tree
```

## Exam focus

- **From DNA to protein**, with the coding strand `ATGGCCTTTTAA`: RNA `AUGGCCUUUUAA`, protein Met-Ala-Phe and stop. Reverse complement `TTAAAAGGCCAT`. GC content 33%.
- **Classic mistake**: to transcribe, change T for U only if the strand is the *coding* one. From the template strand, take the reverse complement first.
- **Alignment** of `GATTACA` and `GTTACA` with $+1$, $-1$ and gap $-1$: one gap and six matches, score 5.
- **Distance**: with $p=0.10$, Jukes-Cantor gives $0.107$.

A complete function for the class exercises:

```r
reverse_complement <- function(dna) {
  bases <- rev(strsplit(toupper(dna), "")[[1]])
  paste(chartr("ACGT", "TGCA", bases), collapse = "")
}
reverse_complement("ATGGCCTTTTAA")   # "TTAAAAGGCCAT"
```

## Open questions

- [ ] The notebook of class 4 says that `T` in R is for Student's t test. It is short for `TRUE`, and the test is `t.test()`. The advice to not use `T` as a name is still good.
- [ ] Gene expression and mutations are in the list of contents, but there is no activity about them. Were they taught?

## Glossary (ES → EN)

| Español | English |
|---|---|
| ADN, ARN | DNA, RNA |
| hebra directa, hebra complementaria | forward strand, complementary strand |
| codón de paro | stop codon |
| alineamiento de secuencias | sequence alignment |
| árbol filogenético | phylogenetic tree |
| base de datos biológica | biological database |
