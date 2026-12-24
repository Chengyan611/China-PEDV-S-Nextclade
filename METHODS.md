# Methods · 2026 update

中国 PEDV S 基因分型数据集更新至 2026 年。去除重复序列、明确标注的实验室传代株及疫苗或减毒株，以 AJ1102（JX188454.1）为参考序列。手动置根将 G2 型与 S-INDEL、G1 型分开。

The 2026 update covers PEDV spike sequences sampled in China. Duplicate sequences and clearly identified laboratory passage, vaccine and attenuated strains were excluded. The tree is manually rooted to separate G2 from S-INDEL and G1. AJ1102 (JX188454.1) provides the 4,158 nt S reference.

## Selection

Of 9,920 downloaded records, 5,912 had China as their geographic source. Matching GenBank and FASTA sequences yielded 2,484 annotated S coding regions passing length (3,900–4,300 nt), reading frame, start, end and internal stop checks. We excluded 83 records with passage evidence and 3 vaccine or attenuated records. Ambiguous names or cell culture mentions alone did not establish passage history. We collapsed 248 redundant complete S records and one additional match after trimming to keep paired alignments comparable.

## Tree and coordinates

MAFFT protein alignment and codon back-translation preserved the reading frame. The tree used 4,167 nt after terminal stop removal and trimAl filtering at 10% minimum occupancy. The supplied tree was rooted manually. The full alignment projected onto AJ1102, with terminal stop restored, supplied 4,158 reference positions for Augur 32.0.0 ancestral reconstruction, translation and export.

Labels propagate from defining nodes down to descendant tips. A nested definition takes precedence. These operational labels need not each form an exclusive monophyletic group.

| Label | Defining node |
|---|---|
| S-INDEL | NODE_00001 |
| G1a | NODE_00012 |
| G1b | NODE_00026 |
| G2a | NODE_00285 |
| G2b | NODE_00766 |
| G2c | NODE_00943 |

## Dates

Augur KDE used dated tips with quarterly pivots. Undated tips have zero weight. The tree uses genetic divergence for display. Internal date summaries are not inferred transmission dates. No systematic recombination exclusion was applied. Earlier build scripts and dated archives document historical versions.
