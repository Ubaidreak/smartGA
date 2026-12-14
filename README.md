# 🏢 IntelliStruct: AI-Powered Structural Engineering Co-Pilot

IntelliStruct is an intelligent design assistant and sanity-checking tool built to bridge the gap between traditional civil engineering heuristics and machine learning. 

## 🚀 The Problem
Junior structural engineers waste hours guessing initial member sizes and running repetitive trial-and-error analyses. Furthermore, catastrophic unit errors (e.g., confusing Newtons and Kilonewtons) often slip through initial modeling phases.

## 💡 The Solution
IntelliStruct acts as a multi-layered engineering co-pilot:
1. **Unit-Sanity Guardrails:** Automatically flags impossible loads and unit-conversion blunders.
2. **Machine Learning Recommender:** Uses a trained Random Forest Regressor to predict optimal structural member depths based on historical design patterns.
3. **Practical Post-Processor:** Enforces real-world construction standards (e.g., rounding beam depths to standard 150mm increments, minimum 150mm slabs, and material compliance checks).
4. **Materials Science Brain:** Predicts 28-day concrete compressive strength (MPa) based on mix proportions using real-world UCI benchmark data.

## 🛠️ Tech Stack
- **Python**
- **Scikit-Learn (Random Forest Regressor)**
- **Pandas & NumPy**
- **Joblib (Model Persistence)**

## 📂 Project Structure
- `/models` - Contains the saved machine learning model (.pkl)
- `/src` - Core engine logic and rules
- `README.md` - Project documentation
