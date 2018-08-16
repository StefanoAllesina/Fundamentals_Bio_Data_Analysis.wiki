Wednesday - More about distributions

* Conditional probability and independence: restriction of sample space

Examples: Genotype (A or B) and Phenotype (Healthy or Disease) 
Genotype (AA, AA, Aa) and Phenotype (Pink or White)

Lesson: $P(X | Y ) \neq P(Y | X)$

$P(X & Y) = P(X)P(Y)$ if X and Y are independent, otherwise need to calculate joint distribution.

* Distribution examples (discrete)

1. Uniform

2. Bernoulli and binomial (sum of independent Bernoulli random variables)

3. Geometric - infinite state space

4. Poisson (number of independent occurrences within a time interval) - infinite state space

* Distribution examples (continuous)

1. Uniform (finite interval)

2. Exponential

3. Normal (central limit theorem - distribution of the mean of a sample of IID random variables)

4. Log-normal (product of IID random variables)

* Comparing data and a distribution: probability and likelihood

$ P (Data | \theta)$ vs $ P(\theta | Data)$

Example using the binomial distribution: probability of {HHHHH} for a fair coin is 1/32, which is the likelihood of p=1/2 based on this data set. But while the probabilities of all possible strings of heads and tails add up to 1 (given p=1/2), the  likelihoods of all possible values of p, given the string {HHHHH} do not add up to 1 - all values between 0 and 1 are possible and the sum is infinite!

Lesson: define the state space carefully and remember what is given and what is unknown!


Friday: Distributions of real biological data (SA)

* drawing random numbers in R
* comparing data to distributions
* take data from actual papers, plot empirical distributions
* overlay analytical functions on histograms
* testing of distributions in R?