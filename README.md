# 🚀 DeepGuardAI — AI-Powered Deepfake & Video Intelligence System

DeepGuardAI is a **research-grade AI system** designed to detect **deepfake videos, AI-generated content, and real human videos** using deep learning and face-based video analysis. The system combines **frame-level face detection, model-based classification, and intelligent decision fusion** into a streamlined **Streamlit web application** for real-time and offline evaluation.

This project is ideal for:

* 🎓 AI/ML Students & Researchers
* 🛡️ Digital Forensics & Media Verification
* 🏆 Hackathons & Innovation Challenges

---

# 🧠 System Architecture

```
VIDEO / IMAGE INPUT
        ↓
FACE DETECTION
        ↓
FACE CROP EXTRACTION
        ↓
┌────────────────────┐
│  AI MODEL         │
│  DEEPFAKE MODEL  │
└────────────────────┘
        ↓
DECISION ENGINE
        ↓
FINAL PREDICTION
(REAL / AI / DEEPFAKE)
```

---

# 📁 Project Structure

```
DeepGuardAI/
│
├── api/
│   └── server.py
│
├── detectors/
│   ├── decision_engine.py
│   ├── detect_ai_video.py
│   ├── detect_image.py
│   ├── detect_video.py
│   └── model.py
│
├── evaluation_results/
├── evaluation_videos/
│
├── extension/
│   ├── content.js
│   ├── manifest.json
│   └── popup.html
│
├── models/   👈 (YOU MUST CREATE THIS LOCALLY)
│   ├── efficientnet_b0_ffpp_c23.pth
│   └── model_epoch_24.pth
│
├── app.py
├── evaluate_models.py
├── main.py
├── .gitignore
└── README.md
```

---

# 🧩 Pretrained Models (REQUIRED DOWNLOAD)

Due to GitHub file size limits, the trained deep learning models are hosted on **Google Drive**.

## 🔗 Download Link

📥 **Download Models Here:**
[https://drive.google.com/drive/folders/1VKIb_NgvUprG5SgfOT-fjYldYaS7msQv](https://drive.google.com/drive/folders/1VKIb_NgvUprG5SgfOT-fjYldYaS7msQv)

## 📌 Setup Instructions

After downloading:

1. Go to your project root folder
2. Create a folder named:

```bash
models
```

3. Place both files inside it:

```
models/
├── efficientnet_b0_ffpp_c23.pth
└── model_epoch_24.pth
```

⚠️ **The system will NOT run if these models are missing or incorrectly named.**

---

# ⚙️ Installation & Setup Guide

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/Preethi1025/DeepGuardAI.git
cd DeepGuardAI
```

---

## 2️⃣ Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Mac/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

If you don’t have a requirements file, install manually:

```bash
pip install torch torchvision opencv-python streamlit numpy matplotlib pandas scikit-learn tqdm
```

---

## 4️⃣ Add Model Files

Make sure this exists:

```
DeepGuardAI/models/
```

And contains:

* `efficientnet_b0_ffpp_c23.pth`
* `model_epoch_24.pth`

---

# ▶️ Running the Streamlit Application

Start the app using:

```bash
streamlit run app.py
```

You should see:

```
Local URL: http://localhost:8501
```

Open it in your browser to access the **DeepGuardAI Web Interface** 🎉

---

# 🧪 Evaluation Mode (Optional)

To test model performance on datasets:

```bash
python evaluate_models.py
```

This will generate:

* 📊 Accuracy Charts
* 🧠 Confusion Matrix
* 📄 CSV Performance Reports

Stored inside:

```
evaluation_results/
```

---

# 🛠️ Features

* ✅ Real vs AI vs Deepfake Classification
* 🎯 Face-Based Frame Voting System
* 📊 Model Evaluation Dashboard
* 🧠 Decision Fusion Engine
* 🌐 Web UI via Streamlit
* 🔌 API Support (Optional)

---

# ⚠️ Common Errors & Fixes

## Model Not Found

Error:

```
FileNotFoundError: models/efficientnet_b0_ffpp_c23.pth
```

Fix:

* Ensure `models` folder exists
* Ensure model filenames match exactly

---

## Torch Not Found

```bash
pip install torch torchvision
```

---

# 🏆 Recommended System Specs

* GPU: NVIDIA (Optional but Recommended)
* RAM: 8GB+
* Python: 3.8 - 3.11

---

# 📌 Research & Hackathon Use

This project demonstrates:

* Real-world Deepfake Detection
* Multi-model Decision Fusion
* Video-based AI Classification
* Responsible AI Deployment

Perfect for:

* 🎓 Final Year Projects
* 🏆 Hackathons
* 📄 Research Demos

---

# 🤝 Contributing

Pull requests are welcome!

For major changes:

1. Fork the repo
2. Create your branch
3. Commit your changes
4. Open a Pull Request

---

# 📜 License

This project is released under the **MIT License**.

---

# 👩‍💻 Author

**Preethi Saravanan**
AI | Deep Learning | Computer Vision | Women Safety Tech | Digital Forensics

🔗 GitHub: [https://github.com/Preethi1025](https://github.com/Preethi1025)

---

# 🌟 If You Like This Project

Give it a ⭐ on GitHub — it helps others discover DeepGuardAI and supports open-source AI development!
