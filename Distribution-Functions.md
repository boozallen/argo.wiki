# Probability Distributions
An uncertain element in your model may take on a range of possible values: some more likely, some less likely.  To define uncertain variables in Argo, choose a probability distribution function from the wide selection of Argo distribution functions.  Although cells in the spreadsheet containing distribution functions display a single number, the cell represents a sample of possible values that the simulation will produce.  The available distributions in Argo can take on many shapes to represent the real-world system being modeled.

**Table of Contents**

* [Distribution Functions](#distribution-functions)
  * [Defining a Distribution](#defining-a-distribution)
  * [Distribution Val Functions](#distribution-val-functions)
  * [Distribution Return Values](#distribution-return-values)
  * [Continuous Distribution Types](#continuous-distribution-types)
    * [RtaBeta](#rtabeta)
    * [RtaBetaPERT](#rtabetapert)
    * [RtaExponential](#rtaexponential)
    * [RtaGamma](#rtagamma)
    * [RtaLogistic](#rtalogistic)
    * [RtaLognormal](#rtalognormal)
    * [RtaNormal](#rtanormal)
    * [RtaPareto](#rtapareto)
    * [RtaStudent](#rtastudent)
    * [RtaTriangularAlt](#rtatriangularalt)
    * [RtaTriangular](#rtatriangular)
    * [RtaTriGen](#rtatrigen)
    * [RtaUniform](#rtauniform)
    * [RtaWeibull](#rtaweibull)
  * [Discrete Distribution Types](#discrete-distribution-types)
    * [RtaBernoulli](#rtabernoulli)
    * [RtaBinomial](#rtabinomial)
    * [RtaCategorical](#rtacategorical)
    * [RtaGeometric](#rtageometric)
    * [RtaHypergeometric](#rtahypergeometric)
    * [RtaNegBinomial](#rtanegbinomial)
    * [RtaPoisson](#rtapoisson)
    * [RtaUniformDiscrete](#rtauniformdiscrete)

## Defining a Probability Distribution
You can define an Argo distribution in several ways.  First, you can type the function directly into the cell.  This method offers no description of the distribution, so use it only if you are familiar with the order of the parameters.  Second, you can use the Excel Function Wizard, where the distributions are described and the parameters are listed by name. Third, you can select **Distribution** from the Argo tab, which shortcuts to the appropriate menu in the Excel Function Wizard method.  Below are more detailed instructions for each of these three methods.

* Entering distributions directly into cells
  1. With the Argo add-in installed, select a cell in the workbook.
  1. Enter `=rta` into the cell to bring up Excel’s IntelliSense list, which will contain the complete library of Argo distributions and results
  1. Select the appropriate distribution from the list
  1. Enter appropriate parameters for the distribution
  1. Press **Enter** to assign the distribution

* Entering distributions into cells using the Excel Function Wizard
  1. On Excel’s ribbon, select the **Formulas** tab and the **Insert Function** button (on the far left)
  1. On the **select a category** dropdown menu, select **RTA Discrete Distributions** or **RTA Continuous Distributions**
  1. Select the desired distribution and enter the appropriate distribution parameters
  1. Select **OK** to assign the distribution

* Entering distributions into cells using the Argo tab
  1. On the Argo tab, click **Distribution** and select the desired distribution
  1. Enter the appropriate distribution parameters into Excel’s Function Wizard
  1. Select **OK** on Excel’s function wizard to assign the distribution

Please, note that every distribution has to be defined in its own cell, so that a <u>cell containing a distribution should not contain anything else in it</u>. For instance, in the figure below we have cell `D2` defined as `rtaNormal(0,1)` and cell `E2` defined as `rtaUniform(0,5)`.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/distribution-ex1.png"> <img src="https://github.com/boozallen/argo/wiki/images/distributions/distribution-ex2.png"></div>

The correct way to multiply two distributions together is to do so in a separate cell, shown below in cell D4 defined to be =D2*E2.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/multiply-distributions.png"></div>

It is **incorrect** to do any other operations in the same cell where a distribution is defined. Below shows an **incorrect way** to combine distributions in Argo.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/multiply-distributions-wrong.png"></div>

## Distribution Val Functions
Each RealTime Analytics distribution function has its own purposes and its own parameters.  There are also **optional** parameters common to all distributions, which the user may list after the distribution-specific parameters: _Val Functions_. Within the formula for each distribution, after the mandatory parameters are inputted, these functions can increase the functionality of a distribution. Below, each val function is described in detail.  

**valLIKELIHOOD**

This function defines the probability of occurrence for a distribution. The probability is a number between 0 and 1 (inclusive), with the default being 1. When this function is added to the parameters, the simulation will either generate a number based on the distribution and other parameters, or (if the probability is less than 1) the simulation may generate a 0 to denote that the event did not occur. Therefore, if the probability of occurrence is set to 0, the simulation will only generate 0 for each simulated trial. If it is .5 (50% probability of occurrence), around half of the trials will be 0 and the other half will be values based on the distribution.

Example:  `=rtaBeta(2,5,0,1,valLikelihood(.75))`

**valLOWERBOUND**

This function defines the lower truncation threshold for a distribution. In other words, a distribution will not simulate a value below the set lower bound. The lower bound can be any value in a distribution's domain (accepted values). For instance, the log-normal distribution accepts values greater than or equal to 0, thus including any value less than 0 for valLowerBound for the log-normal distribution will give the #VALUE! Error.

Example:  `=rtaNormal(0,1,valLowerBound(-2))
      =rtaNormal(0,1,valLowerBound(-2),valUpperBound(2))`

**valNAME**

This function names a distribution or result so that it can more easily be organized and found within the control panel. Any combination of words, spaces, numbers, or symbols can be used to create the name. All you need to do is type =valNAME(“ Blank “). Don’t forget the quotation marks!

Example:  `=rtaLognormal(10,1,valName(“Risk1”))
      =rtaResult(SUM(A1:A5),valName(“Total Cost”))`

**valPOINTESTIMATE**

This function specifies what value is shown within excel. Because distributions are built of a large sample of data and change dynamically in Argo, it is very difficult to keep a neat and uniform worksheet in the model. Point estimate solves this problem by placing a single value to represent the cell value at all times. The below example will show 0.7 in the cell instead of showing a trial from the simulation.

Example:  `=rtaExponential(0.7,valPointEstimate(0.7))`

**valSHIFT**

This function defines a shift parameter that can shift all of the distribution samples. This allows you to maintain the same distribution while shifting output to the appropriate one for the respective model.  The example below will have a distribution with a mean of 100.

Example:  `=rtaNormal(0,1,valShift(100))`

**valUPPERBOUND**

This function defines the upper truncation threshold for a distribution. In other words, a distribution will not simulate a value above the set upper bound. The upper bound can be any value and can be applied in a number of facets including cost and sale price forecasting.

Example:  `=rtaNormal(0,1,valUpperBound(2))
      =rtaNormal(0,1,valLowerBound(-2),valUpperBound(2))`

## Distribution Return Values
Similar to the **valPOINTESTIMATE** function, you can have each distribution in the workbook to display a point estimate at all times.  The default setting will display a random trial each time the worksheet is recalculated.  

On the Argo ribbon, select **Options** and select the **Cell Preferences** tab as shown below.  

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/options-cellpreferences.png"></div>

Under the section labeled "Distribution Return Values" select the drop down menu to select which value you want to be returned.

You can select to have the a Random Sample trial to be displayed (this is the default), mean, median, or mode.  

Note: the valPOINTESTIMATE will take precedence over the Distribution Return Values setting, i.e. if you set the Value Returned to **Mode** and a distribution set to `=rtaNormal(0,1,valPOINTESTIMATE(1))` the cell will return a 1 rather than the mode, which in this distribution would be 0.

## Continuous Distributions Types
All probability distributions can be classified as discrete probability distributions or as continuous probability distributions, depending on whether they define probabilities associated with discrete variables or continuous variables.

This section focuses on continuous probability distributions.  A continuous probability distribution can take on any value in a specified range.

### rtaBeta
This function defines a _beta distribution_ in the selected cell. The beta distribution is a family of continuous probability distributions defined on the interval _(Min, Max)_.  Two positive parameters, _Alpha and Beta_, determine a beta distribution’s shape. The beta distribution is often used to describe the distribution of an unknown probability parameter. For example, a beta distribution may be used to guess at the probability of success that is an input for a binomial distribution or Bernoulli distribution.

Parameters:
* _Alpha_ is one of the shape parameters. When _Alpha > Beta_, the distribution is left-skewed.
* _Beta_ is the other shape parameter. When _Beta > Alpha_, the distribution is right-skewed.
* _Min_ is the left endpoint of the interval where values can land
* _Max_ is the right endpoint of the interval where values can land

When _Alpha_ and _Beta_ are both greater than 1, the distribution is concentrated in the middle of the interval, and the distribution resembles most natural situations.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaBeta.png"></div>

### rtaBetaPERT
This function defines a _betaPERT_ distribution in the selected cell.  BetaPERT is a family of continuous probability distribution that takes the same inputs as a triangular distribution, yet it outputs a beta distribution, which is smoother than the triangular distribution and occurs naturally.

Parameters:
* _Min_ is the lowest possible value
* _Mode_ is the most likely value, where the peak of the distribution will fall
* _Max_ is the highest possible value

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaBetaPERT.png"></div>

### rtaExponential
This function defines an _exponential distribution_ in the selected cell.  The exponential distribution is a continuous distribution with a strict lower limit at 0.  The probability of a value near 0 is high, but the distribution decays as values increase, so that the probability that a value falls in a higher range is near 0.  A faster decay _Rate_ means a higher probability of a value near 0 and a lower probability of a high value.

Parameters:
* _Rate_ is the speed at which the probability decays.  It must be positive.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaExponential.png"></div>

### rtaGamma
This function defines a _gamma distribution_ in the selected cell.  The gamma distribution is a continuous probability distribution with a strict lower bound, typically at 0.  Its applications include modeling wait times.  It is defined in terms of the gamma function with a _Shape_ parameter _k_ and a _Scale_ parameter _θ_:

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/EQgamma.png"></div>

Parameters:
* Shape is a positive parameter that, when lower, yields a more left-skew distribution
* Scale is a positive parameter that, when higher, yields a more dispersed distribution

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaGamma.png"></div>

### rtaLogistic
This function defines a _logistic distribution_ in the selected cell.  The logistic distribution is a symmetrical, continuous probability distribution whose cumulative distribution function is a logistic growth function.

Parameters:
* _Mean_ is the weighted average or “expected” value. In this case it coincides with the median and the mode
* _Scale_ is a parameter proportional to the standard deviation

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaLogistic.png"></div>

### rtaLognormal
This function defines a _log-normal distribution_ in the selected cell.  The log-normal distribution is a continuous probability distribution with a strict lower bound.  It produces a random variable whose logarithm is normally distributed.

Parameters:
* _LN Mean_ is the weighted average or “expected” value within the log-normal distribution
* _LN Standard Deviation_ measures the spread of the distribution and the likely dispersion of values within the log-normal distribution

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaLognormal.png"></div>

### rtaNormal
This function defines a _normal distribution_ in the selected cell.  A normal distribution is a symmetrical, continuous probability distribution that is often used as a first approximation to describe random variables that tend to cluster around a single mean value. 

Parameters:
* _Mean_ is the weighted average or “expected” value. In this case it coincides with the median and the mode
* _Standard Deviation_ measures the spread of the distribution and the likely dispersion

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaNormal.png"></div>

### rtaPareto
This function defines a _Pareto distribution_ in the selected cell.  The Pareto distribution is a continuous probability distribution with a strict lower limit. It is sometimes used to model the distribution of incomes and other financial factors. The Pareto distribution is defined with a scale or _Scale_ parameter xm and a _Shape_ parameter _α_ as follows

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/EQpareto.png"></div>

Parameters:
* _Scale_ is the positive real minimum value
* _Shape_ is a positive real parameter that, when higher, yields faster decay and a left-skewed concentration of probability toward the minimum value

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaPareto.png"></div>

### rtaStudent
This function defines a _Student’s t-distribution_ in the selected cell. The Student’s t-distribution is a symmetrical, continuous probability distribution. Its shape is similar to that of the normal distribution, but Student’s t-distribution has heavier tails. It arises in a variety of statistical estimation problems with the goal to estimate an unknown parameter, such as a mean value, when observed data has additive errors and the population standard deviation of these errors is unknown. 

Parameters:
* _Degree of Freedom_ is a number one less than the number of independent sample measurements: given n independent measurements, there are n-1 degrees of freedom. As degree of freedom grows, the Student’s t-distribution approaches the normal distribution with mean 0 and variance 1.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaStudent.png"></div>

### rtaTriangularAlt

### rtaTriangular
This function defines a _triangular distribution_ in the selected cell. The triangular distribution is a continuous probability distribution with lower limit _Min_, upper limit _Max_, and _Mode_. 

Parameters:
* _Min_ is the smallest possible value the variable could take
* _Mode_ is the most likely value for the variable
* _Max_ is the largest possible value the variable could take

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaTriangular.png"></div>

### rtaTriGen
This function defines a _Trigen distribution_ in the selected cell.  Trigen deals with a three-point estimate where the _Min_ and the _Max_ do not correspond to the smallest and largest possible values, but instead signify a confidence level.  Trigen adjusts the estimate to produce a broader triangular distribution that exceeds the original _(Min, Max)_ interval.

Parameters:
* _Min_ is the estimated low value.  The actual distribution will go lower
* _Mode_ is the estimated most likely value
* _Max_ is the estimated high value.  The actual distribution will go higher
* _Uncertainty Captured_ by the original three-point estimate is the portion (between 0 and 1) that fall inside the _(Min, Max)_ interval

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaTriGen.png"></div>

### rtaUniform
This function defines a _uniform distribution_ in the selected cell. The uniform distribution is a continuous probability distribution where any value between the _Min_ and the _Max_ has an equal probability of occurring.

Parameters:
* _Min_ is the lower limit value
* _Max_ is the upper limit value

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaUniform.png"></div>

### rtaWeibull
This function defines a _Weibull distribution_ in the selected cell.   The Weibull distribution is a continuous distribution with a strict lower bound, useful in reliability studies and quality control.

Parameters:
* _Shape_ is a positive number that alters the shape of the distribution
* _Scale_ is a positive number that stretches the distribution outward

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaWeibull.png"></div>

## Discrete Distribution Types
All probability distributions can be classified as discrete probability distributions or as continuous probability distributions, depending on whether they define probabilities associated with discrete variables or continuous variables.

This section focuses on discrete probability distributions.  A discrete probability distribution represents a countable number of values.

### rtaBernoulli
This function defines a _Bernoulli distributio_n in the selected cell. The Bernoulli distribution (sometimes called the “Yes-No” distribution) is a discrete, all-or-nothing probability distribution. With probability Probability, it takes on a value, _Impact_. With probability 1 – _Probability_, it takes on the value 0.

Parameters:
* _Impact_ is numeric value of the impact of the Bernoulli distribution
* _Probability_, between 0 and 1, denotes the probability that the impact will occur

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaBernoulli.png"></div>

### rtaBinomial
This function defines a _binomial distribution_ in the selected cell.  The binomial distribution is a discrete probability distribution representing the likely number of successes among a number of independent yes-no trials.  Each trial has the same _Probability_ of success.  Compare with hypergeometric distribution.

Parameters:
* _Trials_ gives the number of independent trials
* _Probability_ is the likelihood (between 0 and 1) that any given trial succeeds

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaBinomial.png"></div>

### rtaCategorical
This function defines a _categorical distribution_ in the selected cell.  The categorical distribution is a customized discrete probability distribution.  The user specifies some number of possible outcome values, and assigns to each value a weight that determines its relative probability of occurring.

Parameters:
_Value – Weight Pairs_ is a bracketed list (“array”) of the outcomes and their weights, in the form {value, weight, value, weight…}.  Alternatively, _Value – Weight Pairs_ may reference a table.  Since the weights represent relative probabilities, they need not sum to 1.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaCategorical.png"></div>

### rtaGeometric
This function defines a _geometric distribution_ in the selected cell.  The geometric distribution is a discrete probability distribution concerned with the number of failed trials that precede a successful one.  If each trial is independent with the same probability of success, and trials continue until one succeeds, then the geometric distribution predicts how many failures come first.

Parameters:
* _Probability_ is the likelihood of success on each trial.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaGeometric.png"></div>

### rtaHypergeometric
This function defines a _hypergeometric distribution_ in the selected cell.  The hypergeometric distribution is a discrete probability distribution representing the likely number of successes when trials are conducted without replacement on population whose members can be classified into two categories.  The hypergeometric distribution differs from the binomial distribution because the tested members are distinct: they are drawn without replacement.

Parameters:
* _Successes_ is the number of potential successes in the Population.  If one of these members is tried, the result will be a success.
* _Trials_ is the number of members drawn and tested.
* _Population_ is the total number of members from which the sample is drawn.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaHypergeometric.png"></div>

### rtaNegBinomial
This function defines a _negative binomial distribution_ in the selected cell.  The negative binomial distribution is a discrete distribution that measures the expected number of failures before a certain number of successes are achieved, in a situation where each independent trial has the same probability of success.

Parameters:
* _Successes_ is the number that, until that many successes are achieved, we count the failures
* _Probability_ is the likelihood of success on any of the independent trials.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaHypergeometric.png"></div>

### rtaPoisson
This function defines a _Poisson distribution_ in the selected cell.  The Poisson distribution is a discrete probability distribution with a strict lower bound at 0.  In some situations, events occur at a regular average rate, yet independent of the last event.  The Poisson distribution represents the number of these events that will occur in a fixed time interval.

Parameters:
* _Rate_ is the expected number of events in the interval, based on the known average rate.  It is also the mean of the distribution.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaPoisson.png"></div>

### rtaUniformDiscrete
This function defines a _uniform discrete distribution_ in the selected cell.  The uniform discrete distribution is a probability distribution that returns each of the integers in its range with equal likelihood.

Parameters:
* _Min_ is a limit that no value can fall below
* _Max_ is a limit that no value can fall above

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distributions/rtaUniformDiscrete.png"></div>