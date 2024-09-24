This section explains how to handle bad k-mers during counting.


## Handling bad k-mers in DNA sequence

Create empty table:

```python
# New KmerCountTable object that will count 31-mers
kct = oxli.KmerCountTable(ksize=31)
```

You can fail on bad k-mers:

```python
kct.consume('XXXCGGAGGAAGCAAGAACAAAATATTTTTTCATGGG', allow_bad_kmers=False)

>>>
Traceback (most recent call last):
...
ValueError: bad k-mer encountered at position 0
```

or skip them without raising an error (which is the default):

```python
kct.consume('XXXCGGAGGAAGCAAGAACAAAATATTTTTTCATGGG', allow_bad_kmers=True)
#4

```

If you tolerate non-DNA characters with `allow_bad_kmers=True`, then all of the valid k-mers will be counted, and all of the bad k-mers will be skipped:

```python
kct.get("CGGAGGAAGCAAGAACAAAATATTTTTTCAT")
#2

kct.get("AGGAAGCAAGAACAAAATATTTTTTCATGGG")
#1

```


