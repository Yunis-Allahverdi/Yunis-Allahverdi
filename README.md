<h1 align="center">Hi, I'm Yunis Allahverdi</h1>

<p align="center">
  <b>ML / AI Engineer</b> · reinforcement learning · computer vision · applied ML for real-world systems
  <br/>
  📍 Baku, Azerbaijan
</p>

<p align="center">
  <a href="https://link.springer.com/chapter/10.1007/978-3-032-31319-5_21"><img src="https://img.shields.io/badge/Springer-Published_paper-005A9C?style=flat-square&logo=springer&logoColor=white" alt="Springer paper"/></a>
  <img src="https://img.shields.io/badge/Holberton_School-ML_Teaching_Assistant-E0003C?style=flat-square" alt="Holberton ML TA"/>
  <img src="https://img.shields.io/badge/Focus-AI_for_robots_%26_drones-6E40C9?style=flat-square" alt="Focus"/>
</p>

---

I build ML systems end to end, from data and models to evaluation and a working demo. Most of my recent work applies AI to physical systems: RL controllers for robot arms in simulation and vision models for drones. I also build practical ML tools, such as AI-assisted VAT reconciliation for accountants.

- 🔬 Co-author of a **Springer CCIS** paper on fairness in AI recruitment (AIDT 2026)
- 🧑‍🏫 **Machine Learning Teaching Assistant** at Holberton School, running weekly peer-led ML sessions
- 🥈 **2nd place, Baku Metro Hackathon**, team lead
- 🚀 **NASA Space Apps Challenge 2026** participant (AI/ML and degradation modeling)

---

## 🔭 Featured projects

### 🦾 [DegradeRL](https://github.com/Yunis-Allahverdi/DegradeRL): RL vs. classical control when robot motors slowly weaken

<p align="center">
  <img src="https://raw.githubusercontent.com/Yunis-Allahverdi/DegradeRL/main/videos/03_side_by_side.gif" width="720" alt="DegradeRL demo: IK vs IK + RL residual vs joint locking"/>
</p>

A 7-DOF Franka Panda in **MuJoCo** loses torque in one joint (87 → 10 Nm). Classic IK fails silently and drops to **30%** success. My **IK + SAC residual policy** raises that to **~52%** and keeps **98%** on a healthy arm. Kinematics are written from scratch, and the benchmark covers 30 training runs on Kaggle.

`MuJoCo` `Stable-Baselines3 (SAC)` `Gymnasium` `NumPy`

---

| Project | What it does | Links |
|---|---|---|
| 🧾 **[MÜHASİB+](https://github.com/Yunis-Allahverdi/muhasib_plus)** | Auditable VAT reconciliation of 1C records against e-taxes: rules, fuzzy matching, and an LLM for the hard cases. **99–100%** record accuracy on synthetic data, **96.6%** on a real company month, **0 missed discrepancies**. Built for NeuroBridge Baku 2026. | [![Live demo](https://img.shields.io/badge/▶_Live_demo-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://muhasibplus.streamlit.app/) |
| ⚖️ **[AIDT 2026: Fairness in AI Recruitment](https://github.com/Yunis-Allahverdi/AIDT2026_Conference_ML_Research)** | Code behind our Springer paper. Six classifiers, pre-, in- and post-processing bias mitigation (fairlearn), and a composite **Fairness Impact Score (FIS)** metric. | [![Paper](https://img.shields.io/badge/Paper-Springer-005A9C?style=flat-square)](https://link.springer.com/chapter/10.1007/978-3-032-31319-5_21) |
| 🦅 **[QartalVision](https://github.com/Yunis-Allahverdi/qartal-vision)** | RGB vs. thermal UAV detection: how many pixels **YOLO11** needs to find a person or car, and how high a drone can fly before it loses the target. Also includes ByteTrack tracking and a PID gimbal target lock. | Code |
| 🧑‍🚀 **[NurtureAI Space](https://github.com/NurtureAISpace/NurtureAISpace.github.io)** | NASA Space Apps 2026: astronaut health monitoring, a crew dashboard and vitamin degradation forecasting. My part: AI/ML and degradation modeling. | [![Dashboard](https://img.shields.io/badge/▶_Dashboard-1F6FEB?style=flat-square)](https://nurtureaispace.github.io) [![App](https://img.shields.io/badge/Astronaut_app-1F6FEB?style=flat-square)](https://nurtureaispace.github.io/app/) [![Slides](https://img.shields.io/badge/Slides-555?style=flat-square)](https://nurtureaispace.github.io/slides.html) |
| 🚇 **[Metron](https://github.com/Yunis-Allahverdi/Metro-Hackathon-Project)** | Baku Metro cashback platform that rewards off-peak travel. A gradient-boosting model predicts station density, and a FastAPI + PostgreSQL backend handles the coin economy. **2nd place**, Baku Metro Hackathon. | Code |

---

## 🛠️ Tech stack

| | |
|---|---|
| **ML / DL** | PyTorch · scikit-learn · XGBoost · fairlearn · Pandas · NumPy |
| **Reinforcement learning & simulation** | Stable-Baselines3 · Gymnasium · MuJoCo |
| **Computer vision** | Ultralytics YOLO · OpenCV · ByteTrack |
| **LLMs & apps** | LLM APIs · Streamlit · FastAPI |
| **Data & tools** | Python · SQL / PostgreSQL · Jupyter · Kaggle · Git |

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,opencv,fastapi,postgres,git,vscode&theme=dark" alt="tech icons"/>
</p>
