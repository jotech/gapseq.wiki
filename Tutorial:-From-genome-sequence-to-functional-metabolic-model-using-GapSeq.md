### Input files

- genome sequeunce in fasta or gz-compressed fasta (Example: myb71.fna)
- growth medium in a tab separated text table (Example: dat/media/TSBmed.csv)

### 1. Predict metabolic capabilities (reactions and pathways)
`gapseq.sh -b 200 -p all myb71.fna`

### 2. Predict transporters
`transporter.sh myb71.fna`

### 3. Construct a draft metabolic network
`Rscript ../src/generate_GSdraft.R -r myb71-all-blast.tbl -t "myb71-all-Reactions.lst,myb71-Transporter.lst" -c myb71.fna -b 200`

Note: The command will automatically predict the Gram-staining of the organisms. Therefore, the external programs usearch (v.11), bedtools (v2.26.0), and barrnap (version 0.9) are required. If you already know the Gram staining use the flag `-g pos|neg`.

### 4. Gapfill model assuming the medium provided
`Rscript gf.suite.R -m myb71.RDS -n dat/media/TSBmed.csv -f dat/full.model.RDS -c myb71-rxnWeights.RDS -b 50`

### Relevant output files:
- myb71.RDS-gapfilled.RDS - R-object of the sybil modelorg
- myb71.RDS-gapfilled.rxnlst - space-separated list of gapfilled reactions
- myb71.RDS-gapfilled.without.seq.rxnlst - space-separated list of gapfilled reactions, which had no significant blast hit for an associated enzyme