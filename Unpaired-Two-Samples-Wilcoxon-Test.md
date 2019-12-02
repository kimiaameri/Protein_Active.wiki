 ## Unpaired Two-Samples Wilcoxon Test
 ### Find significant Domains using wilcox.test
### Hypothesis:
#### Null hypothesis: There will be no statistically significant differences between Suseptibel and Resistance group by the number of mutations in domains.

#### Alternative hypothesis: There will be statistically significant differences between Suseptibel and Resistance group by the number of mutations in domains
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