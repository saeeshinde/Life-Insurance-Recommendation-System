# 🏥 Life Insurance Recommender System

**Perfect for 4th Year CSE Students!** A full-stack web application that demonstrates ML concepts, frontend development, and backend APIs with Indian context.

## 🎯 Project Overview

This project showcases:
- **Frontend**: React.js with beautiful Indian luxury UI using Tailwind CSS
- **Backend**: Flask API with Python
- **ML Model**: RandomForestRegressor with synthetic, debiased training pipeline
- **Indian Context**: Rupee symbols, Indian insurance companies (LIC, HDFC Life, ICICI Prudential)

## 🚀 Features

### Frontend (React.js)
- Multi-step form with validation (simplified to essential questions)
- Beautiful Indian luxury UI with amber/orange color scheme
- Policy comparison and recommendations
- Responsive design for all devices
- Indian rupee symbols (₹) throughout

### Backend (Flask API)
- RESTful API endpoints
- CORS enabled for frontend communication
- ML-powered policy recommendations
- Indian insurance companies integration

### ML Model (Random Forest)
- **Feature Engineering**: Domain encodings for Indian insurance inputs
- **Preprocessing**: `StandardScaler` + scikit-learn `Pipeline`
- **Model**: `RandomForestRegressor` trained on realistic synthetic data
- **Debiasing**: Sample weighting across smoking/risk strata to reduce bias
- **Persistence**: Saved/loaded as `rf_pipeline.joblib`

## 🛠️ Tech Stack

### Frontend
- React.js 18
- Tailwind CSS
- JavaScript (ES6+)

### Backend
- Python 3.11+
- Flask 2.3.3
- Flask-CORS
- scikit-learn, numpy, joblib

### ML Concepts Demonstrated
- Feature Engineering
- Weighted Scoring
- Data Normalization
- Business Rule Implementation

## 📁 Project Structure

```
life-insurance-recommender/
├── frontend/                 # React.js application
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   │   ├── Common/      # Common components (ProgressBar)
│   │   │   ├── MultiStepForm/ # Form components
│   │   │   └── RecommendationCards/ # Policy display components
│   │   ├── pages/          # Page components
│   │   ├── App.js          # Main app component
│   │   └── App.css         # Global styles
│   ├── package.json
│   └── tailwind.config.js
├── backend/                 # Flask API
│   ├── app/
│   │   ├── services/       # ML service
│   │   ├── routes/         # API routes
│   │   └── main.py         # Flask app
│   └── requirements.txt
└── README.md
```

## 🚀 How to Run

### Prerequisites
- Node.js (for frontend)
- Python 3.13 (for backend)

### Frontend Setup
```bash
# Navigate to frontend directory
cd life-insurance-recommender/frontend

# Install dependencies
npm install

# Start the React development server
npm start
```
**Frontend will run on**: `http://localhost:3000`

### Backend Setup
```bash
# Navigate to backend directory
cd life-insurance-recommender/backend

# Install Python dependencies
pip install -r requirements.txt

# Start the Flask server
python app/main.py
```
**Backend will run on**: `http://127.0.0.1:8000`

#### Environment variables
- `RETRAIN_TOKEN` (optional): API key for retraining endpoint (default: `devtoken`).

#### Retraining the model (secure endpoint)
The backend exposes a protected endpoint to retrain the RandomForest on fresh synthetic data.

```bash
curl -X POST http://127.0.0.1:8000/api/retrain \
  -H "Content-Type: application/json" \
  -H "X-API-Key: devtoken" \
  -d '{"n_samples": 5000, "random_state": 123}'
```
- **n_samples**: size of synthetic dataset (default 2000)
- **random_state**: seed for reproducibility (default 42)

Trained pipeline is saved to: `backend/app/services/rf_pipeline.joblib`.

## 🎓 Educational Value for CSE Students

### ML Concepts Learned
1. **Feature Engineering**: Converting categorical data to numerical
2. **Weighted Scoring**: Implementing business logic in ML
3. **Data Preprocessing**: Handling different data types
4. **Model Evaluation**: Understanding scoring systems

### Full-Stack Development
1. **Frontend**: React components, state management, API integration
2. **Backend**: REST APIs, CORS, data processing
3. **Integration**: Frontend-backend communication

### Indian Context
- Indian insurance companies (LIC, HDFC Life, ICICI Prudential, SBI Life, Bajaj Allianz)
- Rupee currency formatting (₹)
- Indian income ranges (₹3 Lakhs - ₹30 Lakhs+)
- Indian coverage amounts (₹10 Lakhs - ₹2 Crore+)
- Indian premium budgets (₹2,000 - ₹30,000+ per month)

## 📊 ML Model Explanation

The recommender uses a RandomForest regression pipeline trained on realistic, debiased synthetic data:
- Encodes inputs like income ranges, coverage bands, premium budgets, smoking status, exercise, etc.
- Generates synthetic users with correlated features (e.g., higher income → higher coverage).
- Applies inverse-frequency sample weighting across smoking/risk groups to reduce bias.
- Persists and loads the trained pipeline automatically.

## 🎯 API Endpoints

- `GET /` - Welcome message
- `GET /health` - Health check
- `POST /api/ml_recommend` - ML-powered recommendations
- `POST /api/recommend` - Basic recommendations

## 💡 Learning Outcomes

After completing this project, you'll understand:
- How to build a full-stack web application
- Basic ML concepts and implementation
- API development with Flask
- Frontend development with React
- Indian business context in software development

## 🔧 Customization

You can easily extend this project by:
- Adding more insurance companies
- Implementing different ML algorithms
- Adding user authentication
- Integrating with real insurance APIs
- Adding more sophisticated UI features

## 📝 Form Structure

The application uses a simplified 5-step form:

1. **Personal Details**: Name, email, phone, age, income (₹)
2. **Health Details**: Smoking status, medical conditions, exercise
3. **Family Details**: Dependents, family size
4. **Financial Details**: Monthly expenses (₹), savings (₹), existing insurance
5. **Goals & Preferences**: Coverage amount (₹), premium budget (₹), risk tolerance

## 🎨 Design Features

- **Indian Luxury Theme**: Amber/orange color scheme
- **Rupee Integration**: All amounts in ₹ format
- **Clean UI**: Simplified design without unnecessary features
- **Responsive**: Works on all devices
- **Professional**: Perfect for portfolio presentation

## 📱 Contact Information

- **Email**: support@lifeguard.com
- **Phone**: +91 98765 43210
- **Copyright**: © 2025 LifeGuard. All rights reserved.

## 🚨 Troubleshooting

### Frontend Issues
```bash
# If npm start fails
cd frontend
npm install
npm start
```

### Backend Issues
```bash
# If Flask server fails
cd backend
pip install -r requirements.txt
python app/main.py
```

### Common Issues
- **CORS errors**: Make sure backend is running on port 8000
- **Module not found**: Run commands from correct directories
- **Port conflicts**: Check if ports 3000 and 8000 are available

## 📚 Notes for Students

This project is designed to be:
- **Beginner-friendly**: No complex ML libraries
- **Educational**: Well-commented code explaining concepts
- **Practical**: Real-world application
- **Indian-focused**: Relevant to Indian market
- **Portfolio-ready**: Professional-looking project for interviews

## 🎉 Success!

Once both servers are running:
1. Open `http://localhost:3000` in your browser
2. Fill out the insurance form with Indian details
3. Submit to see ML-powered recommendations
4. View policy details with Indian rupee formatting
5. Experience the luxury Indian UI design

**Perfect for showcasing your CSE skills in ML, frontend, and backend development!** 🚀

---

**Happy Coding! 🎓**