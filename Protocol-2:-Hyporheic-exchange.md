Protocol 2 provides credit for projects that include design features to promote denitrification during base flow.

See complete [2020 Protocol 2 Guidance](https://chesapeakestormwater.net/wp-content/uploads/dlm_uploads/2020/10/FINAL-Approved-Group-4-Memo_10.27.20.pdf).

View [source code.](https://github.com/ChesapeakeCommons/stream-restoration-model/blob/master/app/modules/denitrification/utilities.py)

### Site-specific reduction factors

**Site specific discount factors for adjusting the denitrification rate (Parola et al, 2019)**

*Effective hyporheic zone N credit = (Base rate) (EHZ) (Bf) (Hf) (Af)*

| Baseflow reduction factor | B<sub>f</sub> | Floodplain height factor<sup>1</sup> | H<sub>f</sub> | Aquifer conductivity reduction factor<sup>2</sup> | A<sub>f</sub> |
| :--- | :--- | :--- | :--- | :--- | :--- 
| Perennial baseflow 	| 1.0 | 0 - 0.75 ft | 1.0 | cobbly gravel, gravel, gravelly sand, sand and peat | 1.0 |
| Baseflow in all but late summer/fall | 0.75 | 0.76 ft - 1.00 ft | 0.75 | gravelly silt, silty sand or loamy sand, sandy loam, and organic silt with no coarse material layer connected to the streambed | 0.60 |
| Baseflow in winter/spring | 0.50 | 1.01 ft - 1.25 ft | 0.50 | clayey gravel, sandy silt, sandy clay loam, loam, silt loam, and silt with no coarse material layer connected to the streambed | 0.40 |
| Baseflow only during wet seasons | 0.25 | 1.26 ft - 1.50 ft | 0.10 | sandy clay, clay loam, silty clay loam, organic clay with no coarse material layer connected to the streambed | 0.10 |
| Flow only during runoff events | 0.10 | > 1.50 ft | 0.00 | silty clay and clay with no coarse material layer connected to the streambed | 0.01 |

<strong><sup>1</sup></strong> The floodplain height factor is determined by the restored floodplain height (Hf) above the streambed riffle elevations or low flow water surface elevations. Additional streambed feature elevations, like those at a run in sand bed channels or streambeds comprised of silty clay, also may be used to determine the restored floodplain height. Low base-flow (lowest 10% of flows) could also be used as a suitable alternative.

<strong><sup>2</sup></strong> This refers to an aquifer capacity factor based on the dominant materials within the streambed and below the floodplain soil of the EHZ. Where coarse grain aquifer layers are not directly connected to the channel, the factor should be determined based on the soil texture at the elevation of the streambed using NRCS standard texture classifications (Schoeneberger, et al, 2012).

"Base rate" is the mean areal floodplain denitrification rate (lbs/sq foot/yr), as recommended by Group 4.


### Inputs

| Name | Type | Description |
| :--- | :--- | :--- |
| `floodplain_sq_ft` | float/integer | Area of the restored floodplain measured in square feet (ft<sup>2</sup>). |
| `channel_sq_ft` | float/integer | Area of the restored channel measured in square feet (ft<sup>2</sup>). |
| `brf` | float/integer | Baseflow reduction factor. |
| `fhf` | float/integer | Floodplain height factor. |
| `acrf` | float/integer | Aquifer conductivity reduction factor. |

### Outputs

| Name | Type | Description |
| :--- | :--- | :--- |
| `tn_lbs_reduced` | float | Annual reduction in pounds of total nitrogen. |

### Formulas

See [design example](https://chesapeakestormwater.net/wp-content/uploads/dlm_uploads/2021/07/P2-DESIGN-EXAMPLE.pdf).

```python
# Apply denitrification rate.

floodplain_tn = floodplain_sq_ft * 0.00269

channel_tn = channel_sq_ft * 0.00269

# Apply site-specific discount factors.

total_floodplain_tn = brf * fhf * acrf * floodplain_tn

total_channel_tn = brf * fhf * acrf * channel_tn

# Calculate total nitrate removed.

tn_lbs_reduced = total_floodplain_tn + total_channel_tn
```