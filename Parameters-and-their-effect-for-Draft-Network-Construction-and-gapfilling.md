![](https://raw.githubusercontent.com/jotech/gapseq/85f66edc1d955c2c124daaaec338301d7e253a89/docs/rxn_weights_scheme.png)

Parameters `l`, `u` and `a` are passed to the script for draft model reconstruction (src/generate_GSdraft.R) and candidate reaction calculation (src/get_candRxnTable.R). In both scripts a table of reactions weights are calculated based on the bitscores obtained from running `./gapseq.sh` and the following parameters:
* `l` - Reactions with an associated bitscore equal or lower than `l` are considered as reactions without any sequence evidence and are assigned the maximum reaction weight `w_max` (currently fixed to `100`). 
* `u` - Reactions with an associated bitscore equal or above `u` are considered reactions with the maximum sequence evidence. If `src/generate_GSdraft.R` is used, those reactions are directly added to the draft metabolic network. If `src/get_candRxnTable.R` is used, those reactions are assigned the minimum reaction weight `w_min` (currently fixed to `0.005`).
* `a` - Exponent coefficient for the curve shape between `l` and `u` (see graph).

The parameter `b` is passed to the gapfilling script (gf.suite.R).
* `b` - This parameter denotes the bitscore threshold above which reactions are considered as core candidate reactions for gapfilling. Those reactions are considered for the gapfilling steps 1 (enabling growth), 2/2b (Biomass component biosynthesis gapfilling), 3 (alternative engergy sources gapgilling), and 4 (potential metabolic (by)-products). 