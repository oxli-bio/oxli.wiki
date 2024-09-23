Filter `KmerCountTable` objects on min or max kmer abundance.

```python
# Drop all records with counts > 2
kmer_table.mincut(2)

# Drop all records with counts > 5
kmer_table.maxcut(5)