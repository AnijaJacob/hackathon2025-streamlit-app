# Tests Directory

Include comprehensive tests for your application. Your tests will be evaluated for coverage and quality.

## Required Test Categories

### 1. Unit Tests
Test individual components and functions:
- Optimization logic (price/marketing optimization)
- Model loading and prediction functions
- Input validation functions
- Utility functions

### 2. API Tests
Test your API endpoints:
- `POST /optimize` with valid/invalid inputs
- `GET /health` endpoint
- Error handling and edge cases
- Response format validation

### 3. Integration Tests
Test complete workflows:
- End-to-end optimization scenarios
- Model loading and prediction pipeline
- Frontend-backend integration (if applicable)

## Example Structure

### Python (pytest)
```
tests/
├── __init__.py
├── test_optimization.py       # Test optimization logic
├── test_api.py               # Test API endpoints
├── test_models.py            # Test model loading
└── test_utils.py             # Test utility functions
```

### Node.js (Jest)
```
tests/
├── optimization.test.js
├── api.test.js
├── models.test.js
└── utils.test.js
```

## Running Tests
Include instructions in your main README on how to run tests:
```bash
# Python
pytest tests/

# Node.js
npm test

# Or custom command
python -m pytest tests/ -v
```