# AgroBrain – Smart Farming Advisory System

AgroBrain is a machine learning-based smart farming advisory system designed to provide data-driven agricultural recommendations using soil parameters, weather information and predictive models.

The project aims to support farming decisions through crop recommendation, disease-risk assessment and irrigation advisory features.

## Key Features

- **Crop Recommendation:** Recommends suitable crops using soil parameters such as Nitrogen (N), Phosphorus (P), Potassium (K) and pH.
- **Disease Risk Assessment:** Provides predictive insights related to crop disease risk.
- **Irrigation Advisory:** Generates irrigation-related recommendations.
- **Weather Integration:** Incorporates live weather information.
- **AI-generated Explanations:** Uses an LLM integration to explain recommendations.

## Technology Stack

- **Programming:** Python
- **Machine Learning:** scikit-learn
- **Application:** Streamlit
- **Weather Integration:** OpenWeather API
- **LLM Integration:** Groq API
- **Data Processing:** Pandas, NumPy

## Project Structure

```text
AgroBrain/
├── app/
├── data/
├── models/
├── notebooks/
├── .gitignore
├── README.md
└── requirements.txt
```

## Installation and Usage

1. Clone the repository:

```bash
git clone https://github.com/shashank162228-cloud/AgroBrain-Smart-Farming-system.git
cd AgroBrain-Smart-Farming-system
```

2. Install the dependencies:

```bash
pip install -r requirements.txt
```

3. Configure the required API credentials locally. Do not commit API keys or secret files to GitHub.

4. Run the application:

```bash
streamlit run app.py
```

## Live Application

[AgroBrain – Streamlit Application](https://agrobrain-jyhvngxcwvhdf6bkqmh9ju.streamlit.app/)

## Project Type

Collaborative machine learning and smart agriculture project.

## Note

This project is intended as an academic and practical demonstration of machine learning applications in agriculture. Recommendations should be treated as decision-support information rather than a substitute for expert agricultural advice.
