# 🌾 AgriGrow - Smart Agricultural Trading Platform

![AgriGrow Banner](https://img.shields.io/badge/Smart_India_Hackathon-AgriGrow-green?style=for-the-badge)
[![Live Demo](https://img.shields.io/badge/Live-Demo-blue?style=for-the-badge)](https://smart-india-hackathon-agri-grow.vercel.app/)
[![Stars](https://img.shields.io/github/stars/YuvrajCodes1925/AgriGrow?style=for-the-badge)](https://github.com/YuvrajCodes1925/AgriGrow/stargazers)

> An intelligent agricultural trading platform built for the Smart India Hackathon that empowers farmers with data-driven insights and fair market access.

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [Machine Learning Model](#-machine-learning-model)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

## 🌟 Overview

AgriGrow is a comprehensive agricultural trading platform designed to bridge the gap between farmers and markets. Built during the Smart India Hackathon, this platform leverages machine learning to provide price predictions, enabling farmers to make informed decisions about when and where to sell their produce.

### 🎯 Problem Statement

Farmers often face challenges in:
- Getting fair prices for their produce
- Understanding market trends and price fluctuations
- Accessing real-time market information
- Connecting directly with buyers
- Planning harvest and sales strategies

### 💡 Our Solution

AgriGrow addresses these challenges by providing:
- **Real-time price predictions** using ARIMA time series models
- **Historical price analysis** for better decision making
- **Direct market access** connecting farmers with buyers
- **User-friendly interface** accessible to farmers with basic digital literacy
- **Data-driven insights** for optimal selling strategies

## ✨ Features

### 🔮 Price Prediction
- Advanced ARIMA (AutoRegressive Integrated Moving Average) model for accurate price forecasting
- Historical data analysis using wholesale wheat prices dataset
- Trend visualization and pattern recognition
- Multi-day ahead predictions for better planning

### 📊 Market Intelligence
- Real-time market price updates
- Historical price trends and analytics
- Regional price comparison
- Seasonal price pattern analysis

### 🤝 Trading Platform
- Direct farmer-to-buyer connections
- Secure transaction management
- Quality verification system
- Rating and review mechanism

### 📱 User Experience
- Responsive web design for mobile and desktop
- Intuitive dashboard for farmers
- Multi-language support (planned)
- Offline functionality (planned)

## 🛠 Tech Stack

### Frontend
- **React.js** - Component-based UI development
- **CSS3** - Styling and responsive design
- **JavaScript (ES6+)** - Interactive functionality

### Backend & Data Science
- **Python** - Machine learning and data processing
- **Jupyter Notebook** - Model development and analysis
- **Pandas** - Data manipulation and analysis
- **Scikit-learn** - Machine learning implementation
- **Statsmodels** - ARIMA time series modeling

### Deployment
- **Vercel** - Frontend hosting and deployment
- **Git** - Version control

### Data
- **CSV** - Historical wholesale price data
- **Pickle** - Serialized ML model storage

## 📁 Project Structure

```
AgriGrow/
├── public/                          # Static assets
│   ├── index.html                   # HTML template
│   └── assets/                      # Images, icons, etc.
│
├── src/                             # Source code
│   ├── components/                  # React components
│   ├── pages/                       # Page components
│   ├── utils/                       # Utility functions
│   ├── styles/                      # CSS stylesheets
│   └── App.js                       # Main application component
│
├── arima_refined.ipynb              # ML model development notebook
├── arima_model.pkl                  # Trained ARIMA model
├── daily_wholesale_price_Wheat-upto_apr_2015.csv  # Training dataset
├── temp.py                          # Python utility scripts
│
├── package.json                     # Node.js dependencies
├── package-lock.json                # Locked dependency versions
├── yarn.lock                        # Yarn package manager lock
│
├── .gitignore                       # Git ignore rules
└── README.md                        # Project documentation
```

## 🚀 Installation

### Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v14.0 or higher)
- **npm** or **yarn**
- **Python** (v3.7 or higher) - for running ML models
- **Git**

### Step 1: Clone the Repository

```bash
git clone https://github.com/YuvrajCodes1925/AgriGrow.git
cd AgriGrow
```

### Step 2: Install Dependencies

Using npm:
```bash
npm install
```

Or using yarn:
```bash
yarn install
```

### Step 3: Install Python Dependencies (for ML model)

```bash
pip install pandas numpy scikit-learn statsmodels jupyter matplotlib seaborn
```

### Step 4: Run the Development Server

```bash
npm start
```

The application will open at `http://localhost:3000`

### Step 5: Build for Production

```bash
npm run build
```

This creates an optimized production build in the `build` folder.

## 📖 Usage

### For Farmers

1. **Sign Up/Login**: Create an account or login to access the platform
2. **View Price Predictions**: Check predicted prices for your crops
3. **Analyze Trends**: Review historical data and market trends
4. **List Produce**: Add your produce with details and expected quantity
5. **Connect with Buyers**: Receive and respond to buyer inquiries
6. **Complete Transactions**: Finalize sales through the platform

### For Buyers

1. **Browse Listings**: Search for available produce
2. **View Details**: Check quality ratings and farmer information
3. **Make Offers**: Submit purchase requests
4. **Communicate**: Chat with farmers directly
5. **Complete Purchase**: Arrange delivery and payment

### For Data Scientists

1. **Explore Notebook**: Open `arima_refined.ipynb` to see model development
2. **Retrain Model**: Use updated data to improve predictions
3. **Experiment**: Try different model parameters and features

## 🤖 Machine Learning Model

### ARIMA Model Overview

The project uses an **ARIMA (AutoRegressive Integrated Moving Average)** model for time series forecasting of agricultural commodity prices.

#### Model Components:
- **AR (AutoRegressive)**: Uses past values to predict future values
- **I (Integrated)**: Differencing to achieve stationarity
- **MA (Moving Average)**: Uses past forecast errors

#### Dataset:
- **Source**: `daily_wholesale_price_Wheat-upto_apr_2015.csv`
- **Period**: Historical wheat prices up to April 2015
- **Frequency**: Daily wholesale prices
- **Features**: Date, Price, Location, Market

#### Model Development Process:

```python
# Key steps in arima_refined.ipynb

1. Data Loading and Preprocessing
   - Load CSV data
   - Handle missing values
   - Convert date formats
   - Set datetime index

2. Exploratory Data Analysis
   - Visualize price trends
   - Check for seasonality
   - Identify patterns

3. Stationarity Testing
   - ADF test (Augmented Dickey-Fuller)
   - ACF/PACF plots
   - Differencing if needed

4. Model Training
   - Parameter selection (p, d, q)
   - Model fitting
   - Validation

5. Model Evaluation
   - RMSE (Root Mean Square Error)
   - MAE (Mean Absolute Error)
   - Residual analysis

6. Forecasting
   - Multi-step ahead predictions
   - Confidence intervals
```

#### Model Performance:
- **Accuracy**: High accuracy on historical validation data
- **Forecast Horizon**: 7-30 days ahead
- **Update Frequency**: Model can be retrained with new data

#### Using the Model:

```python
import pickle
import pandas as pd

# Load the trained model
with open('arima_model.pkl', 'rb') as file:
    model = pickle.load(file)

# Make predictions
forecast = model.forecast(steps=7)  # 7-day forecast
print(forecast)
```

## 🖼 Screenshots

### Dashboard
*Farmer dashboard showing price predictions and market trends*

### Price Prediction
*Interactive charts displaying ARIMA model forecasts*

### Marketplace
*Browse and connect with buyers/sellers*

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

### How to Contribute

1. **Fork the Repository**
   ```bash
   git clone https://github.com/YuvrajCodes1925/AgriGrow.git
   ```

2. **Create a Feature Branch**
   ```bash
   git checkout -b feature/AmazingFeature
   ```

3. **Commit Your Changes**
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```

4. **Push to the Branch**
   ```bash
   git push origin feature/AmazingFeature
   ```

5. **Open a Pull Request**

### Contribution Guidelines

- Follow the existing code style
- Write clear commit messages
- Add tests for new features
- Update documentation as needed
- Ensure all tests pass before submitting

### Areas for Contribution

- 🌐 Multi-language support
- 📱 Mobile app development
- 🤖 Advanced ML models (LSTM, Prophet)
- 📊 More crop types and datasets
- 🔒 Enhanced security features
- ♿ Accessibility improvements

## 🐛 Bug Reports & Feature Requests

Found a bug or have a feature request? Please open an issue on GitHub:

1. Check if the issue already exists
2. Use the appropriate issue template
3. Provide detailed information
4. Add relevant labels

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🏆 Acknowledgments

- **Smart India Hackathon** - For the opportunity and problem statement
- **Dataset Providers** - Agricultural market data contributors
- **Open Source Community** - For the amazing tools and libraries

## 📬 Contact

**Yuvraj** - Project Maintainer

- GitHub: [@YuvrajCodes1925](https://github.com/YuvrajCodes1925)
- Project Link: [https://github.com/YuvrajCodes1925/AgriGrow](https://github.com/YuvrajCodes1925/AgriGrow)
- Live Demo: [https://smart-india-hackathon-agri-grow.vercel.app/](https://smart-india-hackathon-agri-grow.vercel.app/)

## 🚀 Future Roadmap

### Phase 1 (Current)
- ✅ Basic platform functionality
- ✅ ARIMA price prediction
- ✅ Farmer-buyer connection

### Phase 2 (Next)
- 📱 Mobile application (React Native)
- 🌐 Multi-language support (Hindi, regional languages)
- 🔔 Real-time price alerts
- 💬 In-app chat system

### Phase 3 (Future)
- 🤖 Advanced ML models (LSTM, Prophet)
- 🌍 Weather integration for better predictions
- 📈 Crop yield prediction
- 🚜 IoT device integration
- 💳 Integrated payment gateway
- 🏛️ Government scheme integration

---

<p align="center">
  Made with ❤️ for farmers by <a href="https://github.com/YuvrajCodes1925">Yuvraj</a>
</p>

<p align="center">
  <i>Empowering farmers through technology and data-driven insights</i>
</p>

---

## 📊 Project Stats

![GitHub repo size](https://img.shields.io/github/repo-size/YuvrajCodes1925/AgriGrow)
![GitHub language count](https://img.shields.io/github/languages/count/YuvrajCodes1925/AgriGrow)
![GitHub top language](https://img.shields.io/github/languages/top/YuvrajCodes1925/AgriGrow)
![GitHub last commit](https://img.shields.io/github/last-commit/YuvrajCodes1925/AgriGrow)

---

**⭐ If you found this project helpful, please consider giving it a star!**
