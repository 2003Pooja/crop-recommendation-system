🌾 Crop Recommendation System :
A simple Machine Learning–based web application that recommends the best crop to grow based on soil nutrients and environmental conditions.

🚀 Overview :
This project uses a Random Forest Classifier trained on the Crop Recommendation Dataset to predict suitable crops using parameters like:
Nitrogen (N), Phosphorus (P), Potassium (K), Temperature, Humidity, pH, Rainfall
The model is integrated with a Flask web application for easy user interaction.

🖥️ Tech Stack :
Python, Flask
scikit-learn, NumPy, Pandas
HTML, CSS

📂 Project Structure :
app3.py                # Flask Application
model.pkl              # Trained ML Model
templates/             # HTML Templates
static/                # CSS/Assets
final crop report.pdf  # Project Documentation

⚙️ How to Run :
git clone https://github.com/2003Pooja/crop-recommendation-system.git
cd crop-recommendation-system
pip install -r requirements.txt
python app3.py
Open in browser:
👉 http://127.0.0.1:5000/

🔐 Login
Username: admin
Password: admin123

⭐ Features :
Predicts suitable crop using ML
Simple web interface
High-accuracy Random Forest model
Easy to use and deploy

✨ Future Work :
Mobile app
IoT integration
Real-time weather data
