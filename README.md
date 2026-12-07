<div align="center">

<img src="assets/header.svg" width="100%" alt="Zeeshan Muhammad, AI Researcher and Engineer"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=20&duration=3200&pause=900&color=2C5364&center=true&vCenter=true&width=640&lines=I+turn+signals%2C+images+and+text+into+working+AI+systems;Computer+Vision+%E2%80%A2+Medical+Imaging+%E2%80%A2+Wearable+Health;Human-Robot+Collaboration+%E2%80%A2+LLMs+for+Healthcare;From+dataset+%E2%86%92+model+%E2%86%92+app+%E2%86%92+robot" alt="Typing intro"/></a>

[![Email](https://img.shields.io/badge/Email-muhammadzeeshan%40kunsan.ac.kr-0A66C2?style=flat-square&logo=gmail&logoColor=white)](mailto:muhammadzeeshan@kunsan.ac.kr)
[![Lab](https://img.shields.io/badge/AI%20Convergence%20Lab-Kunsan%20National%20University-2c5364?style=flat-square&logo=academia&logoColor=white)](https://ai-convergence-lab.github.io/)
[![GKS](https://img.shields.io/badge/GKS-Global%20Korea%20Scholar-c8102e?style=flat-square)](#)
[![Profile views](https://komarev.com/ghpvc/?username=zeeshan-muhd&style=flat-square&color=2c5364&label=Profile+views)](#)

</div>

---

## 👋 About me

I'm an **AI researcher and engineer** who builds complete systems, not just models.
I take a problem from **raw data → trained model → working app or robot → published result**.

- 🎓 **M.S. researcher**, Department of AI Convergence, **Kunsan National University** (South Korea), AI Convergence Lab
- 🏅 **GKS (Global Korea Scholarship)** Master's scholar
- 🧠 B.S. background in **Computer Science & Engineering**, with hands-on **computer vision** experience (model training, data pipelines)
- 🔬 Current research: **wearable stress sensing** and **robots that adapt to people**
- 🌍 Open to work across **computer vision, medical imaging, digital health, robotics and LLMs**

> *My focus right now is health and robotics, but my toolkit is general: if a problem has data and needs AI, I can build the system for it.*

---

## 🧭 What I work on

<table>
<tr>
<td width="50%" valign="top">

### 👁️ Computer Vision & Medical Imaging
Detection, segmentation and classification; dataset building and cleaning; training and evaluating deep models on GPUs; vision for robots with depth cameras.

### ⌚ Wearable & Digital Health (IoMT)
Smartwatch sensing (PPG, IBI, EDA, SpO2), HRV analysis, signal filtering, stress estimation, and Wear OS + Android apps that collect clean research data.

</td>
<td width="50%" valign="top">

### 🤖 Human-Robot Collaboration
Collaborative robot control (Fairino FR5), closed-loop adaptation from human signals, camera-based task monitoring, and multi-person task allocation.

### 💬 LLMs for Healthcare
Evaluating large language models in clinical settings: why benchmark scores don't always carry over to real use, and how to test them properly.

</td>
</tr>
</table>

---

## 🚀 Featured work

```mermaid
flowchart LR
    W["⌚ Smartwatch<br/>IBI · EDA · SpO2"] --> P["📱 Phone app<br/>HRV · stress"]
    P --> S["🧠 Stress model<br/>on lab PC"]
    C["📷 Wrist camera<br/>task backlog"] --> S
    S --> R["🤖 FR5 cobot<br/>speed · task sharing"]
    R -. "worker reacts" .-> W
```

| | Project | Summary | Stack | Status |
|---|---|---|---|---|
| ⌚ | **VitaLink** | Galaxy Watch + Android app for research-grade heart data: beat-to-beat intervals, **SDNN / RMSSD**, EDA, SpO2, stress index, session history, CSV export. Two watches can stream to one PC at once. | Kotlin · Wear OS · Samsung Health Sensor SDK | 🟢 In research use |
| 💓 | **BeatSense** | Beginner-friendly watch + phone capture app for student researchers: continuous capture, motion-artifact filtering, step-by-step guidance. | Kotlin · Wear OS | 🟡 Active |
| 🤖 | **Stress-Adaptive Cobot** | The FR5 robot slows down or speeds up based on the worker's live stress score, using a stable banded controller with hysteresis. | Python · Fairino SDK | ✅ Published (SMA 2026) |
| ⚙️ | **CARE-Cell** | Two-person assembly cell. The robot delivers parts and **shifts work to a helper** when the main worker is stressed or falling behind, combining camera backlog and physiology. | Python · RealSense · ML | 🔵 Ongoing study |
| 📖 | **Systematic review** | Closed-loop physiological adaptation in collaborative robots: what has been tried, what works, what's missing. | PRISMA | 🔵 In preparation |

---

## 📄 Publications

**Stress-Aware Speed Adaptation of a Collaborative Robot Using Smartwatch HRV and EDA**
**Zeeshan Muhammad**, Han-Gue Jo\*
*Proceedings of the 2026 Korean Smart Media Society Fall Conference (2026 한국스마트미디어학회 추계학술대회)*

![Venue](https://img.shields.io/badge/SMA-Fall%202026-2c5364?style=flat-square) ![Type](https://img.shields.io/badge/type-conference%20paper-555?style=flat-square) ![Robot](https://img.shields.io/badge/robot-Fairino%20FR5-FF6F00?style=flat-square) ![Watch](https://img.shields.io/badge/wearable-Galaxy%20Watch%208-1428A0?style=flat-square)

<details>
<summary><b>Summary</b></summary>

A closed-loop system that sets the speed of a Fairino FR5 collaborative robot from the operator's stress, measured with a consumer smartwatch.
- **Sensing:** Galaxy Watch 8 streams heart-beat intervals and EDA to a phone.
- **Stress score:** RMSSD drop and EDA rise, each compared with the person's own rolling baseline.
- **Control:** a four-band controller (Calm, Intermediate, High, Critical) with hysteresis and debounce, applied only between robot motion cycles, so speed never jitters.
- **Result:** on real hardware, robot speed followed the operator from calm to fatigued correctly and without oscillation.

</details>

<details>
<summary><b>Cite (BibTeX)</b></summary>

```bibtex
@inproceedings{muhammad2026stressaware,
  title     = {Stress-Aware Speed Adaptation of a Collaborative Robot Using Smartwatch HRV and EDA},
  author    = {Muhammad, Zeeshan and Jo, Han-Gue},
  booktitle = {Proceedings of the Korean Smart Media Society Fall Conference},
  year      = {2026}
}
```

</details>

**In preparation**
- **Z. Muhammad**, H.-G. Jo. *Systematic review on closed-loop physiological adaptation in collaborative robots.*

---

## 🛠️ Toolkit

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**AI / ML**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

**Computer Vision**
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=for-the-badge&logo=yolo&logoColor=white)
![MONAI](https://img.shields.io/badge/MONAI-Medical%20Imaging-00A0B0?style=for-the-badge)
![Intel RealSense](https://img.shields.io/badge/Intel%20RealSense-0071C5?style=for-the-badge&logo=intel&logoColor=white)

**Data & Signals**
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Mobile & Wearables**
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Wear OS](https://img.shields.io/badge/Wear%20OS-4285F4?style=for-the-badge&logo=wearos&logoColor=white)
![Samsung Health](https://img.shields.io/badge/Samsung%20Health%20SDK-1428A0?style=for-the-badge&logo=samsung&logoColor=white)

**Robotics, Tools & Fabrication**
![Fairino](https://img.shields.io/badge/Fairino%20FR5-Cobot-FF6F00?style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Bambu Lab](https://img.shields.io/badge/3D%20Printing-Bambu%20Lab-00AE42?style=for-the-badge)

<details>
<summary><b>🔧 Hardware I work with</b></summary>

| Area | Equipment |
|---|---|
| Compute | Workstation with 2 × NVIDIA RTX 4090 |
| Wearables | Samsung Galaxy Watch 8 · Galaxy S23 Ultra |
| Robot | Fairino FR5 cobot · DH-Robotics PGEA-100-40 electric gripper |
| Perception | Intel RealSense D435i (wrist-mounted) |
| Fabrication | Bambu Lab X2D with AMS 2 Pro |

</details>

---

## 🌱 Right now

- 🔭 Building **CARE-Cell**, a stress- and workload-aware robot assembly cell
- ✍️ Writing a **systematic review** on physiological adaptation in cobots
- 📈 Improving stress-model accuracy with public datasets (WESAD, PhysioNet)
- 🧪 Exploring **medical imaging** and **LLM evaluation** as next research lines
- 🤝 Open to collaborations in **AI for health, computer vision and robotics**

---

## ⚡ Recent activity

<!--START_SECTION:activity-->
<!--END_SECTION:activity-->

---

## 📊 GitHub stats

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-summary-card-output/github_dark/0-profile-details.svg"/>
  <img src="profile-summary-card-output/github/0-profile-details.svg" width="95%" alt="Profile details"/>
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-summary-card-output/github_dark/3-stats.svg"/>
  <img src="profile-summary-card-output/github/3-stats.svg" height="170" alt="GitHub stats"/>
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-summary-card-output/github_dark/1-repos-per-language.svg"/>
  <img src="profile-summary-card-output/github/1-repos-per-language.svg" height="170" alt="Repos per language"/>
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-summary-card-output/github_dark/4-productive-time.svg"/>
  <img src="profile-summary-card-output/github/4-productive-time.svg" height="170" alt="Most productive time"/>
</picture>

<img src="https://streak-stats.demolab.com?user=zeeshan-muhd&hide_border=true&theme=transparent&ring=2c5364&fire=2c5364&currStreakLabel=2c5364" alt="GitHub streak" height="165"/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zeeshan-muhd/zeeshan-muhd/output/github-snake-dark.svg"/>
  <img src="https://raw.githubusercontent.com/zeeshan-muhd/zeeshan-muhd/output/github-snake.svg" width="95%" alt="Contribution animation"/>
</picture>

</div>

---

<div align="center">

**Let's build something that helps people.**
📫 [muhammadzeeshan@kunsan.ac.kr](mailto:muhammadzeeshan@kunsan.ac.kr) · 🏫 [AI Convergence Lab](https://ai-convergence-lab.github.io/)

<img src="assets/footer.svg" width="100%" alt=""/>

</div>
