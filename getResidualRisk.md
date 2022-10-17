### getResidualRisk function documentation
___Updated 14/10/2022___

_The repository is maintained by Thomas Spargo (<thomas.spargo@kcl.ac.uk>) - please reach out with any questions._

___
#### Description
The `getResidualRisk` function is a simple function to facilitate calculation of the ADPenetrance disease model parameter `g`, which can be passed to the `useG` argument of the `adpenetrance` [function](https://github.com/ThomasPSpargo/adpenetrance/wiki/ADPenetrance) as an indication of disease risk for family members not inheriting the tested variant.
  
#### Usage examples

Estimate residual risk g from PA and MA directly:  
`getResidualRisk(PA, MA)`

Estimate residual risk g from PA and MA, calculating MA from values of MS, MF and PF: 
`getResidualRisk(PA, MS, MF, PF)`

#### Arguments

`PA` - Probability of a person from the sampled population of being affected. Required.

`MA` - Variant frequency in the *affected* state. Optional, see details.

`MF` - Variant frequency in the *familial* state. Optional, see details.

`MS` - Variant frequency in the *sporadic* state. Optional, see details.

`PF` - Probability of being familial if affected (i.e. the disease first-degree familiality rate).

  
#### Details

The ADPenetrance model parameter *g* can be calculated using this function. *g* is calculated based on:

$$\ 
g = PA \times (1-MA) .
$$

`PA` must always be supplied, to this function. `MA` can be provided directly or be calculated based on  sum of `MF` and `MS`, weighted by `PF`:

$$\ 
MA = MF \times PF + MS \times (1-PF) .
$$

#### Output

A probability is returned (numeric between 0 and 1), which can be passed to the `useG` argument of the  `adpenetrance` function.

For further details, see the `adpenetrance` [documentation](https://github.com/ThomasPSpargo/adpenetrance/wiki/ADPenetrance) and the associated manuscript ([1](https://doi.org/10.1101/2021.03.16.21253691)).

___
#### References
1. Spargo, T. P., Opie-Martin, S., Lewis, C. M., Iacoangeli, A., & Al-Chalabi, A. (2021). Calculating variant penetrance using family history of disease and population data. *medRxiv* 2021.03.16.21253691; doi: 10.1101/2021.03.16.21253691