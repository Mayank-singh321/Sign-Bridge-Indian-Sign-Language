# Sign-Bridge-Indian-Sign-Language
An AI-powered accessibility platform that converts text into Indian Sign Language (ISL) using gesture sequences and avatar-based visualization.
# SignBridge 🇮🇳🤟
### AI-Powered Indian Sign Language Translation & 3D Avatar Generation

**Breaking communication barriers through technology.**

SignBridge is an AI-powered Indian Sign Language (ISL) project designed to bridge the communication gap between people who use sign language and those who communicate through spoken or written language.

The project aims to convert English text into meaningful ISL representations and visualise signing through an animated 3D human avatar. It combines natural language processing, machine learning, computer vision and 3D animation to explore accessible and technology-driven sign language communication.

---

## ✨ Project Vision

Most conventional text-to-sign systems translate individual words into isolated gestures. However, sign languages have their own grammar, sentence structures and visual-spatial characteristics.

SignBridge aims to go beyond word-by-word translation by developing a system that understands sentence context, generates ISL-compatible gloss sequences and ultimately produces continuous signing animations.

**Our goal:**

English Text → ISL Translation → Pose Generation → 3D Avatar Animation

---

## 🚀 Key Features

- **Text-to-ISL Translation:** Converts English sentences into ISL-oriented gloss sequences.
- **Verb-Aware Translation:** Preserves meaningful action verbs such as GO, DO, EAT and PLAY.
- **ISL Grammar Awareness:** Explores ISL sentence structures instead of relying exclusively on direct English word mapping.
- **Gesture Video Library:** Uses available ISL gesture videos for supported vocabulary.
- **Sign Recognition:** Includes an experimental machine learning pipeline for isolated sign recognition.
- **3D Avatar Generation (Planned):** Aims to visualise continuous ISL signing through an animated human avatar.
- **Research-Based Development:** Explores the iSign benchmark for English-to-ISL pose generation.

---

## 🧠 Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, Django |
| Machine Learning | PyTorch, BiLSTM |
| Natural Language Processing | NLTK |
| Computer Vision | MediaPipe |
| Frontend | HTML, CSS, JavaScript |
| 3D Avatar (Planned) | Three.js, GLB/GLTF |
| Pose Generation Research | iSign Task 2 |
| Data Processing | NumPy, Pandas |

---

## 🏗️ System Architecture

```text
             USER INPUT
                  |
                  v
          English Text Input
                  |
                  v
        Text Preprocessing
                  |
                  v
       English-to-ISL Gloss
                  |
                  v
        ISL Pose Generation
          (iSign Research)
                  |
                  v
          Pose Sequences
                  |
                  v
        3D Avatar Animation
                  |
                  v
           ISL VISUAL OUTPUT
```

The existing gesture-video library provides a fallback for vocabulary with available sign clips.

---

## 🔬 Research Integration: iSign

SignBridge explores the [iSign Benchmark](https://exploration-lab.github.io/iSign/) to develop a more advanced English-to-ISL generation pipeline.

The iSign research provides resources for Indian Sign Language understanding and generation.

**Planned integration:**

- English-to-ISL pose generation using Task 2.
- Pose sequence preprocessing and normalization.
- Transformer-based sequence generation.
- Mapping generated body keypoints to a rigged 3D avatar.
- Continuous gesture animation using Three.js.

Research reference: [iSign – Indian Sign Language Benchmark](https://exploration-lab.github.io/iSign/)

*Note: iSign integration and continuous 3D avatar generation are development goals, not claims of an already completed feature.*

---

## 📂 Project Structure

```text
Signbridge_ISL_Integrated/
│
├── A2SL/
│   ├── views.py
│   ├── urls.py
│   └── services/
│
├── data/
│   └── isl_videos/
│
├── scripts/
│   ├── isl_features.py
│   ├── isl_model.py
│   └── train_model.py
│
├── templates/
│   └── animation.html
│
├── assets/
│
├── static/
│
├── isl_generation/       # Planned iSign integration
│
├── manage.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd Signbridge_ISL_Integrated
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply database migrations

```bash
python manage.py migrate
```

### 5. Start the development server

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

---

## 🧪 Example Translation

| English Input | ISL Gloss Target |
|---|---|
| Where are you going? | YOU GO WHERE |
| What are you doing? | YOU DO WHAT |
| What is going on? | HAPPEN WHAT |
| I am playing with my bat. | ME BAT PLAY |
| I am going to the market to buy food. | ME MARKET GO FOOD BUY |

These are illustrative target glosses based on the project's current grammar rules. Final translations and signing sequences require validation by fluent ISL users.

---

## 🛣️ Development Roadmap

- [x] Django-based application foundation
- [x] Existing gesture-video library
- [x] Experimental isolated-sign recognition pipeline
- [x] Initial English-to-ISL gloss conversion
- [ ] Expanded ISL vocabulary and verb coverage
- [ ] iSign Task 2 dataset integration
- [ ] English-to-pose generation model
- [ ] 3D human avatar integration
- [ ] Continuous pose-sequence animation
- [ ] Facial expression and non-manual marker support
- [ ] ISL expert evaluation and translation validation

---

## 🎯 Future Scope

SignBridge aims to evolve into a more complete ISL communication platform with:

1. Continuous sentence-level ISL generation.
2. Realistic and expressive 3D signing avatars.
3. Improved contextual and grammatical translation.
4. Bidirectional communication support.
5. Real-time sign recognition.
6. Accessibility-focused educational and communication applications.

---

## 🤝 Contributions

Contributions, suggestions and research collaborations are welcome.

Potential contribution areas include:

- Indian Sign Language datasets.
- NLP and sequence modelling.
- Computer vision and pose estimation.
- 3D avatar rigging and animation.
- Accessibility and ISL linguistic evaluation.

Please open an issue before making major architectural changes.

---

## 📚 References

- [iSign – Indian Sign Language Benchmark](https://exploration-lab.github.io/iSign/)
- [MediaPipe](https://github.com/google-ai-edge/mediapipe)
- [PyTorch](https://pytorch.org/)
- [Three.js](https://threejs.org/)
- [Django](https://www.djangoproject.com/)

---

## 👨‍💻 Project

**SignBridge – AI-Powered Indian Sign Language Translation**

*Building technology for a more inclusive and accessible world.*

⭐ If you find this project interesting, consider starring the repository and contributing to its development.
