# Distribution Functions
An uncertain element in your model may take on range of possible values: some more likely, some less likely.  When you enter this variable into Argo, you choose its probability distribution function from the wide selection of Argo distribution functions.  Although the cell on your spreadsheet displays a single number, the distribution represents a large sample of possible values that the simulation will produce.  The available distributions in Argo can take on many shapes and to represent the real-world system you are modeling.

**Table of Contents**
* [Distribution Functions](#distribution-functions)
  * [Defining a Distribution](#defining-a-distribution)
  * [Distribution Val Functions](#distribution-val-functions)
  * [Distribution Return Values](#distribution-return-values)
  * [Continuous Distribution Types](#continuous-distribution-types)
    * [rtaBeta](#rtabeta)
    * [rtaBetaPERT](#rtabetapert)
    * [rtaExponential](#rtaexponential)
    * [rtaGamma](#rtagamma)
    * [rtaLogistic](#rtalogistic)
    * [rtaLognormal](#rtalognormal)
    * [rtaNormal](#rtanormal)
    * [rtaPareto](#rtapareto)
    * [rtaStudent](#rtastudent)
    * [rtaTriangularAlt](#rtatriangularalt)
    * [rtaTriangular](#rtatriangular)
    * [rtaTriGen](#rtatrigen)
    * [rtaUniform](#rtauniform)
    * [rtaWeibull](#rtaweibull)
  * [Discrete Distribution Functions](#discrete-distribution-functions)
    * [rtaBernoulli](#rtabernoulli)
    * [rtaBinomial](#rtabinomial)
    * [rtaCategorical](#rtacategorical)
    * [rtaGeometric](#rtageometric)
    * [rtaHypergeometric](#rtahypergeometric)
    * [rtaNegBinomial](#rtanegbinomial)
    * [rtaPoisson](#rtapoisson)
    * [rtaUniformDiscrete](#rtauniformdiscrete)

## Defining a Distribution
You can enter an Argo distribution in several ways.  First, you may type the function directly into the cell.  This method offers no description of the distribution, so use it only if you are familiar with the order of the parameters.  Second, you may use the Excel Function Wizard, where the distributions are described and the parameters are listed by name. Third, you may select **Distribution** from the Argo tab, which shortcuts to the appropriate menu in the Excel Function Wizard method.  Below are more detailed instructions for each of these three methods.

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

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/distribution-ex1.png"> <img src="https://github.com/boozallen/argo/wiki/images/distribution-ex2.png"></div>

The correct way to multiply two distributions together is to do so in a separate cell, shown below in cell D4 defined to be =D2*E2.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/multiply-distributions.png"></div>

It is **incorrect** to do any other operations in the same cell where a distribution is defined. Below shows an **incorrect way** to combine distributions in Argo.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/multiply-distributions-wrong.png"></div>

## Distribution Val Functions

## Distribution Return Values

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

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/rtaBeta.png"></div>

### rtaBetaPERT
This function defines a _betaPERT_ distribution in the selected cell.  BetaPERT is a family of continuous probability distribution that takes the same inputs as a triangular distribution, yet it outputs a beta distribution, which is smoother than the triangular distribution and occurs naturally.

Parameters:
* _Min_ is the lowest possible value
* _Mode_ is the most likely value, where the peak of the distribution will fall
* _Max_ is the highest possible value

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/rtaBetaPERT.png"></div>

### rtaExponential
This function defines an _exponential distribution_ in the selected cell.  The exponential distribution is a continuous distribution with a strict lower limit at 0.  The probability of a value near 0 is high, but the distribution decays as values increase, so that the probability that a value falls in a higher range is near 0.  A faster decay _Rate_ means a higher probability of a value near 0 and a lower probability of a high value.

Parameters:
* _Rate_ is the speed at which the probability decays.  It must be positive.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/rtaExponential.png"></div>

### rtaGamma
This function defines a _gamma distribution_ in the selected cell.  The gamma distribution is a continuous probability distribution with a strict lower bound, typically at 0.  Its applications include modeling wait times.  It is defined in terms of the gamma function with a _Shape_ parameter _k_ and a _Scale_ parameter _θ_:

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/EQgamma.png"></div>

Parameters:
* Shape is a positive parameter that, when lower, yields a more left-skew distribution
* Scale is a positive parameter that, when higher, yields a more dispersed distribution

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/rtaGamma.png"></div>

### rtaLogistic
This function defines a _logistic distribution_ in the selected cell.  The logistic distribution is a symmetrical, continuous probability distribution whose cumulative distribution function is a logistic growth function.

Parameters:
* _Mean_ is the weighted average or “expected” value. In this case it coincides with the median and the mode
* _Scale_ is a parameter proportional to the standard deviation

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/rtaLogistic.png"></div>

### rtaLognormal
This function defines a _log-normal distribution_ in the selected cell.  The log-normal distribution is a continuous probability distribution with a strict lower bound.  It produces a random variable whose logarithm is normally distributed.

Parameters:
* _LN Mean_ is the weighted average or “expected” value within the log-normal distribution
* _LN Standard Deviation_ measures the spread of the distribution and the likely dispersion of values within the log-normal distribution

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/rtaLognormal.png"></div>

### rtaNormal
This function defines a _normal distribution_ in the selected cell.  A normal distribution is a symmetrical, continuous probability distribution that is often used as a first approximation to describe random variables that tend to cluster around a single mean value. 

Parameters:
* _Mean_ is the weighted average or “expected” value. In this case it coincides with the median and the mode
* _Standard Deviation_ measures the spread of the distribution and the likely dispersion

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/rtaNormal.png"></div>

### rtaPareto
This function defines a _Pareto distribution_ in the selected cell.  The Pareto distribution is a continuous probability distribution with a strict lower limit. It is sometimes used to model the distribution of incomes and other financial factors. The Pareto distribution is defined with a scale or _Scale_ parameter xm and a _Shape_ parameter _α_ as follows

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/EQpareto.png"></div>

Parameters:
* _Scale_ is the positive real minimum value
* _Shape_ is a positive real parameter that, when higher, yields faster decay and a left-skewed concentration of probability toward the minimum value

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/rtaPareto.png"></div>

### rtaStudent
This function defines a _Student’s t-distribution_ in the selected cell. The Student’s t-distribution is a symmetrical, continuous probability distribution. Its shape is similar to that of the normal distribution, but Student’s t-distribution has heavier tails. It arises in a variety of statistical estimation problems with the goal to estimate an unknown parameter, such as a mean value, when observed data has additive errors and the population standard deviation of these errors is unknown. 

Parameters:
* _Degree of Freedom_ is a number one less than the number of independent sample measurements: given n independent measurements, there are n-1 degrees of freedom. As degree of freedom grows, the Student’s t-distribution approaches the normal distribution with mean 0 and variance 1.

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/rtaStudent.png"></div>

### rtaTriangularAlt

### rtaTriangular
This function defines a _triangular distribution_ in the selected cell. The triangular distribution is a continuous probability distribution with lower limit _Min_, upper limit _Max_, and _Mode_. 

Parameters:
* _Min_ is the smallest possible value the variable could take
* _Mode_ is the most likely value for the variable
* _Max_ is the largest possible value the variable could take

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/rtaTriangular.png"></div>

### rtaTriGen
This function defines a _Trigen distribution_ in the selected cell.  Trigen deals with a three-point estimate where the _Min_ and the _Max_ do not correspond to the smallest and largest possible values, but instead signify a confidence level.  Trigen adjusts the estimate to produce a broader triangular distribution that exceeds the original _(Min, Max)_ interval.

Parameters:
* _Min_ is the estimated low value.  The actual distribution will go lower
* _Mode_ is the estimated most likely value
* _Max_ is the estimated high value.  The actual distribution will go higher
* _Uncertainty Captured_ by the original three-point estimate is the portion (between 0 and 1) that fall inside the _(Min, Max)_ interval

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/rtaTriGen.png"></div>

### rtaUniform
This function defines a _uniform distribution_ in the selected cell. The uniform distribution is a continuous probability distribution where any value between the _Min_ and the _Max_ has an equal probability of occurring.

Parameters:
* _Min_ is the lower limit value
* _Max_ is the upper limit value

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/rtaUniform.png"></div>

### rtaWeibull
This function defines a _Weibull distribution_ in the selected cell.   The Weibull distribution is a continuous distribution with a strict lower bound, useful in reliability studies and quality control.

Parameters:
* _Shape_ is a positive number that alters the shape of the distribution
* _Scale_ is a positive number that stretches the distribution outward

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/rtaWeibull.png"></div>