# Models Directory

**IMPORTANT: DO NOT MODIFY THE ML MODELS FROM ROUND 1**

Place your Round 1 ML models here:
- `volume_model.pkl` (or .joblib, .json, etc.)
- `elasticity_model.pkl`
- `powder_model.pkl`

These models must be used as-is for your optimization calculations.

## Usage Example
```python
# Load models for optimization
import pickle

with open('models/volume_model.pkl', 'rb') as f:
    volume_model = pickle.load(f)

with open('models/elasticity_model.pkl', 'rb') as f:
    elasticity_model = pickle.load(f)

with open('models/powder_model.pkl', 'rb') as f:
    powder_model = pickle.load(f)
```