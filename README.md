# 📣 Multi-Modal Campaign Asset Generator

An end-to-end AI system that takes a **campaign brief** and automatically generates:

✅ Multiple ad copy variations  
✅ Image generation prompts  
✅ AI-generated images (OpenAI `gpt-image-1`)  
✅ Copy–image coherence scoring (CLIP + embedding fallback)  
✅ Ranked best combinations  
✅ A/B test recommendations  
✅ PDF + CSV campaign reports  

## 📝 Problem Statement 

**Build an agent that takes a campaign brief, generates multiple ad copy variations, creates image generation prompts for each, calls an image generation API, evaluates copy-image coherence, and packages best combinations with A/B test recommendations.**


## 🚀 Features

- ✨ **Ad Copy Generator**  
  - Headlines + long form  
  - Uses OpenAI LLM or deterministic fallback  

- 🎨 **Image Generator**  
  - OpenAI `gpt-image-1`  
  - Placeholder fallback for offline mode  

- 🧠 **Coherence Scoring**  
  - CLIP-based  
  - Text embedding fallback  

- 📊 **Result Ranking**  
  - Top creative assets  
  - A/B test picks  

- 📑 **Reports**  
  - CSV summary  
  - PDF campaign report  

- 💾 **Outputs** stored in `/outputs/`

---

## 📁 Project Structure
multimodal_campaign_generator/
│── main.py # FastAPI server
│── llm_client.py # LLM ad copy generator
│── image_client.py # OpenAI image generation
│── scorer.py # CLIP/embedding-based scoring
│── report.py # CSV/PDF generator
│── storage.py # File I/O helpers
│
│── outputs/ # Generated images + reports
│── .env # User secrets
│── .env.example # Template environment file
│── requirements.txt # Dependencies
└── README.md

## 🔧 Tech Stack

- FastAPI  
- Python 3.9+  
- OpenAI Python SDK  
- Pillow (PIL)  
- NumPy  
- ReportLab  
- CLIP (optional)  
