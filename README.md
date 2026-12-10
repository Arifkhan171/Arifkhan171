<div align="center">

<img src="assets/header.svg" width="100%" alt="Arif Khan, AI Engineer: Agentic AI, LLMs and RAG, Medical Deep Learning"/>

<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3200&pause=900&color=F0955F&center=true&vCenter=true&width=760&lines=AI+Engineer+%C2%B7+Agentic+AI+%C2%B7+LLMs+%C2%B7+RAG;UOLI+AI+Assistant%3A+11+departments%2C+3+languages;NeuroAI%3A+brain+tumor+segmentation%2C+Dice+above+89%25;Open+to+remote+AI+Engineer+roles)](https://arif-khan-portfolio.vercel.app)

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-arif--khan--portfolio.vercel.app-F0955F?style=for-the-badge&logo=vercel&logoColor=F0955F&labelColor=1A1714)](https://arif-khan-portfolio.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-arif--khan--ai--engineer-4CCFBB?style=for-the-badge&logo=linkedin&logoColor=4CCFBB&labelColor=1A1714)](https://www.linkedin.com/in/arif-khan-ai-engineer)
[![Email](https://img.shields.io/badge/Email-arifeng171%40gmail.com-F0ECE6?style=for-the-badge&logo=gmail&logoColor=F0ECE6&labelColor=1A1714)](mailto:arifeng171@gmail.com)

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## About me

I am an AI Engineer at the **University of Loralai**, Pakistan, with a **BS in Computer Science (CGPA 3.73)**. I have been building AI systems since 2023: LLM agents, RAG pipelines and medical deep learning models, from the first prototype to a tested system.

| | |
|:---:|:---|
| 🔭 | Built the **UOLI AI Assistant** alone: a multi-agent RAG chatbot for 11 departments |
| 🧠 | Led a **team of 3** on **NeuroAI**, a brain tumor segmentation system |
| 🌱 | Learning **advanced LangGraph patterns and evaluation** |
| 🎯 | Looking for **remote AI Engineer / Agentic AI Engineer** roles |
| ⚡ | Fun fact: **from zero Python in 2022 to AI Engineer** |

<br/>

<img src="assets/impact.svg" width="100%" alt="Results in numbers: RAGAS faithfulness 0.55 to 0.80, context recall 0.55 to 0.87, 11 departments and 3 languages, Whole Tumor Dice above 89 percent, 5,825 chunks, 98 percent R squared"/>

<br/><br/>

<img src="assets/architecture.svg" width="100%" alt="How I build AI systems: an LLM agents and RAG pipeline, a medical deep learning pipeline, and the serving stack"/>

<img src="assets/divider.svg" width="100%" alt=""/>

## Featured projects

### 🎓 UOLI AI Assistant — multi-agent RAG chatbot
`Built alone` · `Awaiting university deployment` · `Private repository`

[![Watch demo](https://img.shields.io/badge/Watch_demo-YouTube-F0955F?style=for-the-badge&logo=youtube&logoColor=F0955F&labelColor=1A1714)](https://youtu.be/VaxwXmEwHWs)
[![Case study](https://img.shields.io/badge/Case_study-Portfolio-4CCFBB?style=for-the-badge&logo=vercel&logoColor=4CCFBB&labelColor=1A1714)](https://arif-khan-portfolio.vercel.app/projects/uoli-ai-assistant)

A university chatbot for 11 departments that answers in English, Urdu and Roman Urdu. A LangGraph supervisor routes each question to 1 of 6 specialist agents, and every answer is grounded in the university's own pages.

| Part | Details |
|---|---|
| 🤖 **Agents** | Supervisor + 6 specialist agents: admissions, fees, faculty, campus, policy, general |
| 🔍 **Retrieval** | Graph RAG, BM25 + vector hybrid search, Cross-Encoder re-ranking, parent-child chunks, 5,825 chunks |
| ⚡ **Speed** | About 2 seconds per answer, milliseconds from the Valkey semantic cache |
| 🛡️ **Answer checks** | Safety check before, grounding check after, source citations |
| 📊 **Observability** | Custom tracing, 18-page admin dashboard, RAGAS: faithfulness 0.55 → 0.80, context recall 0.55 → 0.87 |
| 🧪 **Testing** | Tested with 15+ students and faculty |

![LangGraph](https://img.shields.io/badge/LangGraph-231F1B?style=flat-square&logo=langchain&logoColor=F0955F)
![LangChain](https://img.shields.io/badge/LangChain-231F1B?style=flat-square&logo=langchain&logoColor=F0955F)
![ChromaDB](https://img.shields.io/badge/ChromaDB-231F1B?style=flat-square&logo=databricks&logoColor=F0955F)
![Valkey](https://img.shields.io/badge/Valkey-231F1B?style=flat-square&logo=redis&logoColor=F0955F)
![FastAPI](https://img.shields.io/badge/FastAPI-231F1B?style=flat-square&logo=fastapi&logoColor=F0955F)
![Docker](https://img.shields.io/badge/Docker-231F1B?style=flat-square&logo=docker&logoColor=F0955F)
![RAGAS](https://img.shields.io/badge/RAGAS-231F1B?style=flat-square&logo=python&logoColor=F0955F)

<br/>

### 🧠 NeuroAI — brain tumor segmentation and analysis
`Final Year Project` · `Team Lead, team of 3`

[![Watch demo](https://img.shields.io/badge/Watch_demo-YouTube-F0955F?style=for-the-badge&logo=youtube&logoColor=F0955F&labelColor=1A1714)](https://youtu.be/zeKYup9Rga8)
[![Repository](https://img.shields.io/badge/Code-brain--tumor--segmentation-4CCFBB?style=for-the-badge&logo=github&logoColor=4CCFBB&labelColor=1A1714)](https://github.com/Arifkhan171/brain-tumor-segmentation)

An AI system for automated brain tumor segmentation on MRI scans, with grade prediction and clinical PDF reports.

| Part | Details |
|---|---|
| 🎯 **Segmentation** | 3-model ensemble (DynUNet, SwinUNETR, SegResNet) on BraTS 2020: Dice above 89% whole tumor, 85% tumor core, 77% enhancing tumor |
| 🔬 **Grade prediction** | XGBoost HGG / LGG classifier explained with SHAP, 30 radiomics features per scan |
| 🖥️ **Interface** | Streamlit app with 3D MRI viewer and scan history comparison |
| 📋 **Reports** | Automatic PDF clinical report, about 8 minutes from upload |

![PyTorch](https://img.shields.io/badge/PyTorch-231F1B?style=flat-square&logo=pytorch&logoColor=4CCFBB)
![MONAI](https://img.shields.io/badge/MONAI-231F1B?style=flat-square&logo=python&logoColor=4CCFBB)
![TensorFlow](https://img.shields.io/badge/TensorFlow-231F1B?style=flat-square&logo=tensorflow&logoColor=4CCFBB)
![XGBoost](https://img.shields.io/badge/XGBoost-231F1B?style=flat-square&logo=python&logoColor=4CCFBB)
![SHAP](https://img.shields.io/badge/SHAP-231F1B?style=flat-square&logo=python&logoColor=4CCFBB)
![Streamlit](https://img.shields.io/badge/Streamlit-231F1B?style=flat-square&logo=streamlit&logoColor=4CCFBB)

<br/>

### 📊 AcadTrack — agentic GPA calculation system
`Solo project`

[![Watch demo](https://img.shields.io/badge/Watch_demo-YouTube-F0955F?style=for-the-badge&logo=youtube&logoColor=F0955F&labelColor=1A1714)](https://youtu.be/Z2Cbma3yKYY)
[![Repository](https://img.shields.io/badge/Code-ai--gpa--automation--agent-4CCFBB?style=for-the-badge&logo=github&logoColor=4CCFBB&labelColor=1A1714)](https://github.com/Arifkhan171/ai-gpa-automation-agent)

A LangGraph workflow that reads Excel mark sheets from Google Drive and calculates GPA and CGPA with the HEC Pakistan formula, with a Next.js + FastAPI dashboard for 3 roles.

| Part | Details |
|---|---|
| 📂 **Data source** | Excel mark sheets from Google Drive (20 student files in about 5 minutes) |
| ✅ **Validation** | 22 edge-case rules with Pydantic v2, Human-in-the-Loop review before saving |
| 🧮 **GPA engine** | HEC Pakistan formula: GPA, CGPA, letter grades |
| 🗄️ **Data layer** | SQLAlchemy + PostgreSQL with audit log |
| 📜 **Transcripts** | QR-verified PDF transcripts |
| 🖥️ **Dashboards** | Next.js + FastAPI for Student, Coordinator and Controller of Examinations; Streamlit review app |

![LangGraph](https://img.shields.io/badge/LangGraph-231F1B?style=flat-square&logo=langchain&logoColor=F0955F)
![Next.js](https://img.shields.io/badge/Next.js-231F1B?style=flat-square&logo=nextdotjs&logoColor=F0955F)
![FastAPI](https://img.shields.io/badge/FastAPI-231F1B?style=flat-square&logo=fastapi&logoColor=F0955F)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-231F1B?style=flat-square&logo=postgresql&logoColor=F0955F)
![Streamlit](https://img.shields.io/badge/Streamlit-231F1B?style=flat-square&logo=streamlit&logoColor=F0955F)
![Google Drive API](https://img.shields.io/badge/Google_Drive_API-231F1B?style=flat-square&logo=googledrive&logoColor=F0955F)

<img src="assets/divider.svg" width="100%" alt=""/>

## Tech stack

<div align="center">

**LLMs and agents**<br/>
![Python](https://img.shields.io/badge/Python-1A1714?style=for-the-badge&logo=python&logoColor=F0955F)
![LangChain](https://img.shields.io/badge/LangChain-1A1714?style=for-the-badge&logo=langchain&logoColor=F0955F)
![LangGraph](https://img.shields.io/badge/LangGraph-1A1714?style=for-the-badge&logo=langchain&logoColor=F0955F)
![OpenAI](https://img.shields.io/badge/OpenAI_API-1A1714?style=for-the-badge&logo=openai&logoColor=F0955F)
![ChromaDB](https://img.shields.io/badge/ChromaDB-1A1714?style=for-the-badge&logo=databricks&logoColor=F0955F)
![Pydantic](https://img.shields.io/badge/Pydantic-1A1714?style=for-the-badge&logo=pydantic&logoColor=F0955F)

**Deep learning and ML**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-1A1714?style=for-the-badge&logo=pytorch&logoColor=4CCFBB)
![TensorFlow](https://img.shields.io/badge/TensorFlow-1A1714?style=for-the-badge&logo=tensorflow&logoColor=4CCFBB)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1A1714?style=for-the-badge&logo=scikitlearn&logoColor=4CCFBB)
![Pandas](https://img.shields.io/badge/Pandas-1A1714?style=for-the-badge&logo=pandas&logoColor=4CCFBB)
![NumPy](https://img.shields.io/badge/NumPy-1A1714?style=for-the-badge&logo=numpy&logoColor=4CCFBB)

**Backend and tools**<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-1A1714?style=for-the-badge&logo=fastapi&logoColor=F0ECE6)
![Next.js](https://img.shields.io/badge/Next.js-1A1714?style=for-the-badge&logo=nextdotjs&logoColor=F0ECE6)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1A1714?style=for-the-badge&logo=postgresql&logoColor=F0ECE6)
![Docker](https://img.shields.io/badge/Docker-1A1714?style=for-the-badge&logo=docker&logoColor=F0ECE6)
![Streamlit](https://img.shields.io/badge/Streamlit-1A1714?style=for-the-badge&logo=streamlit&logoColor=F0ECE6)
![Git](https://img.shields.io/badge/Git-1A1714?style=for-the-badge&logo=git&logoColor=F0ECE6)

</div>

<br/>

<div align="center">

[![GitHub streak](https://streak-stats.demolab.com?user=Arifkhan171&hide_border=true&background=1A1714&stroke=332D27&ring=F0955F&fire=4CCFBB&currStreakNum=F0ECE6&sideNums=F0ECE6&currStreakLabel=F0955F&sideLabels=ABA197&dates=ABA197)](https://github.com/Arifkhan171)

</div>

<br/>

<img src="assets/journey.svg" width="100%" alt="My AI journey from 2022 to 2026"/>

<br/>

<div align="center">

### Let's build something together

**Open to remote AI Engineer and Agentic AI Engineer roles**

[![Portfolio](https://img.shields.io/badge/See_my_portfolio-F0955F?style=for-the-badge&logo=vercel&logoColor=1A1714)](https://arif-khan-portfolio.vercel.app)
[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-4CCFBB?style=for-the-badge&logo=linkedin&logoColor=1A1714)](https://www.linkedin.com/in/arif-khan-ai-engineer)
[![Email](https://img.shields.io/badge/Send_an_email-F0ECE6?style=for-the-badge&logo=gmail&logoColor=1A1714)](mailto:arifeng171@gmail.com)

</div>
