<div align="center">

# Hi 👋, I'm Vanshika Sohal

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=800&color=7AA2F7&center=true&vCenter=true&width=600&lines=AI%2FML+Engineering+Student;Computer+Vision+%7C+Deep+Learning;Uncertainty-Aware+%26+Explainable+AI;Building+Full-Stack+ML+Applications" alt="AI/ML Engineering Student, Computer Vision, Deep Learning" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/vanshika-sohal-97066a323/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github)](https://github.com/VanshikaSohal)
[![LeetCode](https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=white)](https://leetcode.com/u/jMxhNPQdZf/)
[![Email](https://img.shields.io/badge/Email-Say_Hi-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vanshika07sohal@gmail.com)

**[About](#about) • [Stack](#stack) • [Projects](#projects) • [Achievements](#achievements) • [Stats](#stats)**

</div>

---

<a id="about"></a>
## 💫 About Me

- 🎓 3rd year B.Tech CSE student at **Thapar Institute of Engineering & Technology**, Patiala
- 🤖 Interested in **Machine Learning, Deep Learning and Computer Vision**
- 🔬 Exploring **Multi-Object Tracking, Bayesian Inference and Diffusion Models**
- 🧠 I care about honest evaluation, uncertainty and explainability
- 📚 Strengthening my DSA, ML and AI engineering foundations

---

<a id="stack"></a>
## ⚙️ Tech Stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

**AI / ML / Vision**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLOv8-111F68?style=flat-square)

**Web, Data & Tools**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaFX](https://img.shields.io/badge/JavaFX-007396?style=flat-square)
![Oracle](https://img.shields.io/badge/Oracle_XE-F80000?style=flat-square)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

<a id="projects"></a>
## 🚀 Featured Projects

> 👇 Click a project to expand it.

<details>
<summary><b>🔬 Multi-Object Tracking on MOT17</b> — 3 trackers benchmarked</summary>
<br>

Compared Kalman Filter, DiffMOT (diffusion-based) and BoTSORT + FastReID pipelines, all using YOLOv8n detections, on 7 MOT17 training sequences with TrackEval.

| Tracker | HOTA | IDF1 | MOTA |
|---|---|---|---|
| Kalman + YOLOv8n | 42.03 | 50.71 | **42.42** |
| DiffMOT | 33.62 | 37.74 | 40.90 |
| BoTSORT + FastReID | **43.61** | **52.66** | 40.83 |

**Takeaway:** appearance features gave the best association and identity scores, while the Kalman baseline kept the best MOTA.

📄 Research manuscript on diffusion-based trajectory refinement under review.

[**Code →**](https://github.com/VanshikaSohal/VIDEOTRACKING) • [**Live Demo →**](https://vanshikasohal.github.io/VIDEOTRACKING/)

</details>

<details>
<summary><b>🩺 DermaAI</b> — uncertainty-aware skin lesion classifier 🚧 In progress</summary>
<br>

`PyTorch` `DenseNet121` `MC Dropout` `Grad-CAM` `LIME` `FastAPI` `React` `Supabase`

- Fine-tuned DenseNet121 on HAM10000 (7 classes) with a lesion-level split and zero lesion overlap: **81.2% test accuracy, 0.657 macro F1**
- MC Dropout (T=50) with Green/Yellow/Red triage: **94.0% accuracy in Green** vs 56.4% in Red
- **93.6% of misclassified melanomas** were routed to Yellow or Red for review
- Building a dashboard where uncertain cases go to a dermatologist

*Research project, not a medical diagnostic tool.*

[**Code →**](https://github.com/riya-core/project-revival)

</details>

<details>
<summary><b>📈 Smart Portfolio Decision Support</b> — ML forecasting + portfolio optimization</summary>
<br>

- XGBoost, LightGBM, LSTM and GRU forecasts on 25 S&P 500 stocks (2015–2024), combined with a Bayesian-bootstrap ensemble
- SLSQP and PSO optimization, backtested with 10 bps transaction costs

| Strategy (net of costs) | Sharpe |
|---|---|
| Equal weight (1/N) | **2.07** |
| SLSQP + Ensemble | 1.77 |
| S&P 500 (SPY) | 1.74 |

**Takeaway:** equal weighting beat the ML strategy on Sharpe in this test period. The gap was not statistically significant.

[**Code →**](https://github.com/VanshikaSohal/Smart-Portfolio-Decision-Support)

</details>

<details>
<summary><b>🎓 CampusPulse</b> — student-faculty management desktop app</summary>
<br>

`Java 17` `JavaFX 21` `Oracle XE` `JDBC` `Maven`

- **Students:** marks, attendance, low-attendance alerts and chat with faculty (with attachments)
- **Faculty:** manage marks and attendance, CSV import/export, backup and restore
- Raw JDBC throughout, with no frameworks or ORM

[**Code →**](https://github.com/VanshikaSohal/CampusPulse)

</details>

<details>
<summary><b>💰 EMI & Loan Eligibility Prediction</b> — full-stack ML web app</summary>
<br>

`React` `Flask` `scikit-learn` `Render`

- Linear Regression estimates EMI, then Random Forest decides loan approval
- About **80% test accuracy**, served through a Flask REST API

[**Code →**](https://github.com/VanshikaSohal/EMI-AND-LOAN-PREDICTION) • [**Live Demo →**](https://emi-and-loan-prediction-4qva.onrender.com/) *(first load may take ~50s)*

</details>

<details>
<summary><b>➕ More projects</b> — Malaria detection & HealthSetu</summary>
<br>

- 🩸 [**Malaria Cell Classification**](https://github.com/VanshikaSohal/Predictor-for-Malaria-Cells): CNN on 27,558 NIH cell images with MC Dropout, Grad-CAM, LIME, SHAP, FastAPI, Gradio and TensorFlow Lite
- 🛡️ [**HealthSetu (SIH 2025)**](https://github.com/VanshikaSohal/Ayush-fhir-terminology-portal): contributed to a portal connecting Indian traditional medicine terminology with ICD-11 and FHIR workflows

</details>

---

<a id="achievements"></a>
## 🏆 Achievements & Activities

- 🥇 **Finalist**, AI for Sustainability Hackathon 2026, Canadian University Dubai
- 🚀 **Adobe Hackathon 2026**, advanced to Round 2
- 💻 **GirlScript Summer of Code 2025**, open-source contributor
- 🇮🇳 **Smart India Hackathon 2025**, cleared the internal round
- 🌟 Selected for the **Unstop Mentorship Program**
- 🏅 **Best Management Award**, Shoonya 5.0, TMS Thapar Society

---

<a id="stats"></a>
## 📊 GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=VanshikaSohal&show_icons=true&theme=tokyonight&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=VanshikaSohal&layout=compact&theme=tokyonight&hide_border=true)

![GitHub Streak](https://streak-stats.demolab.com?user=VanshikaSohal&theme=tokyonight&hide_border=true)

---

*“Great things are done by a series of small things brought together.”* — Vincent van Gogh

</div>
