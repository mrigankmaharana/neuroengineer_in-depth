# neuroengineer_in-depth
🧠 Practice repo for building neuroengineering depth - hands-on coding drills, honest mistake logs, and short notes on why I made each choice, written from memory without shortcuts. (Focus on numpy, pandas, scipy, scikit-learn, and torch) 

# Stack:
- `numpy`
- `pandas`
- `scipy`
- `scikit-learn`
- `torch`

# Rules for myself:
1. No AI autocomplete or code generation during drills. I will write from memory; using standard docs only if strictly stuck, then log what I had to look up.
2. No MNE-Python/FieldTrip wrappers in drills. I will implement referencing, filtering, epoching, and spectral features directly onto arrays.
3. I will check the data and splits before using it: verify array shapes, data types, missing values (NaNs), dead channels, and—when splitting for ML—make sure no recording session or group appears in both train and test.
4. Every drill gets a memo of what broke, the alternative I rejected, and why.
