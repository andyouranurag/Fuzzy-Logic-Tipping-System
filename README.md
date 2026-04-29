## Project Overview

The system uses the `scikit-fuzzy` library to implement a fuzzy inference system (FIS). It takes two input variables:
- **Quality:** A rating from 0 to 10 for the food quality.
- **Service:** A rating from 0 to 10 for the service quality.

Based on these inputs, it calculates a recommended `tip` percentage, ranging from 0% to 25%.

## Dependencies

- `numpy`
- `scikit-fuzzy`

The `scikit-fuzzy` library is installed at the beginning of the notebook.

## How It Works

1.  **Fuzzy Variables:** `quality`, `service`, and `tip` are defined as fuzzy variables with their respective universes of discourse.
2.  **Membership Functions:** Membership functions (triangular in this case) are automatically generated for `quality` and `service`, and custom ones are defined for `tip` ('low', 'medium', 'high').
3.  **Fuzzy Rules:** A set of IF-THEN rules are established to define the relationship between input and output variables. For example:
    -   `IF (quality is poor OR service is poor) THEN (tip is low)`
    -   `IF (service is average) THEN (tip is medium)`
    -   `IF (service is good OR quality is good) THEN (tip is high)`
4.  **Fuzzy Inference:** The system uses these rules to infer a tip percentage based on specific input values for quality and service.

## Usage

Run the cells sequentially in the notebook. You can modify the `quality` and `service` input values in the cells before `tipping_simulation.compute()` to test different scenarios and observe the recommended tip.
