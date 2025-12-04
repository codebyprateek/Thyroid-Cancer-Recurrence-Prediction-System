# Thyroid Cancer Recurrence Prediction System

## 📌 Project Overview
This project is a medical machine learning application designed to assist clinicians in predicting the likelihood of thyroid cancer recurrence in patients. By analyzing post-treatment data, it helps in identifying high-risk individuals who may need closer monitoring.

### 🚀 Clinical Objective
To build a binary classification system that predicts if a patient will experience cancer relapse (`Recurred: Yes/No`) based on 16 clinical biomarkers.

## 🛠 Tech Stack
- **Frontend:** React, TypeScript, Tailwind CSS
- **Visualization:** Recharts (Medical Dashboard)
- **Logic:** Custom Weighted Scoring Algorithm (Client-side Prototype)
- **UI Library:** Shadcn/UI, Lucide Icons

## 📂 Project Structure
```
├── client/
│   ├── src/
│   │   ├── components/layout/  # Thyroid-specific layouts
│   │   ├── pages/              # Clinical Views
│   │   ├── lib/thyroidData.ts  # Mock dataset & statistics
│   │   └── App.tsx             # Routing
├── thyroid_project_report/     # Full Documentation
└── README.md                   # This file
```

## 📊 Features
1.  **Clinical Analytics Dashboard:** Visualizes patient demographics, pathology distribution, and risk stratification.
2.  **Recurrence AI Predictor:** Interactive form that calculates a risk probability score based on inputs like Age, Stage, Response to Therapy, and Pathology.
3.  **Medical UI Design:** Clean, trust-inspiring interface optimized for clinical settings.

## 🔧 Setup & Installation
1.  Clone the repository.
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Run the development server:
    ```bash
    npm run dev
    ```

## 📝 License
MIT License - For educational and research purposes only.
