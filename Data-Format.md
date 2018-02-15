This wiki is intended to describe the naming convention of the data format.

We define `M` and `N` as the number of rows and the number of columns respectively in the expression matrix.

# Global attributes
`title` a string label identifiying the data containing in the loom file

# Row attributes
- `gene_symbol` an M array of type string storing the symbols of the genes
- `fb_gb_id` an M array of type string storing the Flybase identifiers of the genes
- `hg_orthologous` an M array of type string storing the gene symbols of the Human orthologous
- `mm_orthologous` an M array of type string storing the gene symbols of the Fly orthologous
- `regulons` an M-by-X matrix of type string where X is the number of regulons inferred by SCENIC. This is used to store the genes present in each of the regulons.
- `markers` an M-by-X matrix of type string where X is the number clusters found across all the analysis.
- `gene_sets` an M-by-X matrix of type string where X is the number of external gene sets.

# Column attributes
- `coordinates` an M-by-N matrix of type float. This is used to stored the coordinates of the cells in a 2-dimensional space.
- `cell_id` an N array of type string storing the cell ids
- `regulons_auc` an M-by-N matrix of type float. This is used to stored the AUC values computed by scoring each regulon on the cells with AUCell.
- `annotation`
- `n_umi` an N array of type integer storing the number of UMIs per cell
- `n_gene` an N array of type integer storing the number of genes per cell
- `age` an N array of type integer storing the age of the Fly whose the cell is coming from
- `replicate` an N array of type integer storing the replicate information of the cell
- `sex` an N array of type boolean storing the sex of the Fly whose the cell is coming from
- `genotype` an N array of type string storing the genotype of the Fly whose the cell is coming from