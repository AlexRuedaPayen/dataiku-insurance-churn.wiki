# 01_DATA_UNDERSTANDING

## Initial dataset

We first take data in "insurance_panel_raw"

- Which columns are identifiers rather than explanatory variables?
> - Metro_code 
> - col_0 (to remove)
> - PolID 
- Which numerical columns are actually categorical?
> - gender 
> - car_2ndDriver_M 
> - Car_power_M 
> - num_policiesC 
> - metr_code
> - Policy_PaymentMethodA
> - Policy_PaymentMethodH 
> - appartment 
> - Retention 
> - Types
- Are there values that appear physically or logically impossible?
- Does the same identifier appear multiple times?
- Which variables might introduce target leakage?

