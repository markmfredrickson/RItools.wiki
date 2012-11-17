The purpose of this wiki page is to provide a forum for discussions about introducing a variable "grouping" concept to RItool's calculation and display of covariate imbalance information.

Often one wants to check and view balance on many variables at once, so many that trying to display the names of all the variables on a single plot creates headaches and distractions.  In such cases it's natural to divide the variables into subgroups: eg Demographics, Pretests, Questionnaire, etc. For plotting, if the names of variable groupings could be conveyed to the plotter, then it might be given the option of labeling only the variable groups.  Or perhaps labeling the variable groups in addition to labeling the variables themselves.  Either way, a useful enhancement to the plot.  Specifying the balance formula in terms of variable groups could also help to avoid overly long, difficult-to-read formulas.

One implementation might be as follows.  
> mygroups = list(Demographics= ~Age+Region, Pretests= ~Algebra1 + Geometry, Questionnaire=~I1 + I2)

The list "mygroups" would be supplied to xBalance, perhaps as a "vargroups" argument, along with a balance formula such as 
> Tx ~ Demographics + Pretest + Questionnaire + State

where perhaps "State" is an ordinary variable in the supplied data frame.  xBalance() might process the supplied balance formula using the substitute() function to replace "Demographics" with "Age+Religion", "Pretests" with "Algebra1 + Geometry", etc.  It would also store associations between variables and supplied variable groupings in which they are contained, this info being useful at the plotting stage. 

Optionally -- this idea is wholly separable from the main idea -- we could introduce an option to ask to have imbalance chisquare statistics computed for each variable group separately.  In the above context, for each supplied stratification xBalance would compute a chisquare measure for "Tx ~ Age+ Region", for "Tx ~ Algebra1 + Geometry", etc. 