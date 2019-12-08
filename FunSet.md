### Perform enrichment analysis, semantic similarity calculations, and other basic analyses using Gene Ontology with GOUtil v0.3.
## The following inputs are needed before running the GOUtil v0.3.
* edgeList.txt
1. GO annotation input file downloaded from [Gene Ontology](http://purl.obolibrary.org/obo/go.obo)
```bach
wget http://purl.obolibrary.org/obo/go.obo
```
2. Gene Ontology graph is a list of child-parent directed edges made by buildEdgeList.py script from GOUtil.
```python
python ./buildEdgeList.py go.obo biological_process edgeList.txt
```
3. Get Gene Ontology Annotation (GOA) Database for _Staphylococcus aureus_
```batch
wget ftp://ftp.ebi.ac.uk/pub/databases/GO/goa/UNIPROT/
```
* output.txt
```python
python2.7 ./extractAnnotations.py goa_uniprot_all.gaf P IEA,ND,RCA symbol output
```