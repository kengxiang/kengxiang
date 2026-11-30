# Keng Xiang Tan (Kayden Tan)

**Computer Science Graduate | Applied AI & Software Engineering**

I'm a BSc Computer Science graduate from the University of Birmingham. My projects span agentic RAG, machine learning experimentation, backend APIs, and business automation.

## Technical skills

- **Generative AI** — LangGraph, structured tool calling, retrieval-augmented generation (RAG), Qwen via Ollama, Gemini API, BGE-M3 embeddings
- **Machine learning** — PyTorch, scikit-learn, Vision Transformers, DINOv2, active learning, tabular Q-learning, multi-seed evaluation
- **Backend and APIs** — FastAPI, Spring Boot, REST, Pydantic
- **Databases and persistence** — PostgreSQL, pgvector, H2, SQLAlchemy, JPA, Alembic, Liquibase
- **Automation and deployment** — n8n, Docker Compose, authenticated webhooks, background workers, transactional outbox
- **Languages and tools** — Python, Java, TypeScript, SQL, Angular, Streamlit, Webots, Git

## Featured projects

### AI Property Agent — Agentic RAG & Business Automation

I built a local property enquiry assistant that combines citation-backed answers with staff follow-up. LangGraph uses Qwen or Gemini to search listings and retrieve property-scoped PDF evidence. Customer confirmation triggers an atomic lead and outbox write in FastAPI and PostgreSQL. A worker sends the event to n8n, which creates a deduplicated task for the staff dashboard.

**Result** — Across 44 fixed synthetic cases, Qwen scored **43/44 strict task successes** in each of three runs. Gemini scored **41/44** in a checkpoint-resumed evaluation after earlier API failures. Both scored **44/44 on answer accuracy**.

**Stack** — LangGraph, Qwen, Gemini, BGE-M3, FastAPI, Streamlit, PostgreSQL, pgvector, n8n, Docker Compose.

<img src="assets/property-rag.webp" alt="Property assistant citing the PDF and page for a synthetic house-rules question" width="680">

[Repository](https://github.com/kengxiang/ai-property-agent-portfolio) · [Local demo guide](https://github.com/kengxiang/ai-property-agent-portfolio/blob/main/docs/DEMO.md) · [Evaluation](https://github.com/kengxiang/ai-property-agent-portfolio/blob/main/evaluation/MODEL_COMPARISON.md)

### Brain Tumour MRI Classification — DINOv2 & Active Learning

For my final-year project, I built a PyTorch pipeline to investigate four-class MRI classification with limited labels. I compared pretrained Vision Transformer initialisations under matched label budgets and implemented active-learning acquisition policies. Evaluation used Macro-F1 across three seeds.

**Result** — At a **10% training-label budget**, DINOv2 initialisation achieved **0.9213 mean Macro-F1** versus **0.8458** for ImageNet-initialised ViT in the matched RQ2 experiment.

**Stack** — Python, PyTorch, ViT, DINOv2, scikit-learn.

<img src="assets/mri-macro-f1.png" alt="RQ2 three-seed mean Macro-F1 by label budget for DINOv2 and ImageNet initialisation" width="680">

[Repository](https://github.com/kengxiang/label-efficient-brain-tumour-mri-classification) · [Results](https://github.com/kengxiang/label-efficient-brain-tumour-mri-classification/blob/main/results/summary.md)

### UniLink — Full-Stack Student Community Platform

Our seven-person university team built a platform for society discovery, events, and messaging. My main contribution was the messaging interface and its REST integration, with supporting work on queries and relational data flow.

**Individual contribution** — Connected conversation-specific message loading and sending to the backend. The team-built messaging feature also supports attachments, voice-note controls, and read-state handling.

**Team stack** — Angular, TypeScript, Java, Spring Boot, JPA, Liquibase, H2.

<img src="assets/unilink-messaging.webp" alt="Cropped UniLink messaging interface with message bubbles, read indicators, and composer controls" width="680">

[Repository](https://github.com/kengxiang/unilink-student-community-platform) · [50-second team demo](https://raw.githubusercontent.com/kengxiang/unilink-student-community-platform/main/docs/demo/unilink-demo.mp4)

### Autonomous Robot Exploration — Q-Learning & LiDAR

In a three-person university team, I built the baseline and Q-table deployment controllers in Webots, tuned LiDAR safety parameters, and ran coverage and collision trials. Offline Q-learning and mapping were team contributions.

**Result** — Across eight 300-second simulation trials per condition, mean World 1 coverage was **60.4% with Q-learning** versus **26.6% for the baseline**. The learned policy averaged **36.8%** in the more cluttered World 2.

**Stack** — Python, Webots, tabular Q-learning, LiDAR.

<img src="assets/robot-coverage.png" alt="Mean exploration coverage for the World 1 baseline and Q-learning in Worlds 1 and 2" width="680">

[Repository](https://github.com/kengxiang/autonomous-robot-exploration-q-learning) · [Trial summary](https://github.com/kengxiang/autonomous-robot-exploration-q-learning/blob/main/results/summary/experiment_summary.csv)

## Contact
Email: kengxiangtan@gmail.com
Mobile: +601149746816

Based in Malaysia. Open to Junior AI Engineer, Applied AI Engineer, Machine Learning Engineer, AI Automation Engineer, and Software Engineering roles.

[GitHub · kengxiang](https://github.com/kengxiang)
