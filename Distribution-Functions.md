# Distribution Functions
An uncertain element in your model may take on range of possible values: some more likely, some less likely.  When you enter this variable into Argo, you choose its probability distribution function from the wide selection of Argo distribution functions.  Although the cell on your spreadsheet displays a single number, the distribution represents a large sample of possible values that the simulation will produce.  The available distributions in Argo can take on many shapes and to represent the real-world system you are modeling.

**Table of Contents**
* [Distribution Functions](#distribution-functions)
  * [Defining a Distribution](#defining-a-distribution)
  * [Distribution Val Functions](#distribution-val-functions)
  * [Distribution Return Values](#distribution-return-values)
  * [Continuous Distribution Types](#continuous-distribution-types)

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

MORE CONTENT HERE

## Distribution Val Functions

## Distribution Return Values

## Continuous Distributions Types
All probability distributions can be classified as discrete probability distributions or as continuous probability distributions, depending on whether they define probabilities associated with discrete variables or continuous variables.

This section focuses on continuous probability distributions.  A continuous probability distribution can take on any value in a specified range.

### rtaBeta
This function defines a beta distribution in the selected cell. The beta distribution is a family of continuous probability distributions defined on the interval (Min, Max).  Two positive parameters, Alpha and Beta, determine a beta distribution’s shape. The beta distribution is often used to describe the distribution of an unknown probability parameter. For example, a beta distribution may be used to guess at the probability of success that is an input for a binomial distribution or Bernoulli distribution.

Parameters:

_Alpha_ is one of the shape parameters. When _Alpha > Beta_, the distribution is left-skewed.
_Beta_ is the other shape parameter. When _Beta > Alpha_, the distribution is right-skewed.
_Min_ is the left endpoint of the interval where values can land
_Max_ is the right endpoint of the interval where values can land

When _Alpha_ and _Beta_ are both greater than 1, the distribution is concentrated in the middle of the interval, and the distribution resembles most natural situations.

<div style="text-align:center"><img src="https://github.com/boozallen/argo/wiki/images/rtaBeta.png"></div>