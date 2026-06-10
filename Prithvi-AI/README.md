![](logo.png)

# 🌾 Prithvi: Your AI-Powered Farming Assistant 🌾

Prithvi is an advanced agricultural assistance platform designed to empower farmers with cutting-edge technology and data-driven insights. It helps farmers make informed decisions about water management, crop market trends, disease prediction, and connects them with a community of like-minded individuals for discussions and advice.



## 🚀 Features & Screenshots

### 🏠 Home Page Dashboard
The home portal serves as the primary hub, providing direct navigation to core agricultural modules.
![Home Page](screenshots/home.png)

### 🌊 Water Management
Provides AI-powered predictions for future water availability, region-based flood analysis, and interactive historical trends visualization.
![Water Management](screenshots/water_management.png)

### 🌾 Crop Market Analysis
Suggests suitable crops to plant based on soil type, acreage, and growing season, accompanied by live search market sentiment reports.
![Crop Market Analysis](screenshots/crop_market_analysis.png)

### 🦠 Disease Prediction (Crop Doctor)
An image-based disease diagnostic system that analyses plant photos and returns geographical treatment recommendations.
![Disease Prediction](screenshots/disease_prediction.png)

### 💬 Chatbot Assistance (Prithvi AI)
An instant-response farmer chatbot utilizing the Gemini generative model with text and image input support.
![Chatbot Assistance](screenshots/chatbot_assistance.png)

### 👩‍🌾 Farmer Community:
- **Connect with Other Farmers**: Share tips, ask questions, and learn from other farmers' experiences.
- **Group Discussions**: Participate in topic-based discussions like crop management, market trends, and more.

---

## 📋 How to Use the Application

1. **Water Management**:
   - Enter your acreage and crop, choose a season, and mark your location on the interactive map (or select live location).
   - Click "Predict Water Level" to load the analysis and custom charts.

2. **Crop Market Analysis**:
   - Provide your soil type and growing months.
   - Click "Get Crop Suggestions" to generate suggestions and trigger the Serper API market analysis.

3. **Disease Prediction**:
   - Upload a clear photo showing the affected areas of your plant.
   - Click "Analyze Crop" to fetch location-aware treatments.

4. **Farmer Community**:
   - Enter your community group name (or keep "General Farming") and your farm name to log in.
   - Write advice in the chat box and click "Share" to post it to Firestore.

---

## 🛠️ Installation Guide

### Prerequisites
- **Python 3.8+**
- **Firebase Admin SDK private key json file**
- **Gemini Generative AI API Key**
- **Serper Search API Key**

### Step-by-Step Instructions

1. **Clone the Repository**
   ```bash
   git clone https://github.com/harsha2973/Prithvi.git
   cd Prithvi
   ```

2. **Set up Virtual Environment**
   ```bash
   python -m venv .venv
   # On Windows
   .venv\Scripts\activate
   # On macOS/Linux
   source .venv/bin/activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure API Keys**
   Configure your Firebase, Gemini, and Serper API details in `app.py`.

5. **Run the Application**
   ```bash
   streamlit run app.py
   ```
