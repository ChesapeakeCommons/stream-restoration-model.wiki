Protocol 1 provides credit for projects occurring in first- through third-order streams with perennial flow that stabilize banks and prevent sediment erosion in actively degrading channels.

See complete [2019 Protocol 1 Guidance](https://chesapeakestormwater.net/wp-content/uploads/dlm_uploads/2020/03/PROTOCOL-1-MEMO_WQGIT-Approved_revised-2.27.20_clean_w-appendices.pdf).

View [source code.](https://github.com/ChesapeakeCommons/stream-restoration-model/blob/master/app/modules/prevented_sediment/utilities.py)

### Inputs

| Name | Type | Description |
| :--- | :--- | :--- |
| `banks` | array | An array of `bank` objects (see below). |

**Bank values**

| Name | Type | Description |
| :--- | :--- | :--- |
| `bulk_density_of_soil` | float/integer | Bulk density of bank soil measured in pounds per cubic foot (lbs/ft<sup>3</sup>). |
| `bank_erosion_rate` | float/integer | Bank erosion rate measured in pounds per foot per year (lbs/ft/year). |
| `eroding_bank_length` | float/integer | Eroding bank length measured in feet (ft). |
| `eroding_bank_height` | float/integer | Eroding bank height measured in feet (ft). |
| `nitrogen_concentration` | float/integer | **Default:** 0. |
| `phosphorus_concentration` | float/integer | **Default:** 0. |

### Outputs

| Name | Type | Description |
| :--- | :--- | :--- |
| `tss_lbs_reduced` | float | Annual reduction in pounds of total suspended solids (`tss`). If multiple banks are provided, this number will be the aggregate of all `tss` reductions. |
| `tn_lbs_reduced` | float | Annual reduction in pounds of total nitrogen (`tn`). If multiple banks are provided, this number will be the aggregate of all `tn` reductions. |
| `tp_lbs_reduced` | float | Annual reduction in pounds of total phosphorus (`tp`). If multiple banks are provided, this number will be the aggregate of all `tp` reductions. |

### Formulas

See [design example](https://chesapeakestormwater.net/wp-content/uploads/dlm_uploads/2021/07/Design-Example-for-Protocol-1-recent.pdf).

```python
# Calculate sediment load.

tss_lbs_reduced = bulk_density_of_soil * bank_erosion_rate * eroding_bank_length * eroding_bank_height

# Convert erosion rate to nutrient loading rates.
#
# The measured nutrient values of the sediments are:
#  - 1.05 pounds TP/ton sediment
#  - 2.28 pounds TN/ton sediment

tn_lbs_reduced = (tss_lbs_reduced/2000.0) * nitrogen_concentration

tp_lbs_reduced = (tss_lbs_reduced/2000.0) * phosphorus_concentration

# Estimate stream restoration efficiency.
# Assume the efficiency of the restoration practice to be 50%.

tss_lbs_reduced = tss_lbs_reduced * 0.50

tn_lbs_reduced = tn_lbs_reduced * 0.50

tp_lbs_reduced = tp_lbs_reduced * 0.50
```