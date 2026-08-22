# NLR-Annotator

*EuchroGene NLR-Annotator v3.0, for EuchroGene members.*

Discovers nucleotide-binding leucine-rich repeat (NLR) immune receptor loci in a plant genome assembly, builds gene models at the loci that carry an intact motif chain, and reconstructs their phylogeny. Loci are annotated with [NLR-Annotator](https://doi.org/10.1104/pp.19.01273), which detects conserved NLR amino acid motifs in all six reading frames. Gene structures are then resolved by protein-to-genome spliced alignment with [miniprot](https://doi.org/10.1093/bioinformatics/btad014), open reading frames are scored for integrity, domains are scanned with HMMER against Pfam, and the NB-ARC domains of the intact proteins are trimmed with [ClipKIT](https://doi.org/10.1371/journal.pbio.3001007) and fed to [FastTree](https://doi.org/10.1371/journal.pone.0009490).

NLR-Annotator delimits loci by motif chains, not by gene structure, so its `complete` call is treated as a candidate filter only. The intact verdict is made on the predicted protein: a complete open reading frame, no frameshift, no truncation at the window boundary, and a detectable NB-ARC domain. [RefPlantNLR](https://doi.org/10.1371/journal.pbio.3001124) ships inside the image as the baseline evidence set, and NLRs from a close relative can be added on top of it, or built from that relative's proteome, transcripts or annotated genome in the same run.

---

## Installation

**0. Install EG_tools**

```bash
wget https://github.com/euchrogene/EG_tools/raw/main/EG_tools
chmod 777 EG_tools
sudo mv EG_tools /usr/bin
```

**1. Remove an earlier version (skip on a first install)**

An earlier release installs its own executable and its own image tag, so both
stay behind after an upgrade. Remove them before installing, otherwise the old
executable keeps answering on the PATH and the old image keeps occupying disk.

```bash
# what is installed now
EG_tools
sudo docker images | grep nlr-annotator

# remove the earlier release (adjust the version to what is installed)
sudo EG_tools uninstall -t NLR-Annotator_v.2.0 -i managene7/nlr-annotator:v.2.0

# confirm the old executable is gone
which NLR-Annotator_v.2.0 || echo "removed"
```

Rebuilding onto the same tag leaves the previous image behind as an untagged
layer. Those are safe to drop once nothing else needs them:

```bash
sudo docker image prune -f
```

**2. Install**

```bash
sudo EG_tools install \
    -r https://github.com/euchrogene/NLR-Annotator.git \
    -d NLR-Annotator \
    -e NLR-Annotator_v.3.0 \
    -m "NLR immune receptor annotation, gene modelling and phylogeny"
```

**3. Display installed software**

```bash
EG_tools
```

**4. Show help contents**

```bash
NLR-Annotator_v.3.0
```

**5. Uninstall**

```bash
sudo EG_tools uninstall -t NLR-Annotator_v.3.0 -i managene7/nlr-annotator:v.3.0
sudo docker image prune -f
```

Docker image: `managene7/nlr-annotator:v.3.0`

---

## Quick Start

Annotate, model genes against the built-in RefPlantNLR set, and build the phylogeny from the predicted NB-ARC domains:

```bash
NLR-Annotator_v.3.0 \
    -input ./genome.fa \
    -species "Vaccinium ashei" \
    -phylo_source protein \
    -threads 32 \
    -output ./NLR_results
```

Add NLRs from a close relative, built on the fly from whatever data that relative has:

```bash
NLR-Annotator_v.3.0 \
    -input ./genome.fa \
    -species "Vaccinium ashei" \
    -relatives ./V_corymbosum.fa::./geneModels.gff,./hq_isoforms.fasta \
    -phylo_source protein \
    -threads 32
```

Build the close-relative evidence set once and reuse it. No target genome is needed in this mode:

```bash
NLR-Annotator_v.3.0 \
    -evidence_only yes \
    -relatives ./V_corymbosum.fa::./geneModels.gff \
    -output ./vaccinium_evidence

NLR-Annotator_v.3.0 \
    -input ./genome.fa \
    -proteins ./vaccinium_evidence/nlr_annotation_NLR.relative_evidence.faa \
    -phylo_source protein
```

Annotation only, no gene models and no tree:

```bash
NLR-Annotator_v.3.0 \
    -input ./genome.fa \
    -gene_prediction no \
    -skip_phylogeny yes
```

---

## Inputs

| Input | Required | Notes |
| --- | --- | --- |
| `-input` | Yes | Genome assembly in FASTA format (`.fa`, `.fasta`, `.fna`). Not needed with `-evidence_only yes`. |
| `-species` | No | Organism name for the report and the Methods text, for example `"Vaccinium ashei"`. Without it the Methods refers to the assembly by file name, which is not enough for a manuscript. |
| `-proteins` | No | Extra NLR proteins used as gene-modelling evidence. Added on top of the built-in RefPlantNLR set, not in place of it. |
| `-relatives` | No | Sources to build a species-specific evidence set from. Comma separated. Each entry is a proteome FASTA, a transcript or CDS FASTA, or a `genome.fa::annotation.gff3` pair. Protein and nucleotide FASTA are told apart from residue composition. |

The image carries RefPlantNLR, the NB-ARC, TIR, RPW8 and LRR Pfam profiles, and both container workers, so nothing beyond the genome is required for a first run.

---

## Outputs

```
NLR-Annotator_v.3.0_Results/
├── ANALYSIS_REPORT.html                  report with tables, figures and a Methods section
├── RUN_SPEC.json                         parameters, input checksum, resolved model, tool versions
├── tool_versions.json                    versions queried inside the container at run time
├── <base>_NLR.gff                        NLR locus annotation, GFF3
├── <base>_NLR.txt                        tabular annotation with the locus status column
├── <base>_NLR.bed                        locus coordinates, BED
├── <base>_NLR.motifs.bed                 per-motif coordinates, BED
├── <base>_NLR.nbarc.fa                   NB-ARC motif alignment written by NLR-Annotator
├── <base>_NLR.loci.fa                    locus sequences with flanking region
├── <base>_NLR.relative_evidence.faa      NLR proteins built from -relatives, reusable with -proteins
├── <base>_NLR.relative_evidence.json     how that evidence set was built
├── <base>_NLR.genes.gff3                 all gene models, genome coordinates
├── <base>_NLR.intact.gff3                intact gene models only
├── <base>_NLR.cds.fna                    CDS of all gene models
├── <base>_NLR.pep.faa                    proteins of all gene models
├── <base>_NLR.intact.cds.fna             CDS of the intact gene models
├── <base>_NLR.intact.pep.faa             proteins of the intact gene models
├── <base>_NLR.genes.tsv                  per-model QC, identity, coverage, domains, NLR class
├── <base>_NLR.genes.json                 gene modelling summary
├── <base>_NLR.miniprot.gff3              raw miniprot alignments, window coordinates
├── <base>_NLR.domains.domtbl             HMMER domain table
├── <base>_NLR.windows.fa                 padded locus windows used for gene modelling
├── <base>_NLR.nbarc.protein.fa           NB-ARC domains of the intact proteins
├── <base>_NLR.nbarc.protein.aln          NB-ARC alignment from hmmalign
├── <base>_NLR.trimmed.aln                trimmed alignment (ClipKIT)
├── <base>_NLR.tree                       phylogenetic tree, Newick, with SH-like local supports
├── <base>_NLR.fasttree.log               FastTree run log
├── <base>_NLR.JBrowse2.sorted.gff3.gz    JBrowse2 GFF3Tabix track for the loci, with .tbi
├── <base>_NLR.genes.JBrowse2.sorted.gff3.gz  JBrowse2 GFF3Tabix track for the intact models
├── <base>_NLR.JBrowse2.bb                JBrowse2 BigBed track, loci
└── <base>_NLR.JBrowse2.motifs.bb         JBrowse2 BigBed track, motifs
```

Use `<base>_NLR.intact.pep.faa` and `<base>_NLR.intact.gff3` downstream, `<base>_NLR.genes.tsv` to inspect why a model was or was not called intact, and `<base>_NLR.tree` for tree display.

---

## Key Options

| Option | Default | Purpose |
| --- | --- | --- |
| `-output` | `NLR-Annotator_v.3.0_Results` | Results folder. |
| `-gff` | `<base>_NLR.gff` | Name of the GFF3 output. It also sets the `<base>` that every other output file is named from. `-tabular`, `-bed`, `-motif_bed`, `-nbarc_aln` and `-nlr_fasta` rename the individual NLR-Annotator outputs. |
| `-threads` | `32` | CPU threads. |
| `-max_memory` | `32g` | JVM heap for NLR-Annotator. |
| `-flanking` | `3000` | Flanking bp added to the locus FASTA written by NLR-Annotator. |
| `-seq_per_thread` | `1000` | Sequences handed to each NLR-Annotator thread. |
| `-gene_prediction` | `auto` | `auto` runs gene modelling when a protein set is available. `yes`, `no`. |
| `-intact_only` | `yes` | Model only loci NLR-Annotator calls complete. `no` models every locus. |
| `-add_reference` | `yes` | Include the built-in RefPlantNLR set alongside `-proteins`. |
| `-locus_pad` | `10000` | Flanking bp added to each locus before alignment. Overlapping windows are merged, so a tandem array is modelled as one target. |
| `-max_intron` | `10000` | Maximum intron for miniprot (`-G`). |
| `-miniprot_outs` | `0.5` | miniprot `--outs`. The miniprot default of `0.99` keeps only the single best locus per query and misses paralogues. |
| `-miniprot_outc` | `0.3` | miniprot `--outc`, minimum fraction of the query aligned. |
| `-min_identity` | `0.4` | Minimum amino acid identity to keep a gene model. |
| `-min_coverage` | `0.5` | Minimum coverage of the evidence protein to keep a gene model. |
| `-domain_evalue` | `1e-5` | HMMER E-value cutoff for the domain scan. |
| `-evidence_only` | `no` | Build the close-relative evidence set and stop. |
| `-evidence_min_aa` | `300` | Shortest protein or reading frame considered when building that set. |
| `-evidence_cluster` | `0.98` | Redundancy reduction identity for that set. `0` disables it. |
| `-phylo_source` | `nbarc` | `protein` uses the NB-ARC domains of the predicted proteins, `nbarc` the NLR-Annotator motif alignment, `locus` the full-length loci. |
| `-tree_model` | `auto` | `auto` resolves to `lg` for the two amino acid routes and `gtr` for `locus`. Protein models `lg`, `wag`, `jtt`; nucleotide models `gtr`, `jc`. |
| `-clipkit_mode` | `smart-gap` | ClipKIT trimming mode. |
| `-mafft_strategy` | `auto` | MAFFT strategy, `locus` route only. `linsi`, `ginsi`, `einsi`. |
| `-skip_phylogeny` | `no` | Annotate and model genes without building a tree. |

---

## Notes

**Which phylogeny route.** `protein` is the one to use when gene models exist: the NB-ARC domain is excised from each intact predicted protein and aligned to the profile with `hmmalign`, which is what NLR phylogenetics normally does. `nbarc` needs no gene models and works straight from the motif alignment. `locus` compares full-length loci as nucleotides and is the only route where a nucleotide substitution model applies. The pipeline rejects a nucleotide model on an amino acid route, and the reverse, rather than producing a meaningless tree.

**Evidence proteins decide the gene models.** RefPlantNLR is taxonomically broad but NLRs evolve fast, and miniprot is not built for distant homologues. Against a distant reference the NB-ARC core still models well while the N-terminal and leucine-rich repeat boundaries do not. The report gives the median identity of the intact models to their evidence protein and flags anything below roughly 60 percent. If that flag appears, add NLRs from a closer relative with `-relatives` or `-proteins` and rerun.

**Locus padding.** NLR-Annotator marks the motif span, which sits inside the gene rather than spanning it, so the window has to be wider than the locus. The report counts models that reach the window edge; if that count is high, raise `-locus_pad`.

**Gene models are not curated.** They come from automated spliced alignment. `<base>_NLR.genes.tsv` records identity, coverage, frameshifts, internal stop codons, edge truncation and the domain content of every model, including those that failed the intact test.

---

## Citation

> Steuernagel B, Witek K, Krattinger SG, et al. (2020) The NLR-Annotator tool enables annotation of the intracellular immune receptor repertoire. *Plant Physiology* 183: 468-482.

> Li H (2023) Protein-to-genome alignment with miniprot. *Bioinformatics* 39: btad014.

> Eddy SR (2011) Accelerated profile HMM searches. *PLoS Computational Biology* 7: e1002195.

> Mistry J, Chuguransky S, Williams L, et al. (2021) Pfam: the protein families database in 2021. *Nucleic Acids Research* 49: D412-D419.

> Kourelis J, Sakai T, Adachi H, Kamoun S (2021) RefPlantNLR is a comprehensive collection of experimentally validated plant disease resistance proteins from the NLR family. *PLoS Biology* 19: e3001124.

> Fu L, Niu B, Zhu Z, Wu S, Li W (2012) CD-HIT: accelerated for clustering the next-generation sequencing data. *Bioinformatics* 28: 3150-3152. (used when a close-relative evidence set is built)

> Steenwyk JL, Buida TJ III, Li Y, Shen XX, Rokas A (2020) ClipKIT: a multiple sequence alignment trimming software for accurate phylogenomic inference. *PLoS Biology* 18: e3001007.

> Price MN, Dehal PS, Arkin AP (2010) FastTree 2: approximately maximum-likelihood trees for large alignments. *PLoS ONE* 5: e9490.

> Shimodaira H, Hasegawa M (1999) Multiple comparisons of log-likelihoods with applications to phylogenetic inference. *Molecular Biology and Evolution* 16: 1114-1116.

> Le SQ, Gascuel O (2008) An improved general amino acid replacement matrix. *Molecular Biology and Evolution* 25: 1307-1320. (used with the `lg` model)

> Whelan S, Goldman N (2001) A general empirical model of protein evolution derived from multiple protein families using a maximum-likelihood approach. *Molecular Biology and Evolution* 18: 691-699. (used with the `wag` model)

> Jones DT, Taylor WR, Thornton JM (1992) The rapid generation of mutation data matrices from protein sequences. *CABIOS* 8: 275-282. (used with the `jtt` model)

> Quinlan AR, Hall IM (2010) BEDTools: a flexible suite of utilities for comparing genomic features. *Bioinformatics* 26: 841-842. (used with `-phylo_source locus`)

> Katoh K, Standley DM (2013) MAFFT multiple sequence alignment software version 7. *Molecular Biology and Evolution* 30: 772-780. (used with `-phylo_source locus`)

> Li H, Handsaker B, Wysoker A, et al. (2009) The Sequence Alignment/Map format and SAMtools. *Bioinformatics* 25: 2078-2079.

> Kent WJ, Zweig AS, Barber G, Hinrichs AS, Karolchik D (2010) BigWig and BigBed: enabling browsing of large distributed datasets. *Bioinformatics* 26: 2204-2207.

> Letunic I, Bork P (2021) Interactive Tree Of Life (iTOL) v5: an online tool for phylogenetic tree display and annotation. *Nucleic Acids Research* 49: W293-W296.

> EuchroGene NLR-Annotator Pipeline v3.0 (2026). EuchroGene, LLC.

RefPlantNLR is redistributed inside the image under CC-BY-4.0; the attribution shipped with it is at `/opt/nlr-db/ATTRIBUTION.txt`.

The Methods section inside the HTML report is generated from the actual run settings and from the tool versions queried at run time, ready to copy into a manuscript.

**Support:** bioinformatics@euchrogene.com
