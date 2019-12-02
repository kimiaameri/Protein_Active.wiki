```R
l.domain<- read.csv("./Inputs/mergewithlable.csv", header = TRUE)
listdata<- l.domain[,1]
rownames(l.domain)<- listdata
l.domain<- l.domain[,-1]
#---------------------------------------------------
#           keep  domains with more than 1.qu each group
#---------------------------------------------------
colsums.domian<- colSums(l.domain[,-ncol(l.domain)])
summary(colsums.domian)

domains<-cbind( l.domain[,which(colSums(l.domain[,-ncol(l.domain)])>200)], l.domain[,ncol(l.domain)])

colnames(domains) <- c(colnames(domains[-ncol(domains)]),"lable")
suseptible.group<- domains[which(domains$lable == "Susceptible-gentamicin"),]
Resistant.group<- domains[which(domains$lable == "Resistant-gentamicin"),]
s.group<- suseptible.group[,-ncol(suseptible.group)]
r.group<- Resistant.group[,-ncol(Resistant.group)]
```