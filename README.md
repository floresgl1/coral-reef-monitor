# Coral Reef Health Monitor

An AI system that analyzes coral reef images to assess health, identify species, and generate conservation recommendations using computer vision and RAG.


# Tech Stack
-Computer Vision: CoralSCOP (Segment Anything), CLIP
-RAG: ChromaDB, LangChain
-Deep Learning: PyTorch, OpenCV
-Deployment: Docker, FASTAPI

#Proejct Structure
coral-reef-monitor/
├── notebooks/
│   ├── 01_coral_data_exploration.ipynb
│   ├── 02_coralscop_testing.ipynb
│   ├── 03_rag_knowledge_base.ipynb
│   └── 04_health_assessment_pipeline.ipynb
├── data/
│   ├── raw/
│   ├── processed/
│   └── knowledge_base/
├── src/
│   ├── segmentation/
│   ├── embeddings/
│   ├── rag/
│   └── assessment/
├── models/
├── docker/
└── README.md
