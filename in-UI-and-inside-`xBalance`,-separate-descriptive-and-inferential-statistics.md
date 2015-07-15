...


## Action steps

### Cluster level assignment for `xBalance` using `survival:cluster`

Here is a **draft** of an issue - before posting, refine later parts in light of what emerges from this discussion about separating the `xBalance` calcs.

Treatment assignment of clusters may be encoded within a single individual-level data frame, provided that the cluster identifier is provided by a variable inside of or aligned with the variable and is strictly nested within stratifying variables.  Let's enable users to communicate this by adding a term of form `cluster(clusterIDs)` to the RHS of the `fmla` argument.

1.  Inside of `xBalance`, check for a `cluster` term, among other things adding a `specials="cluster"` argument to the `terms(fmla,<...>)` call.
2. At most one `cluster` term is permitted.  It's an error if not `nlevels(factor(clusterIDs))==nlevels(interaction(clusterIDs, zz,drop=T))`, where `zz` is the treatment variable.
3. For each stratifying factor `ss` -- in terms internal to `xBalance`, each column of `ss.df` --  it's an error of not `nlevels(factor(clusterIDs))==nlevels(interaction(clusterIDs, ss,drop=T))`
4. No imbalances calculated on the `cluster` term (i.e., it doesn't participate in `mm1`).
5. For each stratifying factor, the following statistics are calculated without attention to clustering: std.diffs, adj.means, adj.mean.diffs.
6. For each stratifying factor, a new statistic is introduced: adj.mean.diffs.clus. This is the d(Z,x) statistic of Hansen & Bowers (2008, Statistical Science, Sec 3): it works by summing each variable within each cluster, creating a matrix of cluster totals; recalculating stratum weights by applying the provided `stratum.weights` function to a cluster-level data frame, encoding treatment assignments and stratum membership of _clusters_, then multiplying the result by average cluster size within the stratum; then figuring the adjusted mean difference of cluster totals, with those weights.  
7. The new adj.mean.diffs.clus statistic is returned to the user either if the `report` argument explicitly asks for it or if any of z.scores, p.values, adj.mean.diffs.null.sd, or chisquare.test are requested (in `report`) 
7. The statistics z.scores, p.values, adj.mean.diffs.null.sd and chisquare.test and associated are then based on adj.mean.diffs.clus calculations.  
