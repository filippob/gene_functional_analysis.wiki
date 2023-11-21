The script `r_scripts/support_scripts/get_Genes_From_SNP.R` uses the *R* package `biomaRt` and `ensembl` database to retrieve gene names/symbols (+ ensembl gene ID, entrez gene ID, start and end position) corresponding to the **input list of SNPs**.

To use `get_Genes_From_SNP.R` you need to open it and modify the configuration parameters (or provide an analogous external `config.r` file):

- <u>species</u>: e.g. *human*, *sheep* etc. (no hard rules on format, this is used as a **label**)
- <u>basefolder</u>: path to project folder (other paths and filenames are constructed relative to this base folder)
- <u>inpfile</u>: name/path to input file
- <u>outfile</u>: name/path to output file
- <u>biomart_db</u>: usually **"ensembl"** (other possible values include: *genes*, *snps*, *regulation*)
- <u>mirror_db</u>: mirror to connect to in case the default `www.ensembl.org` is out of service (e.g. `uswest.ensembl.org`)
- <u>ensembl_genome</u>: the species database to use (e.g. `hsapiens_gene_ensembl`, `oaries_gene_ensembl`, `btaurus_gene_ensembl`) \[**important**: it specifies the species genome used for the analysis\]
- <u>window</u>: window, in bps, around SNPs, where to look for genes (e.g. window = 50000 $\rightarrow$ looking for genes in [SNP-50kb, SNP+50kb]) \[**important**: it specifies the interval around SNPs where genes are searched\]

