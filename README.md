<img src="assets/hero-black.svg" width="100%" alt="Filopater Hany, AI Engineer and Teaching Assistant at Pharos University. I build LLM agents, leakage-free machine learning, computer vision and robotics, and trading systems with risk gates.">

<p>
  <a href="https://www.linkedin.com/in/filo-hany"><img src="assets/gold-linkedin.svg" height="36" alt="LinkedIn"></a>
  <a href="mailto:feloh64@gmail.com"><img src="assets/gold-email.svg" height="36" alt="Email"></a>
  <a href="https://orcid.org/0009-0006-3685-0017"><img src="assets/gold-orcid.svg" height="36" alt="ORCID"></a>
  <a href="https://www.kaggle.com/felohany"><img src="assets/gold-kaggle.svg" height="36" alt="Kaggle"></a>
</p>

I'm an AI Engineer in Alexandria, Egypt, and a teaching assistant at Pharos University, where I teach machine learning, deep learning and NLP labs.

I build LLM agents, predictive models and trading systems. I care most about the part after the demo: leakage-free evaluation, realistic costs, and saying so when a model doesn't work.

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/FiloHany/AgNP-Size-Prediction"><img src="assets/agnp-black.svg" width="100%" alt="An electric arc producing silver nanoparticles that line up by size"></a>
      <h3><a href="https://github.com/FiloHany/AgNP-Size-Prediction">AgNP Size Prediction</a></h3>
      <p>Predicts silver nanoparticle size from synthesis conditions, with nested cross-validation on 30 real records. It also reproduces and fixes the data leak that made R² look like 0.99.</p>
      <p><code>scikit-learn</code> <code>LightGBM</code> <code>research</code></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://titan-71f62.web.app"><img src="assets/titan-black.svg" width="100%" alt="A holographic assistant above its projector with a moving voice waveform"></a>
      <h3><a href="https://titan-71f62.web.app">TITAN Virtual Partner</a></h3>
      <p>A holographic AI companion with LLM conversation, computer vision and voice cloning. I led vision and interaction. Presented to Egypt's Prime Minister.</p>
      <p><code>LLMs</code> <code>computer vision</code> <code>Raspberry Pi</code> <code>Azure</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td valign="top">
      <a href="https://github.com/FiloHany/EDA_Agent"><img src="assets/eda-black.svg" width="100%" alt="A plain-English question turning into a bar chart"></a>
      <h3><a href="https://github.com/FiloHany/EDA_Agent">EDA Agent</a></h3>
      <p>Ask questions about a CSV in plain English and get statistics, charts and a written report. Runs on OpenAI or a local Ollama model.</p>
      <p><code>LangChain</code> <code>Streamlit</code> <code>Ollama</code></p>
    </td>
    <td valign="top">
      <a href="https://github.com/FiloHany/Video_RAG_MCP"><img src="assets/video-black.svg" width="100%" alt="A search scanning a film strip and finding the matching clip"></a>
      <h3><a href="https://github.com/FiloHany/Video_RAG_MCP">Video RAG over MCP</a></h3>
      <p>Search inside videos with natural language and pull out the matching clips, served to AI assistants through the Model Context Protocol.</p>
      <p><code>MCP</code> <code>RAG</code> <code>Ragie</code></p>
    </td>
  </tr>
  <tr></tr>
  <tr>
    <td valign="top">
      <a href="https://github.com/FiloHany/end-to-end-mlops-showcase"><img src="assets/mlops-black.svg" width="100%" alt="Work flowing through three stages: track, pipeline, serve"></a>
      <h3><a href="https://github.com/FiloHany/end-to-end-mlops-showcase">End-to-end MLOps</a></h3>
      <p>One path from experiment tracking to a model served on Kubernetes, in three stages you can run separately.</p>
      <p><code>MLflow</code> <code>Docker</code> <code>Kubernetes</code></p>
    </td>
    <td valign="top">
      <a href="https://github.com/FiloHany/Auto_Driving_Car_ROS2"><img src="assets/robot-black.svg" width="100%" alt="A robot car driving a loop while its sensor sweeps"></a>
      <h3><a href="https://github.com/FiloHany/Auto_Driving_Car_ROS2">Trika, a ROS 2 robot car</a></h3>
      <p>A differential-drive robot with kinematics, sensor input, localisation and a Gazebo simulation.</p>
      <p><code>ROS 2</code> <code>Gazebo</code> <code>C++</code> <code>Python</code></p>
    </td>
  </tr>
</table>

## Trading systems

<img src="assets/trade-black.svg" width="100%" alt="Agent signals reach a risk gate. Some are rejected, the rest go on to execution on MetaTrader 5. Illustration only.">

I build trading systems for MetaTrader 5: multi-agent signal pipelines, risk gates, and backtests that charge real spread, slippage and swap.

| Project | What it does |
| :-- | :-- |
| [gold-strategy-research](https://github.com/FiloHany/gold-strategy-research) | Tests gold strategies against measured spread, slippage and swap. 341 variants, none passed, and the report shows why. |
| [multi-agent-gold-trading](https://github.com/FiloHany/multi-agent-gold-trading) | Event-driven agents for Telegram signals, chart analysis and news, all behind one risk gate. |
| [mt5-trade-copier](https://github.com/FiloHany/mt5-trade-copier) | Copies trades from one MetaTrader 5 account to many, with a desktop GUI and safety limits. |
| [news-driven-gold-trading](https://github.com/FiloHany/news-driven-gold-trading) | Trades around economic releases, with a risk gate, journal and live dashboard. |
| [ichimoku-gold-bots](https://github.com/FiloHany/ichimoku-gold-bots) | Three versions of a trend bot, with tests and honest backtests. |
| [orderflow-gold-bots](https://github.com/FiloHany/orderflow-gold-bots) | Volume Profile and footprint strategies, with a parameter optimiser. |
| [inversion-experiment](https://github.com/FiloHany/inversion-experiment) | Would trading the opposite of a losing bot win? A controlled test. |
| [gridpulse](https://github.com/FiloHany/gridpulse) | A pending-order grid bot rebuilt as a tested Python service, with its risks written down. |

Research code, not financial advice. Client work stays private.

## Tools

<img src="assets/tools-black.svg" width="100%" alt="Tools I work with, listed in full below">

<details>
<summary>Full list by area</summary>

| Area | What I use |
| :-- | :-- |
| **LLMs and agents** | LangChain, RAG, MCP, OpenAI and Anthropic APIs, Ollama |
| **Machine learning** | PyTorch, TensorFlow, scikit-learn, LightGBM, OpenCV, YOLO |
| **Backend and delivery** | Python, FastAPI, SQL, Docker, Kubernetes, MLflow |
| **Robotics and mobile** | ROS 2, Arduino, ESP32, Flutter |

</details>

## Recognition

- Presented TITAN to Egypt's Prime Minister, Dr. Moustafa Madbouly
- 2nd place, Inria Africa AI Challenge
- 2nd place, Pharos University Olympiad Entrepreneurship Competition
- Head of Mentors, AI and Robotics tracks, Hult Prize

B.Sc. in Computer Science and Artificial Intelligence, Pharos University, 2025. Deep Learning Specialization, Coursera, 2025.

Working on agents, applied ML or trading research? [Email me](mailto:feloh64@gmail.com) or find me on [LinkedIn](https://www.linkedin.com/in/filo-hany).

<img src="assets/footer-black.svg" width="100%" alt="">
