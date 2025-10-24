
# Insurance Premium Prediction API
A FastAPI powered by machine learning to predict insurance premiums based on user inputs such as age, BMI, smoking status, and region. Built with FastAPI, containerized via Docker, and deployed on Render.

# Deployed Link
https://insurance-premium-api-7qz0.onrender.com

Features
Predict insurance premium via /predict POST endpoint

Input validation with Pydantic schemas

Dockerized for easy deployment

Hosted live on Render

Technologies Used
Python 3.10+

FastAPI for building the API

Pydantic for data validation

Scikit-learn for ML model

Docker for containerization

Render for deployment

API Endpoints

Endpoint	Method	Description

/	GET	Health check / root endpoint

/predict	POST	Predict insurance premium

Example Request Payload

json
{
  "age": 62,
  "weight": 78,
  "height": 1.5,
  "income_lpa": 10,
  "smoker": true,
  "city": "Hyderbad",
  "occupation": "government_job"
}
Example Response
json
{
  "predicted_premium": 3400.45
}

# Running Locally Using Docker

bash
docker build -t insurance-premium-api .

docker run -p 8000:8000 insurance-premium-api

Access API at http://localhost:8000

Without Docker

bash

pip install -r requirements.txt

uvicorn app:app --reload

Project Structure

text
insurance-premium-api/
│
├── app.py
├── Dockerfile
├── model/
├── schema/
├── config/
├── requirements.txt
└── README.md

Author
Yashwanth Singh
Machine Learning Enthusiast | Python Developer

