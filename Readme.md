# LLM-Powered Robot Task Planner with Vision Feedback Loop

An advanced AI/ML project combining **LLMs**, **RAG**, **Computer Vision**, and **Robot Simulation** in an end-to-end pipeline. The system uses Claude to decompose natural language goals into precise robot skills, validating execution through a mock/Webots vision loop.

---

## 🏗️ Architecture

```text
User Goal (natural language)
        │
        ▼
┌─────────────────────────────────────┐
│         LLM Task Planner            │  ← Claude API (claude-sonnet-4-6)
│  goal decomposer │ RAG retriever    │
│  re-planner                         │
└──────────────┬──────────────────────┘
               │ task plan (JSON)
        ┌──────┴──────┐
        ▼             ▼
┌─────────────┐  ┌─────────────────┐
│ Vision      │  │ Skill Library   │  ← ChromaDB (RAG)
│ Module      │  │ pick, place,    │
│ CLIP+YOLO   │  │ navigate, ...   │
└──────┬──────┘  └────────┬────────┘
       │                  │
       ▼                  ▼
┌──────────────────────────────────┐
│       Execution Monitor          │  ← verifies each step via vision
│  execute → verify → replan loop  │
└──────────────────────────────────┘
               │
               ▼
┌──────────────────────────────────┐
│     Webots Simulation            │  ← robot executes skills
└──────────────────────────────────┘
```

---

## 📂 Project Structure

```text
robot_task_planner/
├── main.py                     # Entry point
├── requirements.txt            # Python dependencies
├── skills/
│   ├── skill_library.py        # 12 primitive robot skills
│   └── rag_retriever.py        # ChromaDB + sentence-transformer RAG
├── vision/
│   └── scene_encoder.py        # Scene state encoder + postcondition verifier
├── planner/
│   └── llm_planner.py          # Claude API planner + re-planner
├── executor/
│   ├── webots_sim.py           # Webots 3D simulation environment
│   └── execution_monitor.py    # Step-by-step execution + feedback loop
├── demo/
│   └── app.py                  # Gradio web demo
└── data/
    └── skill_store/            # ChromaDB persistent index (auto-created)
```

---

## ⚙️ Setup & Installation

### 1. External Dependencies (Simulation)
To view the 3D visual simulation, you must install **Webots**.
* Download Webots from: [cyberbotics.com/#download](https://cyberbotics.com/#download)
* Install it in the default directory (`C:/Program Files/Webots`).
* *Note: If Webots is not installed, the code will gracefully fall back to a text-only "Mock Mode".*

### 2. Python Environment & Library Packages
Ensure you are using Python 3.9 - 3.11. Install the required packages. 

**Critical Version Note:** Due to breaking changes in the C API for `numpy 2.0`, you **must** use a `numpy` version strictly less than `2.0.0` (like `1.26.4`) to ensure compatibility with `chromadb` and `scikit-learn`.

You can install the correct versions by running:
```bash
pip install numpy==1.26.4
pip install anthropic>=0.25.0
pip install chromadb>=0.4.24
pip install sentence-transformers>=2.7.0
pip install opencv-python>=4.9.0
pip install Pillow>=10.0.0
pip install fastapi>=0.111.0
pip install uvicorn>=0.29.0
pip install gradio>=4.31.0
pip install pydantic>=2.0.0
```
*(Alternatively, just run `pip install -r requirements.txt` if you have updated your requirements file).*

### 3. API Key Setup
You need an Anthropic API key with available credits to run the LLM Planner.

**Recommended Setup (via Terminal):**
```powershell
$env:ANTHROPIC_API_KEY="sk-ant-your-key-here"
```

**Alternative Setup (in code):**
You can directly paste your key into `planner/llm_planner.py` on Line 38:
```python
self.client = anthropic.Anthropic(api_key="sk-ant-your-key-here")
```

---

## 🚀 Running the Project

**Run the default goal:**
```bash
python main.py "bring the red cup to the bin"
```

**Run a custom goal:**
```bash
python main.py "stack the blue block on the red cup"
```

**Run the evaluation suite:**
```bash
python main.py --eval
```

---

## 🧠 Key Features & Highlights

- **Closed-loop planning**: Vision verifies every step before the next runs.
- **Automatic failure recovery**: LLM re-plans with failure context (mirrors advanced papers like SayCan and RT-2).
- **RAG skill grounding**: LLM only sees relevant skills — drastically reduces hallucination.
- **Graceful Degradation**: Seamlessly falls back to mock execution mode if the Webots simulation environment is missing.