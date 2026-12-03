<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0f2027,50%:203a43,100%:2c5364&height=260&section=header&text=YOUSSRA%20%E2%80%A2%20AI%20LAB&fontSize=58&fontColor=00F5D4&animation=twinkling&fontAlignY=40&desc=I%20don%E2%80%99t%20write%20about%20AI.%20I%20ship%20it.&descSize=20&descAlignY=62" width="100%" alt="Youssra AI Lab"/>

<a href="https://portfolio-youssra.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&pause=1100&color=00F5D4&center=true&vCenter=true&width=760&lines=%24+booting+lab...+OK;What+happens+when+a+hospital+has+no+internet%3F;How+do+you+trust+an+LLM+agent+in+production%3F;Can+a+model+find+a+ship+it+has+never+seen%3F;Let%27s+build+AI+that+actually+works." alt="typing"/>
</a>

</div>

<br/>

```console
youssra@ai-lab:~$ ./boot.sh

[ OK ] Curiosity ............. loaded
[ OK ] Math background ....... loaded   (statistics · optimization)
[ OK ] LLM agents & RAG ...... online
[ OK ] Edge & healthcare AI .. online
[ OK ] Reliability mindset ... always on
[ !! ] Coffee ................ critically low

Welcome to my lab 🧪  Pick an experiment below.
```

---

## 🧭 What I believe

> **1. A model isn't finished when it trains.** It's finished when you can prove it's reliable.
> **2. The best AI works where it's hardest** — offline, private, resource-constrained, high-stakes.
> **3. If you can't measure it, you can't ship it.** Evaluation is a feature, not an afterthought.

---

## 🧪 The experiments

<details open>
<summary><b>🕵️ Experiment 01 — The Log Detective</b> &nbsp;·&nbsp; <i>an AI agent that reads network logs so humans don't have to</i></summary>

<br/>

**The problem:** optical networks produce mountains of logs. Finding the root cause of an incident is slow, manual detective work.

**What I built:** **LogAI**, an agent that digs through the logs, analyses them and helps troubleshoot, wrapped in an interactive app.

```mermaid
flowchart LR
    A[📄 Raw logs<br/>hundreds of MB] --> B[🧹 Python + SQL pipelines]
    B --> C[🤖 LLM agent]
    C --> D{{⚖️ Is it reliable?<br/>stats + LLM-as-a-Judge}}
    D --> E[⚡ FastAPI]
    E --> F[🖥️ Next.js app]
```

**The twist:** I didn't just build the agent, I built the **framework to judge it**.
**Result:** analysis time down by **85%**.

`Python` `PostgreSQL` `LLM agents` `FastAPI` `Next.js`
</details>

<details>
<summary><b>🌙 Experiment 02 — A hospital with no internet</b> &nbsp;·&nbsp; <i>MedGemma-Sentinel</i></summary>

<br/>

**The question:** what if clinical AI had to work in a rural clinic with no connection, no cloud, and strict privacy?

**The idea:** two complementary AI companions built on Google's **MedGemma**:

| 🌙 Night Sentinel | ☀️ Day Assistant |
|---|---|
| Watches over nocturnal monitoring and flags anomalies | Helps analyse clinical information and supports decisions |

**Obsessions:** edge deployment · privacy · reliability · running on modest hardware.

`MedGemma` `Multimodal AI` `Edge AI`
</details>

<details>
<summary><b>🛰️ Experiment 03 — Finding ships from space</b> &nbsp;·&nbsp; <i>CNNs vs Vision-Language Models</i></summary>

<br/>

**The question:** can a model detect a ship it was never trained on, just from a text prompt?

**What I did:** pitted classic CNN approaches against **Grounding DINO** (open-vocabulary, zero-shot) on satellite imagery, and measured everything with **mAP** and **IoU**.

`PyTorch` `OpenCV` `Grounding DINO` `Computer Vision`
</details>

<details>
<summary><b>🌊 Experiment 04 — Opening the black box</b> &nbsp;·&nbsp; <i>maritime pollution risk</i></summary>

<br/>

**What I did:** trained **XGBoost** models on AIS vessel data to estimate pollution risk, then used **SHAP** to answer the question that matters: *why did the model decide that?*

`XGBoost` `SHAP` `Geospatial analysis`
</details>

<details>
<summary><b>🎓 Experiment 05 — A tutor for every bac student</b> &nbsp;·&nbsp; <i>Almo3alim</i></summary>

<br/>

**The idea:** an AI learning assistant for Moroccan baccalaureate students: explanations, exercises, quizzes, with **RAG** over real course material and conversational memory so it remembers where the student is stuck.

`LLMs` `RAG` `FAISS` `LangChain`
</details>

<details>
<summary><b>🏗️ Experiment 06 — From notebook to production</b> &nbsp;·&nbsp; <i>healthcare ML platform</i></summary>

<br/>

An end-to-end prediction platform: data processing → training → experiment tracking → reproducible deployment.

`TensorFlow` `MLflow` `Airflow` `Docker` `PostgreSQL`
</details>

<sub>👉 Each experiment will link to its repo once published. Check my <a href="https://github.com/Youssratafih?tab=repositories">repositories</a>.</sub>

---

## 🔁 How I build AI

```mermaid
flowchart LR
    A([🎯 Real problem]) --> B([🧹 Data])
    B --> C([🧠 Model])
    C --> D([📏 Evaluate])
    D --> E([🚀 Deploy])
    E --> F([👁️ Monitor])
    F -.learn.-> B
    D -.not good enough.-> C
```

---

## 🧰 My toolbox, by situation

| When... | I reach for |
|---|---|
| 🧹 the data is messy | `Pandas` `NumPy` `SQL` `PostgreSQL` |
| 🔮 I need predictions | `Scikit-learn` `XGBoost` `Random Forest` `SVM` |
| 👁️ pixels need to make sense | `PyTorch` `TensorFlow` `OpenCV` `CNNs` |
| 🗣️ language is the interface | `LLMs` `RAG` `LangChain` `FAISS` `Hugging Face` |
| 🤖 the AI must act, not just answer | `AI agents` `prompt engineering` |
| ⚖️ I must prove it works | `LLM-as-a-Judge` `mAP / IoU` `SHAP` |
| 📦 it must leave my laptop | `FastAPI` `Docker` `MLflow` `Airflow` `Streamlit` |

---

## 🔭 Questions I'm obsessed with

- 🧪 How do you **evaluate** an LLM agent beyond "it looks good"?
- 🌍 How do you bring AI to places **without** reliable internet?
- 🔒 How do you learn from sensitive data **without** exposing it? *(hello, federated learning)*
- 🧩 What does a truly **reliable** multi-modal system look like?

---

## 📡 Live dashboard

| | |
|---|---|
| 🔨 **Building** | MedGemma-Sentinel |
| 🔬 **Exploring** | agent reliability · multi-agent systems · edge deployment |
| 🎓 **On the research side** | PhD journey in AI |
| 🎯 **Open to** | AI engineering · applied research · ambitious collaborations |

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Youssratafih&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Youssratafih&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="languages"/>

<img src="https://raw.githubusercontent.com/Youssratafih/Youssratafih/output/github-contribution-grid-snake-dark.svg" alt="snake" width="100%"/>

</div>

---

<div align="center">

### 💬 Got a hard AI problem? Let's talk.

[![Portfolio](https://img.shields.io/badge/Visit%20the%20lab-portfolio--youssra.vercel.app-00F5D4?style=for-the-badge&logo=vercel&logoColor=black)](https://portfolio-youssra.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/youssra-tafih)
[![Email](https://img.shields.io/badge/Email-Say%20hi-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:youssratafih@gmail.com)

```console
youssra@ai-lab:~$ echo "See you in the next commit" && exit
```

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50%:203a43,100%:0f2027&height=110&section=footer" width="100%" alt="footer"/>

</div>
