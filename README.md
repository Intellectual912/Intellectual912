![Hassan Siddibapa — applied machine learning and software engineering; B.E. CSE (AI & ML), AITM / VTU](assets/banner.svg)

I'm a B.E. Computer Science and Engineering (AI & ML) undergraduate at **Anjuman Institute of Technology and Management (VTU)**. I work on applied machine learning, data-driven systems and full-stack software, with a particular interest in learning analytics and reliable AI applications.

## Featured work

### EduPulse AI · Research & engineering

![EduPulse architecture: OULAD records to XGBoost and LSTM and aggregate preview; diagnostic answers to BKT and prerequisites and study plans; authorized textbook evidence to hybrid retrieval and grounded answers.](assets/edupulse.svg)

An academic early-warning and adaptive learning prototype. I developed separate workflows for historical risk prediction and concept-level learning support.

- **Risk prediction:** cutoff-aware feature engineering, XGBoost and weekly LSTM.
- **Adaptive learning:** Bayesian Knowledge Tracing, prerequisite-aware study plans and guided practice.
- **Textbook assistance:** hybrid BM25 and semantic retrieval with citation and response validation.
- **Research:** five observation windows, chronological and learner-disjoint evaluation, calibration, feature ablation and uncertainty analysis.

**[Explore the live aggregate research preview →](https://edupulse-ai-preview.onrender.com/)**

The public preview contains aggregate analytics and a rule-based simulator; individual prediction, diagnostic sessions and textbook generation remain in the supervised local application.

#### Selected research evidence

| Retrospective evaluation | Result |
| :--- | ---: |
| Day-28 XGBoost · chronological average precision | **0.7037** |
| Day-28 XGBoost · learner-disjoint average precision | **0.6685** |
| Day-28 logistic regression · chronological average precision | 0.6533 |
| Day-28 weekly LSTM · chronological average precision | 0.5760 |

The chronological day-28 comparison used 9,211 eligible test enrolments. In a separate matched-cohort analysis, waiting until day 56 improved XGBoost average precision by 0.0662 at the cost of 28 days of observation lead time. A calibration follow-up found modest gains for boosting and logistic regression, not consistently for LSTM.

These are retrospective research results, not the live serving model's accuracy. The historical holdout was previously examined; independent generalization and intervention effectiveness remain unestablished. The manuscript was submitted for academic review, not claimed as a published article.

Dataset: [Open University Learning Analytics Dataset (OULAD)](https://doi.org/10.1038/sdata.2017.171), J. Kuzilek, M. Hlosta and Z. Zdrahal, The Open University, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### LuxeStay · Full-stack development

![LuxeStay hospitality inventory — conceptual room schematic, not a screenshot.](assets/luxestay.svg)

A responsive room inventory application with search, filtering, status management, PDF reports and local MySQL CRUD. A read-only synthetic demonstration mode allows the interface to run without a database. It is a focused inventory module, not a complete hotel reservation platform.

### PacketPath · Networking & Linux

![PacketPath — illustrative TCP three-way handshake.](assets/packetpath.svg)

My practical networking portfolio uses Ubuntu, Wireshark and local client/server experiments to connect protocol theory with packet-level observations. It covers TCP and UDP, routing, ARP, DNS and HTTP request inspection. PacketPath is a focused showcase of work documented in my broader networking and Linux lab journal.

## Technical toolkit

<p>
  <img src="assets/python.svg" alt="Python" height="30">
  <img src="assets/pytorch.svg" alt="PyTorch" height="30">
  <img src="assets/xgboost.svg" alt="XGBoost" height="30">
  <img src="assets/fastapi.svg" alt="FastAPI" height="30">
  <img src="assets/typescript.svg" alt="TypeScript" height="30">
  <img src="assets/linux.svg" alt="Linux" height="30">
</p>

| Area | Tools & methods |
| :--- | :--- |
| Machine learning | Python · scikit-learn · XGBoost · PyTorch · NumPy · pandas |
| AI systems | Semantic retrieval · BM25 · knowledge tracing · structured response validation |
| Web & data | FastAPI · React · Next.js · TypeScript · HTML/CSS · MySQL |
| Engineering & networks | Git · pytest · Linux · Wireshark · VirtualBox |

## Engineering focus

I value reproducible experiments, clear system boundaries, practical testing and transparent evaluation. My full project repositories remain private to protect research and instructional resources, while my aggregate research preview is publicly accessible.

[GitHub profile](https://github.com/Intellectual912) · [EduPulse AI preview](https://edupulse-ai-preview.onrender.com/)
