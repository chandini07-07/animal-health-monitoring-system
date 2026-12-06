# Intelligent AI-Based Animal Health Monitoring and Care Recommendation System

## About the Project
An AI-based web application designed to assess animal health conditions using symptoms and health parameters and provide care recommendations.

## Key Features
- Animal health risk prediction using machine learning.
- Symptom extraction from user descriptions.
- Health assessment based on animal details and symptoms.
- Knowledge-base-driven care recommendations.
- Flask-based web interface.

## Technologies Used
- Python
- Flask
- XGBoost
- Scikit-learn
- HTML
- CSS
- Pandas

## Project Workflow
1. Enter animal details and health parameters.
2. Provide symptoms.
3. Process the input data.
4. Generate a health risk prediction using the trained XGBoost model.
5. Display care recommendations.

## Project Structure
- `app.py` – Flask application
- `templates/` – HTML pages
- `pet_health_agent.py` – Symptom extraction and agent logic
- `treatment_kb.py` – Care recommendation knowledge base
- `pet_health_research_model.pkl` – Trained machine learning model

## Disclaimer
This project is an academic prototype and is not a substitute for professional veterinary diagnosis or treatment.
