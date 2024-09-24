This section shows how to look up a single k-mer.


```python
from oxli import KmerCountTable

kct = KmerCountTable(ksize=3)
kct.count("AAA")  # Count 'AAA'
kct.count("TTT")  # Count 'TTT'
kct.count("AAT")  # Count 'AAT'
kct.count("GGG")  # Count 'GGG'
kct.count("GGG")  # Count again.
```

```python
# Get kmer
kct.get('AAA')
>>> 2

# Get hash of AAA/TTT
kct.hash_kmer('AAA')
>>> 10679328328772601858

# Get count using hash
kct.get_hash(10679328328772601858) # Hash of 'AAA'
>>> 2

# Index as for Python dict
kct['AAA']
>>> 2
```
