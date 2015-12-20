Welcome to the BADS wiki!

Feature Selection mit caret: http://machinelearningmastery.com/feature-selection-with-the-caret-r-package/

Outlier: http://www.rdatamining.com/examples/outlier-detection

Outlier: https://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=4&cad=rja&uact=8&ved=0ahUKEwiB48O2y87JAhXEXA8KHUb_DmMQFgg9MAM&url=https%3A%2F%2Fcran.r-project.org%2Fweb%2Fpackages%2Foutliers%2Foutliers.pdf&usg=AFQjCNH6WDzmo5qGYxApfEF7-NitjXBGpg&sig2=Y_OD-MVzEJ9EvbzG_7L4KQ

Outlier: http://www.dbs.ifi.lmu.de/~zimek/publications/KDD2010/kdd10-outlier-tutorial.pdf
(Lecture slides about outliers (detection) LMU

Good ideas for outlier handling: https://www.quora.com/What-are-methods-to-make-a-predictive-model-more-robust-to-outliers

Explore data (do artificial outliers exist?): the variables REV_MEAN and TOTMRC_MEAN have minimum values < 0 which seems to be impossible as they represent revenues/charges (might be measurement errors or so, but we interpreted them as repayments to the customer -> therefore negative values can be possible -> treated as natural outliers; to evaluate that for sure branch or deeper data knowledge would be necessary)

Good packages for the multivariate outlier detection:
- 1) Mahalanobis Distance https://cran.r-project.org/web/packages/mvoutlier/mvoutlier.pdf
- 2) Random Forest https://cran.r-project.org/web/packages/CORElearn/CORElearn.pdf
(see Random Forest Outlier Detection method rfOutliers)



