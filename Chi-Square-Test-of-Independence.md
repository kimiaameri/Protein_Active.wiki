## Chi-Square Test of Independence
 ### Find significant Domians between Gropus using chi-squre test
 #### Use Chi-Square test to determine if there is a significant relationship between mutations in domians for Suseptial and Resistance group of isolates
### Hypothesis:
#### Null hypothesis: Assumes that there is no association between number of mutations in domains for Suseptibel and Resistance group.

#### Alternative hypothesis: Assumes that there is an association between number of mutations in domains for Suseptibel and Resistance group.
##### The contingency table is:
 |   Domain X    |All other domains |
 | ------------- | -------------|
| # of mutations of domain x in Suseptible group  | # of mutations for all other domians in Suseptible group  |
| # of mutations of domain x in Resistance group  |# of mutations for all other domians in Suseptible group |
 ```R
r.x<- colSums(r.group)
s.x<- colSums(s.group)
chi.pvalue<-NULL
for (i in 1 : ncol(s.group))
{
  x<- matrix(c(r.x[i], s.x[i], sum(r.x[-i]), sum(s.x[-i])), ncol = 2)
  chitest<- chisq.test(x, y = NULL, correct = TRUE,
             p = rep(1/length(x), length(x)), rescale.p = FALSE,
             simulate.p.value = FALSE, B = 2000)
  chi.pvalue<- append(chi.pvalue,chitest$p.value)
  print(i)
}
p.adj.chitest<- p.adjust(chi.pvalue,method = "bonferroni")
length(which(p.adj.chitest<=0.000000000000000000005))
chi.sig.index<- which(p.adj.chitest<0.000000000000000000005)
significat.domians.chitest<- domains[,chi.sig.index]
```
##### This test find 1299 domains that have significant association between number of mutations in domains for Susceptible and Resistance group(adjusted p-value 0.000000000000000000005).