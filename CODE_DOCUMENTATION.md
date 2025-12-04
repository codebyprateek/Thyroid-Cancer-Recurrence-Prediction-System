# Code Structure & Technical Documentation

This document outlines the technical implementation of the ThyroGuard AI System.

## 1. Application Architecture
The project is a React-based SPA (Single Page Application) designed for speed and interactivity.

### Directory Map
- `client/src/pages/`
    - `ThyroidHome.tsx`: Landing page with project context.
    - `ThyroidDashboard.tsx`: Statistical overview using Recharts.
    - `ThyroidPredictor.tsx`: AI inference interface.
- `client/src/lib/thyroidData.ts`: Contains the static dataset and calculated statistics.

## 2. Algorithm Implementation

### Prediction Engine (`ThyroidPredictor.tsx`)
The recurrence probability is calculated using a deterministic algorithm based on clinical guidelines.

**Scoring Logic:**
```typescript
let score = 0;

// 1. Clinical Risk Assessment (Baseline)
if (risk === "High") score += 40;
if (risk === "Intermediate") score += 20;

// 2. Response to Therapy (Critical Factor)
// "Structural Incomplete" means cancer is still detectable
if (response === "Structural Incomplete") score += 35; 
if (response === "Biochemical Incomplete") score += 25;

// 3. Risk Modifiers
if (age > 45) score += 10; // Age is a risk factor for thyroid cancer
if (hxRadiotherapy) score += 15; // Prior radiation increases risk
if (stage !== "I") score += 10; // Advanced stage = higher risk

// 4. Final Probability
const probability = Math.min(98, Math.max(2, score));
```

### Data Visualization (`ThyroidDashboard.tsx`)
We use `recharts` to render complex medical data.
- **Pie Chart:** Shows the distribution of patients across Low, Intermediate, and High-risk categories.
- **Bar Chart:** Visualizes the recurrence rate specific to each risk group, highlighting the effectiveness of risk stratification.

## 3. Data Structure
The patient data is typed strictly in TypeScript to ensure reliability.

```typescript
export interface PatientData {
  id: number;
  age: number;
  gender: "M" | "F";
  thyroidFunction: string;
  pathology: string;
  risk: "Low" | "Intermediate" | "High";
  response: string;
  recurred: boolean;
}
```

## 4. Future Implementation Plan
To deploy this as a medical device (Software as a Medical Device - SaMD):
1.  **Backend:** Implement a Python/Flask backend.
2.  **ML Model:** Train a **XGBoost Classifier** on the full dataset.
3.  **Compliance:** Ensure HIPAA compliance for data handling.
4.  **Integration:** Connect to Electronic Health Records (EHR) via FHIR standards.
