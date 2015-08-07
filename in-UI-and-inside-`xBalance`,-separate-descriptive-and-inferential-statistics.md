# Separating `xBalance`'s descriptive and inferential statistics

Prompted by the goals of enabling cluster aware calculations made from individual level data and also refining the chi-square calculation to make it more stable to large dimensional covariates, here is a proposal for organizing the internal calculations and representing the internal organization to users via the UI.

The proposal is to separate the calculations into 3 groups, as follows. 

1. Descriptive statistics (standard differences, adjusted means, adjusted mean differences)
2. univariate inferential statistics (Z statistics; univariate p values; variations on the adjusted mean difference and its SD tentatively termed "sumstat" and "SD0.sumstat", respectively).
3. multivariate inferential statistics (chi-square statistic and related; maybe later, univariate p-values also).

Within the present (mid-2015) architecture of `xBalance`, the calculations are all made within `xBalanceEngine`.  Not clear whether this should stay the same or change.  One alternative would be to split `xBalanceEngine` contributions into `xBalanceDescriptives` and `xBalanceInferentials`, which may expect different weights and pre-transformations of data.

(Related proposal: simplify our rules about what is returned to the users, such that we report all of the descriptive statistics if any of them are requested, all of the univariate inferential statistics if any of them are requested, and each multivariate inferential measure if any of those of requested. In that case we might also accept shorthand report arguments such as "descriptives", "univariate.inferential", "multivariate.inferential". The rest of this proposal is independent of this option.)

## Motivations for proposed calculation groups

### Descriptives

Based on what we hear from users, using `xBalance` for its descriptive statistic calculations only is a common scenario. From this perspective clustering is a distraction – in particular, users will want comparisons of individual level means, scaled by individual level standard deviations and with weights determined by the numbers of measurement units in the various conditions and strata, not by the numbers of assignment units in the various conditions and strata.  

user supplied `stratum.weights` arguments should be used to calculate these descriptive statistics.

When `xBalance` incorporates awareness of clustering, the descriptive statistic calculations should remain the same, unaffected by the clusters.


### Univariate inferential

we hear less from users about inferential measures than about the descriptive ones. At the same time, the inferential measures are more interesting to us, and we are more likely to want to adjust them as we go. Already we are separating the handling of these and the descriptive statistics underneath (if not so cleanly or clearly), and moving forward this separation may become more important.

The "post-alignment transforms" introduced not long ago affect inferential statistics but not descriptive statistics. The separation is less than clean, because of the user option to be given a null standard deviation (an inferential idea) to associate with adjusted mean differences (which are descriptives).<sup>[1](#adjmdnote)</sup>

There should be an inferential statistics analog to the adjusted mean difference, differing from it in various ways, starting with the fact that post-alignment transforms will be applied before calculating it.  (Among other benefits this will permit the software to perform, say, tests based on the Hodges-Lehmann aligned rank statistic.)  one possibility is to simply calculate adjusted mean differences after applying the post-alignment transform (and, later, after applying additional transformations to address clustering). An attractive alternative is to instead report a _sum statistic_ (in the sense of Rosenbaum's _Observational Studies_), a statistic of form    
$$ \bf{Z}'\bf{q},$$    
where $\bf{Z}$ is the vector of treatment variables and $\bf{q}$ is a vector not affected by the treatment assignment, or perhaps only hypothesized to be the same whatever the treatment assignment.  In service of an ulterior motive (in support of inference on attributable effects) I'd also like us to return $\bf{1}'\bf{q} $. Note that covariances, variances etc of $\bf{Z}'\bf{q}$ and $(\bf{1}-\bf{Z})'\bf{q} $ relate to each other very simply. Either way, let's term the output column "`sumstat`".  

In any case the output column`adj.diff.null.sd` should go away -- "adj.diff" refers to something descriptive, while "null.sd" properly references something inferential.  An alternative would be to interpret `report` requests for `adj.mean.diffs.null.sd` as requests for the means and SDs of the sum statistic, "`E0.sumstat`" and "`SE0.sumstat`" -- or just as requests for the ensemble of univariate inferential measures. If are implementing sum statistics, then another thing that would probably go away would be the second round of alignment of `tmat`, ie `xBalanceEngine`'s second call to `xBalance.make.stratum.mean.matrix`. In any case, one would have to compute `E0.sumstat` prior to such additional alignment, otherwise we'd be reporting the wrong thing.

A next step will be to enable a means of identifying clusters to `xBalance`, then have the inferential statistics calculated with reference to clustering.  Specifically, the inferential statistics are to be based on comparing cluster totals across treatment and control groups.   (For a UI proposal, see below under Action Steps.) Note that post alignment transforms are applied prior to aggregation for clustering. 

The univariate p-values that we are currently providing are not corrected for multiplicity, something we should correct. Various corrections are possible. The easiest would be to feed them through `p.adjust`.  More ambitious solutions would attempt to recognize the dependence structure, thus belonging properly to multivariate rather than univariate inferential measures.  A compromise solution is described below under action steps.

it would be slick if under the hood we could support these calculations by generating _functions_ to calculate sum statistics and their moments from a single argument, that argument being a representation of the variable on which imbalances been calculated, with other supporting calculations having been done once in the process of generating this function (so that each individual application of the function as fast). (Not sure at the moment precisely which representation would be most favorable.) Such a function might be used to expediently produce confidence intervals for a treatment effect by inversion. This is somewhat separate from the main purpose of `xBalance`, if in the longer term a way for us to get more use out of code we develop for `xBalance`; accordingly, for now I'm holding off on writing out attending action steps.

### Multivariate inferential

the main job of this group of calculations is to properly calculate the overall chi-square statistic and a corresponding p-value. We are aware now that these calculations will need some adjustment in high dimensional settings (#25), although we haven't decided exactly what that adjustment should be. these calculations are relatively expensive, and more intrinsically so than the expense of our univariate inferential and of descriptive calculations, both of which might be speeded considerably by straightforward code enhancements<sup>[2](#codeenhance)</sup>. The increased expense of calculating a singular value decomposition for potentially large matrices is an important reason to make executing these calculations optional to the user.

When clustering support is added in, the chi-square statistic should be based on the vector of univariate sum statistics (and its mean and covariance).  

If univariate inferential statistics are being handled by pre-computing a fast function of a single argument, to be varied over the separate covariates for which X balances to make balance calculations, we might similarly come up with a fast function of pairs of arguments to compute covariances of sum statistics $Z'q$ and $Z'q^*$.  then we would be using the same or similar architecture to calculate the univariate variances and the covariance matrix used in the multivariate calculations.

If in the future we decide that we would like multivariate corrections to the univariate p-values being provided for the balance tables, we might link up with the `coin` package here, providing facilities to translate between their and our representations.  But this is off in the distance and quite likely entirely separate from the chisquare related calculations we're now doing.

## Action steps

### Cluster level assignment for `xBalance` using `survival:cluster`

Here is a **draft** of an issue - before posting, refine later parts in light of what emerges from this discussion about separating the `xBalance` calcs.

Treatment assignment of clusters may be encoded within a single individual-level data frame, provided that the cluster identifier is provided by a variable inside of or aligned with the variable and is strictly nested within stratifying variables.  Let's enable users to communicate this by adding a term of form `cluster(clusterIDs)` to the RHS of the `fmla` argument.

1.  Inside of `xBalance`, check for a `cluster` term, among other things adding a `specials="cluster"` argument to the `terms(fmla,<...>)` call.
2. At most one `cluster` term is permitted.  It's an error if not `nlevels(factor(clusterIDs))==nlevels(interaction(clusterIDs, zz,drop=T))`, where `zz` is the treatment variable.
3. For each stratifying factor `ss` -- in terms internal to `xBalance`, each column of `ss.df` --  it's an error of not `nlevels(factor(clusterIDs))==nlevels(interaction(clusterIDs, ss,drop=T))`
4. No imbalances calculated on the `cluster` term (i.e., it doesn't participate in `mm1`).
5. For each stratifying factor, descriptive statistics are calculated without attention to clustering: std.diffs, adj.means, adj.mean.diffs.
6. For each stratifying factor, new inferential statistic "sumstat", along w/ "E0.sumstat" and "SD0.sumstat". "sumstat" columns consist of treatment group totals $\bf{Z}'\bf{q}$.  (I'd also like us to calculate and make available $\bf{1}'\bf{q}$; in some later iteration there may be print methods or other extractor functions that return things of the form $(\bf{1} - \bf{Z})'\bf{q}$, which arise in estimation of attributable effects.) 
7. No more "adj.diff.null.sd" statistics. "adj.mean.diffs.null.sd" in the report call is deprecated, for the time being interpreted as a request for univariate inferential statistics (eg "E0.sumstat", "SD0.sumstat").  Requests for z.scores or p.values are also interpreted as requests for the bundle of univariate inferentials.
8. z.scores are based on these new sumstat calcs. Calculations of "E0.sumstat", "SD0.sumstat" are in turn cluster-aware.
9. when requested, chisquare tests are based on the vector difference of `sumstat - E0.sumstat`, pre- and post-multiplied with the inverse of their (cluster-aware) covariance matrix. But, we might postpone cluster-aware chisquare tests until we have a fix for [#25](https://github.com/markmfredrickson/RItools/issues/25)


### Calcs of sum statistics & corresponding moments

For each covariate provided. As part of the battery of inferential stats. 

Rosenbaum's _Observational Studies_ defines the sum statistic as either $Z'r$, the sum of responses in the treatment group, or more generally as $Z'q$, the treatment group sum of transformation responses.  The sum is over clusters, if clustering is present, and it's the same whether or not there are strata -- in that case you just take sums across strata.   If the user has provided a post alignment transform, that transform is used to generate $q$'s from $r$'s. This should be the default interpretation of the `sumstat` column.

Horwitz-Thomson estimates of population totals $\bf{1}'\bf{y}_t$ can be be put in the form $\bf{Z}'\bf{q}$, with $q$ the ratio of $y_t$ and the probability of assignment to treatment.  More interesting, I think, is the HT estimate of $\bf{1}'\bf{y}_c$: the difference between $\bf{1}'\bf{y}$ and that estimate estimates the attributable effect. The HT estimate of $\bf{1}'\bf{y}_c$ can be put in the form $(\bf{1}  - \bf{Z})'\bf{q}$, with $q$ the ratio of  $y_c$ to the probability of assignment to control.  I propose to equip the software with an option to provide `sumstat`s interpretable as this HT  estimate of $\bf{1}'\bf{y}_c$, $(\bf{1}  - \bf{Z})'\bf{q}$, along with $\bf{E}_0 (\bf{1}  - \bf{Z})'\bf{q}$ as `E0.sumstat`, etc. 

How should the user convey this preference to the tool?  I see 2 options:    

- Use existing `stratum.weights` argument to govern this preference, as well as preferences for descriptive calculations. When user requests effect of treatment on treated weighting, interpret as request that `sumstat` be the  HT  estimate of $\bf{1}'\bf{y}_c$.  
- New user option governing what the sumstat is supposed to be, with options along lines of `Ztq`, `HT-t`, `HT-c`.


### Multiplicity corrections for univariate p-values

A measure intended to cover us now while leaving the door open to fancy multivariate solutions in the future - now posted as Issue 34.

- `xBalance` to receive a new argument `p.adjust.method`.
- `p.adjust.method` values of "holm", "BH", "fdr", "BY", and "none" are passed through to `stats:p.adjust`.
- default to "holm".
- maybe multivariate methods later -- don't present this to users in a way that ties us to using `p.adjust`.
- "hochberg" and "hommel" methods seem to assume things that don't apply in our context, so don't support them.

## `Design` Objects

It may help to clarify the role for front-end and back-end processing as well as descriptive versus inferential statistics to come up with an internal API. In particular, the first front end step will would be to distill the formula and data into a `Design` object. The design object would basically be a data.frame with one row for each cluster. The table would have the following:
- `n`: The number of units in the cluster.
- `z`: The observed treatment assignment of the cluster.
- One factor column per stratification
- All other columns would be cluster totals on the covariates (as generated from summing up a model matrix by cluster). (It may also be possible to include a matrix as a "column" in a data.frame, which would be convenient.)

We would probably also want to have some attributes/additional S4 fields to communicate strata weights, which columns are stratification columns, and whether an unstratified comparison should be computed.

This idea would have `xBalance` be responsible for checking inputs and forming the `Design` object. We could then write `design2Descriptives` and `design2Inferentials` to get what we want from these. This is similar to the current setup but more cleanly separates responsibilities, which will making testing a little cleaner.


## Notes

<a name="adjmdnote">1</a> To give a little more detail: since the adjusted mean difference, being a descriptive statistic, is calculated without use of the post-alignment transform, the post-alignment transform also does not affect its null standard deviation, despite the latter being better described as an inferential than as a descriptive statistic.


<a name="codeenhance">2</a>: e.g.,replacing `split`/`unsplit` combo's w/ sparse matrix multiplications, or maybe uses of `data.table`...

