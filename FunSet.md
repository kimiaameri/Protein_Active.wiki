### Perform enrichment analysis, semantic similarity calculations, and other basic analyses using Gene Ontology with GOUtil v0.3.
## The following inputs are needed before running the GOUtil v0.3.
1. edgeList.txt
* GO annotation input file downloaded from [Gene Ontology](http://purl.obolibrary.org/obo/go.obo)
```bach
wget http://purl.obolibrary.org/obo/go.obo
```
* Gene Ontology graph is a list of child-parent directed edges made by buildEdgeList.py script from GOUtil.
```python
python ./buildEdgeList.py go.obo biological_process edgeList.txt
```
* Get Gene Ontology Annotation (GOA) Database for _Staphylococcus aureus_
```batch
wget ftp://ftp.ebi.ac.uk/pub/databases/GO/goa/UNIPROT/
```
2. output.txt
```python
python2.7 ./extractAnnotations.py goa_uniprot_all.gaf P IEA,ND,RCA symbol output
```
3. background.txt
#### Mapping ids from GOA with uniprot for _Staphylococcus aureus_
#### [GOUtil](https://github.com/kimiaameri/Protein_Active/blob/master/Source/GOUtil.R)
```R
Rscript GOUtil.R
```
4. target.txt
#### This file contain GOA ids for genes that considered significant based on Chi-Square test 
#### [Chi-Squared test](https://github.com/kimiaameri/Protein_Active/blob/master/Source/chi_test.R)