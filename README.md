📖 Quran-Recommender-v1

📌 Description

The **Quran Recommender (v1)** is a simple Python-based project that suggests relevant Quranic verses based on the user’s current emotional state.
It uses a CSV dataset that maps **emotions** (e.g., sad, anxious, happy) to **Quranic verses** and references, helping users find comfort, guidance, and inspiration.

---

📂 Project Structure

```
Quran-Recommender-v1/
│── Quran Recommender (v1).ipynb     # Jupyter Notebook with code  
│── Quran Recommender (v1).csv       # Dataset (emotion → verse mapping)  
│── requirements.txt                 # Project dependencies  
│── README.md                        # Project documentation  
```

---

⚙️ Installation & Dependencies

1. Clone the repository:

   ```bash
   git clone https://github.com/abdullahq-mlworks/Quran-Recommender-v1.git
   cd Quran-Recommender-v1

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
---

🚀 Usage

Run the Jupyter Notebook:

```bash
jupyter notebook "Quran Recommender (v1).ipynb"
```

Inside the notebook:

* The program will ask:

  How do you feel ? e.g (sad, anxious, hopeless, angry, happy, thankful, scared)

* Enter your current emotion.
* The system will display the matching **Quranic verse(s)** from the dataset.

---

📦 Requirements

pandas
openpyxl

---

🌟 Example Output

How do you feel ? sad  

Verse: "So verily, with hardship, there is ease."  
Reference: Surah Ash-Sharh (94:6)  

---

✨ Future Improvements

* Add **more emotions and verses** for better coverage
* Support **multi-language (Urdu / Arabic / English)**
* Build a **Flask/Django web app version**
* Add a **random ayah suggestion** feature

---

