---
layout: default
title: "Price Fixing"
description: "Jake Lee · Red Analytics, Inc. · Sawtooth Software Conference, 2021"
---

# Price Fixing: Can You Construct an Experimental Design to Make Price-Sensitive Consumers Appear Price Seeking?

**Jake Lee**  
Red Analytics, Inc

*Proceedings of the Sawtooth Software Conference · April 2021 · pp. 263–271*  
[Original publication](https://content.sawtoothsoftware.com/assets/6a67030b-8548-429f-8f20-14afd5247af2#page=279)

## Abstract

Experimental design is a necessary component of choice experiments. It is the design that determines which combinations of features make up the alternatives and which collection of alternatives make up each task. An efficient experimental design balances the need of the analyst to convert the consumer choice process into a mathematical form and the desire to keep the consumer survey time to a minimally acceptable length.

Analysts observe weird model results on occasion and are asked to guess what they think is going on. It is not always easy to determine if consumers are just weird or if there was a misstep in the analysis process. A defective experimental design should be considered as a possible culprit when unintuitive results are spotted.

In this paper we will review an experimental design that completely ruined the inference of the study. We will go in depth on what the issues were and provide some suggestions to avoid disaster in the future. If you would like to follow along, the experimental design file can be found at https://redanalytics.net/dumpsterfire. To keep the project confidential there are no attribute or level labels in the file, but we will do our best to describe the necessary components.

In the last section we will introduce the error cliff as a framework to help avoid design mistakes that result from clients or bosses pushing to include too many attributes or provide too few tasks.

## Background

A friend was conducting a choice experiment as part of a consulting engagement. When he saw the perpetually increasing price-revenue curves, he reached out to our analytics group to see if we had any tips to help their analyst fix the problem.

Initial modeling showed around one-third of the subjects had a positive price parameter. The model was suggesting that a large number of people preferred higher prices. The range of prices tested was very wide and there was no rational explanation as to why anyone would prefer a higher price.

The client was paying between six and seven figures for product guidance, and the suggestion that they can profitably raise price in perpetuity was laughable on its face. The consultants knew that comments like “Well, that is what the model says” are on the fast track to getting thrown out of the office and never rehired for more consulting.

## Project Specifics

The category studied in this case is confidential. There were a total of 13 attributes. Brand had seven levels and price had five. Two of the attributes had eight levels, one had three, another eight attributes were binary.

There were prohibitions between attributes five and six and between attribute eleven and price. The prohibitions were completely unnecessary, but it is understandable that someone would suggest including them to make the tasks more “realistic.”

The survey had 300 versions of the choice tasks. Each respondent was randomly assigned to a version with ten tasks. Each task has three alternatives and a dual response none. They collected responses from over 2,400 people, which is more than enough for the model.

The decision criteria used for the number of tasks, alternatives and number of respondents used by the consultants is unclear.

**Figure 1**

![Correlation matrix across 300 questionnaire versions](figure-1.png)

On deeper inspection, the levels were perfectly balanced. That is, within an attribute each level appeared the same number of times across the design file. Figure 1 shows the design file was orthogonal (uncorrelated) with a few exceptions (highlighted) produced by the prohibitions. Level overlap was fully minimal. Except for the binary attributes, a single task never had the same level show up more than once.

## Diagnosing The Issues

The severe design issues were hidden, but only slightly, below the surface. Inspection or diagnostics aggregated across views obscured the deficits within each block. The file did not appear to have any issues upon the initial inspection. But the resulting inference was unbelievable, so a deeper look was needed.

The first clue came when looking at the brand part-worths from the initial model results. Many of the values were in the teens. And in logit space, it is surprising (not impossible) to see values outside of +/-4. The question arose: what exactly did the first subject respond to that led to such a high part-worth value for brand 1?

The respondent had chosen brand 1 every time it appeared in a task—a total of four times. Was there anything special about those four tasks where brand 1 was chosen that could lead to the extreme part-worths? Yes. Brand 3 appeared with brand 1 every time. Most versions of the design had the same pattern with two of the seven brands co-occurring in every task. See Figure 2 for the tasks in version 1 that included brand 1 as an option.

**Figure 2**

![Four tasks pairing brands 1 and 3 in version 1](figure-2.png)

But wait—it gets worse. Another pattern that is even harder to detect was also in version 1 of the design. Brand 3 was always assigned a higher price than brand 1. Every time. See Figure 3 for the same set of tasks and the higher price for brand 3 highlighted. Use the link to the full design in the abstract if you want to see how this pattern emerges throughout the entire design file.

**Figure 3**

![Brand 3 costs more than brand 1 in all four appearances](figure-3.png)

In version 1, brands 1 and 3 were confounded with price. There was no way for the statistical model to know if a respondent picking brand 1 in each task was choosing it because of the brand or the lower prices. Also, the statistical model is not smart enough to know that a person choosing brand 3 every time probably likes the brand and not the higher prices.

Roughly 60% of the tasks had a fully co-occurring, price-dominated, brand pair. Since the hierarchical Bayes (HB) model evaluates the likelihood function at the individual level, this is not something that simply averages out across design versions. This confounding drove both the apparent lack of price sensitivity and the extreme brand coefficients.

An experimental design procedure that produces this type of pattern cannot be considered random, despite the analyst’s insistence that he used the software options for a “random” design.

The design was not as orthogonal as we first suspected. When you look at each version of the design independently, major dependencies begin to emerge. Figure 4 shows extreme correlations between the attributes when looking at version 1 of the design. Since each respondent only sees a single version of the design, it makes more sense to construct/diagnose the design one version at a time.

**Figure 4**

![Correlations within questionnaire version 1](figure-4.png)

The design procedure masked serious design flaws within each version by averaging out the problems across 300 versions.

## Experimental Design Concepts

The central idea in experimental design is efficiency. For a given number of tasks (or survey time) you want to minimize the error in the model that is due to the design. Different combinations of features/profiles will lead to different levels of error in the final model.

Kuhfeld (1994) observed that efficient designs for the general linear model (GLM) are both orthogonal and balanced. Orthogonal means the profiles are uncorrelated and balanced means each level within an attribute appears with equal frequency. In a multi-profile setting, which is typical in most choice experiments, orthogonal also means minimum overlap. That is, each level will appear as few times as possible per task.

In addition to orthogonality and balance, utility balance (not to be confused with level balance) has been suggested to improve efficiency (Huber 1996). Also, a moderate amount of overlap might improve study outcomes (Chrzan 2010).

In choice experiments, the multinomial logit model (MNL) differs from the standard GLM. For the MNL the design efficiency depends on the model parameters. Which is kind of odd because, if we knew the model parameters, we would not need to do the experiment in the first place.

A major criticism of characteristic-based designs is a lack of priority among the characteristics. There are measurements for orthogonality, overlap and balance. You can compare two designs and see how they differ on each of these three dimensions separately. But how do you improve a design in all three dimensions? Sometimes they disagree—an improvement in one dimension can easily be a detriment in another. When they do disagree, which one takes priority over the others?

Alternatively, optimal designs use a single measure of efficiency to iterate through candidate changes and improve the existing design. D-efficiency is the most common metric, but other measures are possible for special cases. D-efficiency seeks to minimize the “size” of the model’s covariance matrix. The determinant of the covariance matrix is what the process seeks to minimize as it swaps profiles or levels depending on the algorithm used.

The largest hurdle for optimal designs is the need to specify a matrix of parameters to optimize around. In most cases an expert’s educated guess on likely parameters will do.

## User Error

The analyst made some understandable mistakes in generating the design. Attributes 5 and 6 should have been combined to make a three-level attribute instead of two constrained binary attributes. The other prohibitions were also unnecessary. Combinations that were unlikely to be chosen by the brand decision makers were restricted in the design generation. In most cases strong priors on the parameters are preferred over strict prohibitions in the design space.

Despite these errors, these mistakes seem unlikely candidates for causing the price-dominated brand pairs.

They also needed more tasks. A common, yet not universally known, heuristic states that each level should appear at least six times. The eight level attributes appeared only 3.75 times each. 10 tasks * 3 alternatives / 8 levels = 3.75 appearances/level. The six appearances per level heuristic is not foolproof, but a good place to start.

If the user intended on a maximum likelihood model for the parameter estimation, using a large number of respondents and few tasks would be appropriate. But for the heterogeneous HB model, more tasks are usually needed when the design space gets large.

## Bad Design Consequences

We set up a simulation experiment to explore how bad the actual design was relative to an optimal design with the same setup specifications. We wanted to see if more sims would appear price seeking depending on the design in front of them.

The strategy was to start with the same parameters from the best model results from the original data set. Then we shrunk the variance on the price parameters so that values for each sim were negative. We generated 2,400 sims and verified all had negative utility for higher prices.

The experiment had each of the sims complete multiple-choice tasks. The choices were based on highest utility plus Gumbel error. We treated them with three different designs. First, the original design. Second, a D-efficient design. Third, a D-efficient design with an extra alternative and two extra tasks. More on this third design when we cover the error cliff in a moment.

The key statistic we were concerned about was how many sims that have a confirmed negative price coefficient, ended up with a false positive price coefficient. Figure 5 shows that the “random” design led to 6 times as many false positives in the price parameter compared to the optimal design with the same specifications. Adding a few tasks, the model further reduced the number of false positives in half.

**Figure 5**

![False positive price coefficients among 2,400 simulated consumers. True count 0, original design 61, optimal design A 10, optimal design B 5.](figure-5.png)

The same sims were used in all three treatments. So the differences in the amount of apparent price-seeking subjects is due to the experimental design strategy.

## Recommendations

The first recommendation is more robust testing procedures. Estimating a model with fake responses to see if it “runs” will catch only the most egregious design mistakes. This strategy is not sufficient to spot price-dominated brand pairs. HB almost always works even when the data is very poorly conditioned. All tests should be done at the version level and not across all versions.

The author is not aware of a robust set of design checking procedures. A comprehensive and standardized protocol would be appreciated in the future.

The second recommendation is to consider upgrading to optimal experimental design procedures. Optimal designs should never have price-dominated brand pairs, because doing so is inefficient. Even with very loose and reasonable priors on the parameter set, the algorithm will replace price-dominated brand pairs with a set of product profiles more suited to minimize uncertainty in the model parameters. Even though the optimal design procedures should avoid many design problems, robust testing is still recommended.

The third recommendation is use simulation to discover the best trade-offs in design efficiency. This is illustrated in the error cliff.

## The Error Cliff

The error cliff was invented when a competing analytics group told a client they could have up to 120 parameters in their choice experiment, and there was not a maximum number of levels per attribute. Obviously, they are using some other set of statistical foundations to spec out experiments. Maybe a comedy book?

Humor aside, it does beg the question: how do you know when you have too many attributes or levels or when do you have too few tasks? In this specific case we are shy of the six appearances per level heuristic. But can we quantify that and determine a more precise cut-off?

We set up an experimental design simulation, using all of the inputs from the case study. We created optimal experimental designs while increasing the number of tasks from eight to sixteen. For each optimal design we recorded and charted the D-Error to visually inspect the trade-off between tasks and model error due to the design. See Figure 6.

The steep decent bends creating an elbow around 15 tasks. Which coincidentally is right where you would be if you used the six appearances per level heuristic. The chart is shown on log scale so that you can actually see the lines.

**Figure 6**

![D-error on a log scale falls as tasks increase from 8 to 16, flattening near 15.](figure-6.png)

The same analysis showed that a dozen 4-up tasks would also reach safe efficient ground, which is why we included that as an alternative simulation result from Figure 5.

This technique can be used to understand when you are on solid footing whether you are wondering if you can get away with less tasks, or if you can add even more brands into the design space.

## Conclusion

If a poor experimental design can change the sign on price parameters, it can ruin the inference and any recommendations of the study. Optimal experimental design procedures should be less likely to produce a bad study, however, robust design checking is suggested regardless of the design procedure chosen.

Optimal designs have the advantage of generating an error cliff to explore the trade-offs between levels and tasks.

## Bibliography

Chrzan, Zepp, White (2010) The Success of Choice-Based Conjoint Designs Among Respondents Making Lexicographic Choices, Sawtooth Software Conference

Kuhfeld, W.F., Tobias, R.D., Garratt M. (1994) Efficient Experimental Design with Marketing Research Applications, Journal of Marketing Research

Huber, Joel, Klaus Zwerina (1996) The Importance of Utility Balance in Efficient Choice Designs, Journal of Marketing Research

Street, Deborah J. and Leonie Burgess (2007) The Construction of Optimal Stated Choice Experiments: Theory and Methods, Hoboken: Wiley

---

[Author’s retrospective and Q&A (plain text)](llms.txt)
