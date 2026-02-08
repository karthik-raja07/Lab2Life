# 🧬 Lab2Life

**Turning lab numbers into daily action.**

Lab2Life is a lightweight AI-powered web application that converts confusing medical report values into **short, calm, and actionable lifestyle guidance** using the Gemini API. It is designed for patients who want clarity without medical jargon, diagnosis, or anxiety.

---

## 🚨 Problem

Medical reports often present only numbers and ranges. For non-medical users, this leads to:

* Confusion about what values mean
* Anxiety after seeing abnormal numbers
* No clear guidance on daily habits

Patients usually ask: *“What should I do now?”*

---

## 💡 Solution

Lab2Life bridges the gap between **medical data** and **everyday life**.

Given a medical report, the app:

* Summarizes what looks okay and what needs attention
* Generates **short, scannable lifestyle tips** (diet, activity, sleep)
* Highlights what to avoid
* Suggests when to consult a doctor and what to ask

⚠️ The app **does not diagnose** or prescribe medication.

---

## 🧠 How It Works

1. User pastes medical report values (text)
2. The report is sent to the **Gemini API**
3. Gemini reasons over the values using a constrained, patient-safe prompt
4. The response is displayed in a calm, readable layout

The focus is on **reasoning and clarity**, not complexity.

---

## 🛠️ Built With

* **HTML** – UI structure
* **CSS** – Clean, calm styling
* **JavaScript** – Logic and API calls
* **Gemini API (Gemini 2.5 Flash)** – Reasoning-based content generation
* **VS Code** – Development environment

---

## ▶️ How to Run Locally

1. Clone or download this repository
2. Open the folder in **VS Code**
3. Replace `YOUR_API_KEY` in `index.html` with your Gemini API key
4. Right-click `index.html` → **Open with Live Server**
5. Paste a medical report and click **Generate Lifestyle Plan**

---

## 🧪 Example Input

```
Hemoglobin: 10.5 g/dL
Cholesterol: 240 mg/dL
Fasting Sugar: 118 mg/dL
```

---

## 📤 Example Output

* Short summary of what needs attention
* 3 diet tips
* 2 activity tips
* 1 hydration/sleep tip
* Clear doctor consultation guidance

All in under **200 words**, optimized for patients.

---

## ⚠️ Disclaimer

Lab2Life is for **educational and lifestyle guidance purposes only**. It is not a substitute for professional medical advice, diagnosis, or treatment.

---

## 🌱 Future Improvements

* Report comparison over time
* Multi-language support
* Accessibility mode for elderly users
* Optional deployment for public access

---

## 🏁 Hackathon Note

This project was built as part of the **Gemini Hackathon** to demonstrate responsible, reasoning-focused use of the Gemini API in a real-world healthcare-adjacent use case.

---

**Made with care, clarity, and responsibility ❤️**
