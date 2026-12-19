<h1 align="center">Hi, I'm Priyanshu Yadav 👋</h1>
<p align="center">
  <b>B.Tech student, Artificial Intelligence & Data Science · Arya College of Engineering & IT, Jaipur</b><br>
  I build open tools that check whether learned world models can be trusted to evaluate robot policies.
</p>

<p align="center">
  <a href="https://clickpclick.github.io/modo-website/"><img src="https://img.shields.io/badge/Modo-website-0B3D91?style=flat" alt="Modo website"></a>
  <a href="https://pypi.org/project/modo-sim/"><img src="https://img.shields.io/pypi/v/modo-sim?label=pip%20install%20modo-sim" alt="PyPI"></a>
  <a href="https://doi.org/10.5281/zenodo.24980992"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24980992.svg" alt="Modo DOI"></a>
  <a href="https://huggingface.co/clickpclick"><img src="https://img.shields.io/badge/Hugging%20Face-clickpclick-FFD21E?style=flat&logo=huggingface&logoColor=black" alt="Hugging Face"></a>
  <a href="https://orcid.org/0009-0007-1543-1865"><img src="https://img.shields.io/badge/ORCID-0009--0007--1543--1865-A6CE39?style=flat&logo=orcid&logoColor=white" alt="ORCID"></a>
</p>

---

### 🔭 Modo: does a learned world model rank robot policies like physics?

**[Modo (`modo-sim`)](https://github.com/CLICKPCLICK/modo-sim)** is an open MuJoCo simulator with three pushing tasks (Push-T, Push-L, Push-T with posts) behind a Gymnasium API, learned world models for each, and the **Modo Fidelity Benchmark**: the same policies run in physics and inside a world model, and the two rankings are compared.

| | |
|---|---|
| 🎯 **Benchmark** | Spearman, MMRV and coverage gap with bootstrap intervals, between a physics-oracle ceiling and a frozen-world floor |
| 📊 **Main finding** | ranking errors come mostly from the training data: 20% expert episodes take a random-data world model from Spearman 0.79 to 0.98 |
| 🤖 **Real robot data** | on held-out real Push-T episodes, Modo's fitted physics predicts the block 1 s ahead to 0.45 cm |
| 🤗 **Ecosystem** | on PyPI, in Hugging Face LeRobot EnvHub · [datasets](https://huggingface.co/datasets/clickpclick/modo-pusht) · [live demo](https://huggingface.co/spaces/clickpclick/modo-world-model-vs-physics) |
| 💻 **Free compute only** | everything trained on a laptop CPU and free Kaggle and Colab GPUs |

<p align="center"><img src="https://raw.githubusercontent.com/CLICKPCLICK/modo-sim/main/docs/assets/modo_three_tasks.gif" width="520" alt="Modo's three tasks"></p>

**Try it:** `pip install modo-sim` · [Colab quickstart](https://colab.research.google.com/github/CLICKPCLICK/modo-sim/blob/main/notebooks/colab_quickstart.ipynb) · [score your own world model](https://clickpclick.github.io/modo-website/benchmark/) · [leaderboard](https://clickpclick.github.io/modo-website/benchmark/leaderboard/)

### 📄 Publications

- **Artificial Intelligence in Healthcare: Transforming Medical Diagnosis, Disease Prediction, and Personalized Medicine**, ISBM 2026, Bangkok (co-author and presenter)

### 📂 Other work

- **GovNotify**: a Django portal for government job notifications, with an eligibility checker, a document locker and a result checker
- **Online Exam Monitoring & Integrity Analytics Platform**: a Flask app built with a team (auth module and milestone features)
- **Indian Government Interactive Hierarchy**: an interactive web explainer

### 🛠️ Tools

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white">
  <img src="https://img.shields.io/badge/MuJoCo-0B3D91?style=flat">
  <img src="https://img.shields.io/badge/Gymnasium-000000?style=flat">
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black">
  <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white">
  <img src="https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white">
  <img src="https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white">
</p>

### 🤝 Open to

Collaborating on world models, robot-learning evaluation and simulation. If you test a world model on Modo, open an issue or a [discussion](https://github.com/CLICKPCLICK/modo-sim/discussions); I read every one.
