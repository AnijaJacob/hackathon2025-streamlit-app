# Source Code Directory

Place your main application code here. Structure can vary based on your tech stack:

## For Python (FastAPI/Flask/Django)
```
src/
├── main.py or app.py          # Main application entry point
├── api/                       # API endpoints
├── optimization/              # Optimization logic
├── utils/                     # Helper functions
└── models/                    # Data models (not ML models)
```

## For Node.js
```
src/
├── server.js or app.js        # Main server file
├── routes/                    # API routes
├── optimization/              # Optimization logic
├── utils/                     # Helper functions
└── models/                    # Data models
```

## For Streamlit
```
src/
├── app.py                     # Main Streamlit app
├── pages/                     # Multi-page apps
├── optimization/              # Optimization logic
└── utils/                     # Helper functions
```

## Required Components
- Main entry point file in root or src/
- Optimization logic for your track (RGM price optimization or LTE marketing optimization)
- API endpoints: `POST /optimize` and `GET /health`
- Input validation and error handling