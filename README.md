# 🐳 GenAI-Powered Dockerfile Generator

A **Generative AI-powered tool** for DevOps engineers that automatically generates optimized, best-practice Dockerfiles based on a programming language input.

Instead of manually writing Dockerfiles or copying non-standardized templates, this Python script prompts an LLM with strict constraints (like implementing **multi-stage builds**, **setting up working directories**, and **exposing ports**) to output a production-ready Dockerfile for any language — from Java and Node.js to Python or Ruby on Rails.

---

## 📁 Project Structure

```
GEN AI Project/
├── local-llms-ollama/
│   ├── generate_dockerfile.py      # Dockerfile generator using local Ollama/Llama
│   └── requirements.txt            # Python dependencies (ollama)
├── hosted-llm-gemini/
│   └── generate_dockerfile_gemini.py  # Dockerfile generator using Google Gemini API
├── venv/                            # Python virtual environment (not committed)
└── README.md                        # You are here!
```

---

## 🏛️ Architecture: Two Approaches

This repository contains **two different approaches** to run the project depending on your organization's infrastructure and privacy requirements:

### 1. 🔒 Local LLMs — Ollama & Meta's Llama 3.2

Runs the model **entirely on your local machine** or organization's server using [Ollama](https://ollama.com/).

| Aspect       | Details                                              |
| ------------ | ---------------------------------------------------- |
| **Model**    | `llama3.2:latest` (Meta Llama 3.2)                   |
| **Privacy**  | ✅ Full — prompts & code never leave your machine     |
| **Cost**     | Free (open-source model)                             |
| **Trade-off**| Requires local compute; slower on CPU-only machines  |

### 2. ☁️ Hosted LLMs — Google Gemini

Connects to Google's **Gemini 2.5 Flash** model via a remote API key using the `google-genai` SDK.

| Aspect       | Details                                              |
| ------------ | ---------------------------------------------------- |
| **Model**    | `gemini-2.5-flash` (Google Gemini)                   |
| **Privacy**  | ⚠️ Prompts are sent to Google's servers               |
| **Cost**     | Free tier available via Google AI Studio              |
| **Trade-off**| Zero infrastructure overhead; fast results            |

---

## 📋 Prerequisites

- **Python 3.x** installed on your system
- **pip** (Python package manager)
- **Git** (to clone the repository)
- For **Local LLM**: A machine with sufficient RAM (≥8 GB recommended)
- For **Hosted LLM**: A Google AI Studio API key

---

## 🚀 Step-by-Step Implementation Guide

### Step 1: Clone the Repository

```bash
git clone https://github.com/amco-f22/genai-dockerfile-generator.git
cd genai-dockerfile-generator
```

---

### Step 2: Set Up the Python Virtual Environment

It is highly recommended to use a **virtual environment** to isolate your project dependencies.

```bash
# Create the virtual environment
python -m venv venv

# Activate the virtual environment

# Linux / macOS:
source venv/bin/activate

# Windows (PowerShell):
.\venv\Scripts\activate

# Windows (CMD):
venv\Scripts\activate.bat
```

You should see `(venv)` appear in your terminal prompt, confirming the environment is active.

---

### Step 3: Choose Your LLM Approach

Pick **one** of the two options below based on your needs.

---

#### Option A: Local LLM Setup (Ollama + Llama 3.2)

##### A1. Install Ollama

| Platform        | Installation Command / Steps                                                        |
| --------------- | ----------------------------------------------------------------------------------- |
| **Linux**       | `curl -fsSL https://ollama.com/install.sh \| sh`                                    |
| **macOS**       | Download the installer from [ollama.com](https://ollama.com/)                       |
| **Windows**     | Download the installer from [ollama.com](https://ollama.com/)                       |

##### A2. Start the Ollama Service

```bash
ollama serve
```

> Keep this terminal open — the service must be running while you use the script.

##### A3. Pull the Llama 3.2 Model

In a **new terminal**, pull the model:

```bash
ollama pull llama3.2:latest
```

This downloads the Llama 3.2 model to your local machine. The download size varies depending on the parameter version.

##### A4. Install Python Dependencies

```bash
cd local-llms-ollama
pip install -r requirements.txt
```

This installs the `ollama` Python package, which allows your script to communicate with the local Ollama API.

##### A5. Run the Local LLM Script

```bash
python generate_dockerfile.py
```

The script will generate a Dockerfile using the locally running Llama 3.2 model. By default, it generates a Dockerfile for **Python**. To change the language, edit the `language` variable in `generate_dockerfile.py`:

```python
# Change this to any language you want
language = "java"  # or "nodejs", "golang", "ruby", etc.
```

---

#### Option B: Hosted LLM Setup (Google Gemini)

##### B1. Get a Google AI Studio API Key

1. Go to [Google AI Studio](https://aistudio.google.com/apikey).
2. Sign in with your Google account.
3. Click **"Create API Key"** and copy the generated key.

##### B2. Configure the API Key

Open `hosted-llm-gemini/generate_dockerfile_gemini.py` and replace the API key value:

```python
os.environ["GOOGLE_API_KEY"] = "YOUR_API_KEY_HERE"
```

> [!CAUTION]
> **Never commit your API key to a public repository!** After testing, remove or rotate your key to prevent unauthorized usage. Consider using environment variables instead:
>
> ```bash
> # Set the API key as an environment variable
> # Linux / macOS:
> export GOOGLE_API_KEY="YOUR_API_KEY_HERE"
>
> # Windows (PowerShell):
> $env:GOOGLE_API_KEY = "YOUR_API_KEY_HERE"
> ```

##### B3. Install Python Dependencies

```bash
cd hosted-llm-gemini
pip install google-genai
```

This installs the `google-genai` package, which provides the SDK to interact with Google's Gemini models.

##### B4. Run the Hosted LLM Script

```bash
python generate_dockerfile_gemini.py
```

The script will call the **Gemini 2.5 Flash** model and generate a Dockerfile. By default, it generates a Dockerfile for **Java**. To change the language, edit the `language` variable in `generate_dockerfile_gemini.py`:

```python
# Change this to any language you want
language = "nodejs"  # or "python", "golang", "ruby", etc.
```

---

## 📸 Example Outputs

### Local LLM (Ollama / Llama 3.2)

![Local LLM Output](screenshots/Local-LLM-output.png)

### Hosted LLM (Google Gemini)

![Hosted LLM Output](screenshots/Hosted-LLM-output.png)

---

## ⚙️ How It Works

Both scripts follow the same core workflow:

```
┌─────────────────┐      ┌────────────────────┐      ┌─────────────────────┐
│   User Input     │ ──▶ │   Prompt Template   │ ──▶ │   LLM (Local/API)   │
│ (e.g., "nodejs") │      │  with best-practice │      │  generates a Docker  │
│                  │      │    constraints       │      │  file as response    │
└─────────────────┘      └────────────────────┘      └─────────────────────┘
                                                              │
                                                              ▼
                                                     ┌─────────────────────┐
                                                     │  Production-Ready    │
                                                     │  Dockerfile Output   │
                                                     └─────────────────────┘
```

### Prompt Engineering

The prompts are carefully engineered to instruct the LLM to generate Dockerfiles with:

- ✅ **Best-practice base images** (e.g., slim/alpine variants)
- ✅ **Dependency installation** steps
- ✅ **Working directory** setup
- ✅ **Source code** copying
- ✅ **Application run commands**
- ✅ **Multi-stage builds** (Local LLM prompt)
- ✅ **Port exposure** (Local LLM prompt)

---

## 🔧 Customization

Both Python scripts are fully open for modification — feel free to configure them to match your specific requirements:

### Change the Target Language

Edit the `language` variable in either script:

```python
# In generate_dockerfile.py or generate_dockerfile_gemini.py
language = "golang"  # Change to any language: nodejs, ruby, rust, etc.
```

### Change the LLM Model

**Local LLM** — swap to any model available in Ollama:

```python
# In local-llms-ollama/generate_dockerfile.py
response = ollama.chat(model='llama3.2:latest', ...)  # Try 'mistral', 'codellama', etc.
```

**Hosted LLM** — switch to a different Gemini model:

```python
# In hosted-llm-gemini/generate_dockerfile_gemini.py
client.models.generate_content(model='gemini-2.5-flash', ...)  # Try 'gemini-2.0-flash', etc.
```

### Customize the Prompt

Modify the `PROMPT` template to add or remove Dockerfile constraints:

```python
PROMPT = """
Generate an ideal Dockerfile for {language} with best practices.
Include:
- Base image
- Installing dependencies
- Setting working directory
- Adding source code
- Running the application
- Multi stage docker file       # Add or remove constraints as needed
- Expose port
- Health checks                 # Example: add health check requirement
- Non-root user                 # Example: add security best practice
"""
```

> [!TIP]
> Experiment with different prompts to get Dockerfiles tailored to your organization's standards — you can add constraints like specific base image registries, label conventions, or security hardening steps.

---

## 🏆 Troubleshooting

| Problem | Solution |
| ------- | -------- |
| **Slow generation (Local LLM)** | Running on CPU-only machines can take several minutes. Be patient and don't close the terminal. Consider using a GPU-enabled machine for faster results. |
| **Connection Refused** | Ensure the Ollama service is actively running (`ollama serve`) before executing the local script. |
| **`ModuleNotFoundError: ollama`** | Activate your virtual environment and run `pip install -r requirements.txt` from inside `local-llms-ollama/`. |
| **`ModuleNotFoundError: google.genai`** | Activate your virtual environment and run `pip install google-genai` from inside `hosted-llm-gemini/`. |
| **API Key Error (Gemini)** | Verify your API key is valid and correctly set in the script or as an environment variable. |
| **Ollama model not found** | Run `ollama pull llama3.2:latest` to download the model first. |

---

## 🛡️ Security Best Practices

- **Never hardcode API keys** in production code. Use environment variables or secret managers.
- **Use `.gitignore`** to prevent committing sensitive files (e.g., `venv/`, `.env`).
- **Rotate API keys** regularly, especially after testing or sharing code.
- The **Local LLM approach** is recommended for organizations handling sensitive or proprietary code.

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📚 References

- [Ollama Documentation](https://ollama.com/)
- [Meta Llama Models](https://llama.meta.com/)
- [Google AI Studio](https://aistudio.google.com/)
- [Google GenAI Python SDK](https://pypi.org/project/google-genai/)
- [Dockerfile Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [Multi-Stage Builds](https://docs.docker.com/build/building/multi-stage/)

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).
