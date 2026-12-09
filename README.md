# Clin Nutri AI (Nutrition AI)

An interactive Streamlit healthcare analytics web application developed by Noble Singh that predicts micronutrient deficiencies using trained Logistic Regression models and delivers personalized Indian dietary and lifestyle recommendations powered by Google Gemini.

## Key Features

* Real time deficiency prediction across six essential micronutrients: Vitamin A, Vitamin B6, Vitamin B12, Vitamin C, Vitamin D, and Iron
* Pretrained Scikit-learn Logistic Regression models loaded via Joblib (`model_A.joblib`, `model_B6.joblib`, `model_B12.joblib`, `model_C.joblib`, `model_D.joblib`, `model_IRON.joblib`)
* AI powered personalized nutrition coaching via Google Gemini (`gemini-2.5-flash`) covering fruits, vegetables, complete Indian meals, nuts and seeds, safe exercises, lifestyle advice, and foods to avoid
* Custom styled responsive Streamlit interface (`ui_style.py` and `.streamlit/config.toml`)

## Technology Stack

* **Frontend and App Framework:** Streamlit
* **Machine Learning:** Scikit-learn, Pandas, Joblib
* **Generative AI:** Google Generative AI (`google-generativeai`)

## Installation and Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/NobleSingh/ClinNutri-AI.git
   cd ClinNutri-AI
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Configure your Google Gemini API key by copying `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and adding your key, or by setting the `GOOGLE_API_KEY` environment variable.
4. Launch the Streamlit application:
   ```bash
   streamlit run app.py
   ```

## Author

**Noble Singh**
Computer Engineering Graduate, Guru Nanak Dev University, Amritsar
* GitHub: [NobleSingh](https://github.com/NobleSingh)
* LinkedIn: [Noble Singh](https://www.linkedin.com/in/noble-singh-6248aa295)
* Email: noblesingh2003@gmail.com

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
