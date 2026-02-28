# 🏔️ Rexburg Date Ideas & AI Wingman

> **"Our mission is to take the stress out of the 'where' and 'when,' allowing couples to focus on the 'who' and 'why.'"**

A modern, student-focused web application designed for the BYU-Idaho community to discover local date ideas and generate personalized invitations using AI.

## ✨ Key Features

* **Curated Date Gallery:** Filter local Rexburg activities by budget, category (Outdoor, Food, Games, etc.), car requirements, and season.
* **AI Wingman:** A real-time invitation generator powered by **Google Gemini 2.5 Flash-Lite**.
* **Dynamic Customization:** * **Tone Slider:** Adjusts the invitation style from "Formal & Polite" to "Playful & Charismatic."
    * **Context Injection:** Users can add specific details (e.g., "met in CS class") that the AI weaves naturally into the text.
    * **Student Logic:** The AI is specifically prompted to generate messages that align with the social culture and standards of Rexburg.
* **Transparent to Solid UI:** A unique feedback loop where the AI generates "transparent" draft text as the user moves sliders, which becomes "solid" and copyable only once the user confirms the draft.

## 🚀 Tech Stack

* **Frontend:** HTML5, CSS3 (Custom Variables/Flexbox/Grid), Vanilla JavaScript.
* **AI Engine:** Google Gemini API (`gemini-2.5-flash-lite`).
* **Hosting:** GitHub Pages.

## 🛠️ How it Works

1.  **Filtering:** The app uses a filter engine to sort through a data array of Rexburg-specific activities.
2.  **Debounced API Calls:** To prevent overwhelming the Gemini API quota, the app uses a **1.5-second debounce timer**. This ensures the AI only triggers once the user has finished adjusting their settings.
3.  **Prompt Engineering:** The system instruction guides the AI to act as a "supportive peer," ensuring the generated SMS messages are socially appropriate and concise.

## 📦 Installation & Setup

1.  Clone the repository:
    ```bash
    git clone [https://github.com/YOUR_USERNAME/rexburg-dates.git](https://github.com/YOUR_USERNAME/rexburg-dates.git)
    ```
2.  Open `index.html` in your browser.
3.  **Note:** To use the AI features, a valid Gemini API Key must be defined in the `GEMINI_API_KEY` constant within the script.

## ⚖️ Hackathon Disclaimer
This project was developed for a hackathon. The API Key included in the source is for demonstration purposes. Users should generate their own keys at [aistudio.google.com](https://aistudio.google.com).
