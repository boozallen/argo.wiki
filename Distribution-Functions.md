An uncertain element in your model may take on range of possible values: some more likely, some less likely.  When you enter this variable into Argo, you choose its probability distribution function from the wide selection of Argo distribution functions.  Although the cell on your spreadsheet displays a single number, the distribution represents a large sample of possible values that the simulation will produce.  The available distributions in Argo can take on many shapes and to represent the real-world system you are modeling.

# Defining a Distribution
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