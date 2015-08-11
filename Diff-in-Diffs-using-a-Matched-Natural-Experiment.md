

```{r}
## I have the randomization dist version installed in this next directory.
setwd("/Users/jwbowers/Documents/PROJECTS/ExperimentsOnNetworks")
library(RItools,lib.loc=".libraries")
## You might want to use http://www.rdocumentation.org/packages/devtools/functions/install_github
## https://github.com/markmfredrickson/RItools/tree/randomization-distribution
## I have not tested this next line. I hope it works
install_github("markmfredrickson/RItools/tree/randomization-distribution")
load(url("http://jakebowers.org/Matching/meddat.rda"))
```

Setup a few useful variables and formula objects
```{r}
## Convert counts to rates per 1000 people (to adjust for population)
meddat$HomRate03<-with(meddat, (HomCount2003/Pop2003)*1000)
meddat$HomRate08<-with(meddat, (HomCount2008/Pop2008)*1000)
meddat$HomRate0803<-with(meddat,HomRate08-HomRate03)
```

```{r}
library(optmatch)
load(url("http://jakebowers.org/Matching/fm4.rda"))
meddat[names(fm4),"fm4"]<-fm4
meddat<-droplevels(meddat[!is.na(fm4),]) ## remove a few unmatched obs
```

```{r}

align.by.block<-function (x, set, fn = mean) {
  unsplit(lapply(split(x, set), function(x) { x - fn(x) }), set)
}

meddat$HomRate0803md<-with(meddat, align.by.block(HomRate0803,fm4))

## Right now we only report the upper p.value so we use the negative.
res1<-with(meddat,{
	     RItest(y=-HomRate0803md,
	     z=nhTrt,
	     test.stat=mean.difference,
	     sampler=simpleRandomSampler(z=nhTrt, b=fm4),
	     samples=1000,
	     type="exact"
	     )
})

xBalance(nhTrt~HomRate0803,strata=list(fm4=~fm4),
	 data=droplevels(meddat[!is.na(meddat$fm4),]),report="all")


```
