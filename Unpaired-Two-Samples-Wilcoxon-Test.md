 ## Unpaired Two-Samples Wilcoxon Test
 ### Find significant Domains using wilcox.test
### Hypothesis:
#### Null hypothesis: The populations from which susceptible and resistance samples were randomly selected have the same distribution.

#### Alternative hypothesis: The populations from which susceptible and resistance samples were randomly selected do not have the same distribution.
 ```R
#--------------------------------------------#
#------------wilcox.test
#--------------------------------------------#
p.value.wilcox<- NULL
for (i in 1: ncol(s.group))
{
  res<- wilcox.test(s.group[,i], r.group[,i])
  p.value.wilcox<- append(p.value.wilcox,res$p.value)
  print(i)
}
p.adj.wilcox<- p.adjust(p.value.wilcox,method = "bonferroni")
length(which(p.adj.wilcox<0.0000000005))
sig.index.wilcox<- which(p.adj.wilcox<0.0000000005)
significat.domians.wilcox<- domains[,sig.index.wilcox]
 ```
 ##### This test find 2126 domians that have significant differences on Suseptibel and Resistance group by number of mutations in domains (adjusted p-value 0.0000000005)
 ##### This test finds 1346 domains that have significant differences on Suseptibel and Resistance group by number of mutations in domains (adjusted p-value 0.0000000005)