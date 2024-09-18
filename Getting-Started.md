# Getting Started

This page provides a quick guide to getting started with the Oxli Python API.

```python
# Import oxli
import oxli 

# Create new count table
kct = oxli.KmerCountTable(ksize=4) # Count 4-mers

# Add single kmer with count()
kct.count("AAAA")
#>>> 1

# Increment count
kct.count("AAAA")
#>>> 2

# Forward and Reverse compliment counted together
kct.count("TTTT")
#>>> 3

# Add many kmers from a longer sequence with consume
kct.consume("GGGGGGGGGG") # 7 x 4-mers of 'GGGG'
```

Lookup counts by kmer
```python
# Retrieve kmer counts
kct.get('GGGG') # Count for GGGG/CCCC
#>>> 7
kct.get('AAAA') #Count for AAAA/TTTT
#>>> 3
```

Extracting kmers from files.

```python
# Screed for FASTA/FASTQ parsing
import screed

# Create new table
counts = oxli.KmerCountTable(ksize=4)

# Read fasta records and extract kmers
for record in screed.open('example.fa'):
    counts.consume(record.sequence)
```