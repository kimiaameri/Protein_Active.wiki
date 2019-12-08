## Chi-Square Test of Independence
 ### Find significant Domains between Groups using the chi-square test
 #### Use Chi-Square test to determine if there is a significant relationship between mutations in domains for Suseptibel and Resistance group of isolates
### Hypothesis:
#### Null hypothesis: There is no association between the number of mutations in Suseptibel and Resistance group for each domain.

#### Alternative hypothesis: There is an association between the number of mutations in Suseptibel and Resistance group for each domain.
##### The contingency table is:
 |   Domain X    |All other mutations |
 | ------------- | -------------|
| # of mutations inside domain x in Resistance group  | # all other mutations in Resistance group  |
| # of mutations inside domain x in Susceptible group  |# all other mutations in Susceptible group |
 ```R
in.r.x<- colSums(r.in.group)
in.s.x<- colSums(s.in.group)
out.r.x<- colSums(r.out.group)
out.s.x<- colSums(s.out.group)
chi.pvalue<-NULL
chi.dif<-NULL
for (i in 1 : ncol(s.in.group))
{
  x<- matrix(c(in.r.x[i], in.s.x[i], sum(in.r.x[-i],out.r.x), sum(in.s.x[-i],out.s.x)), ncol = 2)
  chitest<- chisq.test(x, y = NULL, correct = TRUE,
                       p = rep(1/length(x), length(x)), rescale.p = FALSE,
                       simulate.p.value = FALSE, B = 2000)
  chi.pvalue<- append(chi.pvalue,chitest$p.value)
  dif<- (x[1,1]/x[2,1])/(x[1, 2]/x[2, 2])
  chi.dif<- append(chi.dif,dif)
  print(i)
}
p.adj.chitest<- p.adjust(chi.pvalue,method = "bonferroni")
#domians.chitest<- rbind(domains, chi.dif)

length(which(p.adj.chitest<=0.000000000000000000005))
chi.sig.index<- which(p.adj.chitest<0.000000000000000000005)
significat.domians.chitest<- in.domain[,chi.sig.index]
```
##### This test finds 1299 domains that have a significant association between the number of mutations in domains in Susceptible and Resistance group(adjusted p-value 0.000000000000000000005).