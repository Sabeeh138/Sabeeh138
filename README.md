<img src="./assets/sabeeh.webp" width="100%" alt="Muhammad Sabeeh · AI Engineer">

<p align="center">
  <a href="https://www.linkedin.com/in/muhammadsabeeh138/"><img src="./assets/linkedin.svg" width="27%" alt="LinkedIn"></a>&nbsp;
  <a href="https://www.topcoder.com/members/75300"><img src="./assets/topcoder.svg" width="27%" alt="Topcoder"></a>&nbsp;
  <a href="https://github.com/Sabeeh138?tab=repositories"><img src="./assets/repos.svg" width="34%" alt="All repositories"></a>
</p>

## Hey, I’m Sabeeh 👋

I’m an **AI engineer** studying artificial intelligence at **FAST-NUCES Karachi**. I build **AI agents and automations** that read documents, extract structured data, and take action across apps.

My work spans **retrieval-augmented generation (RAG)** and **multimodal AI**. I’ve built systems that answer questions with citations you can check and a practice interview coach that combines speech, video, and text.

I like taking a model from training to a working API. My favorite part is testing where it breaks. Can a model quote the right paragraph and still draw the wrong conclusion?

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Sabeeh138/HealWright"><img src="./assets/healwright.webp" width="100%" alt="HealWright"></a>
      <p><strong>Self-healing browser tests</strong></p>
      <p>Our Playwright plugin tries a replacement button in an isolated browser and checks what the click actually did before it proposes a patch.</p>
      <p><strong>92% of repairs</strong> needed no model call.</p>
      <code>Python</code> <code>Playwright</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Sabeeh138/ClaimVeritas"><img src="./assets/claimveritas.webp" width="100%" alt="ClaimVeritas"></a>
      <p><strong>Fact-checking with citations</strong></p>
      <p>We built a retrieval system that checks claims against 347 sections of the EU AI Act. You can follow each quote back to its source.</p>
      <p><strong>30 of 30 quotes</strong> matched the text exactly.</p>
      <code>RAG</code> <code>pgvector</code>
    </td>
  </tr>
  <tr>
    <td><a href="https://healwright.vercel.app/"><strong>Watch demo</strong></a> · <a href="https://github.com/Sabeeh138/HealWright">Code</a></td>
    <td><a href="https://github.com/Sabeeh138/ClaimVeritas/blob/HEAD/docs/ClaimVeritas-Report.pdf"><strong>Read report</strong></a> · <a href="https://github.com/Sabeeh138/ClaimVeritas">Code</a></td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Sabeeh138/N8N-Automations/tree/main/HR-Automation"><img src="./assets/resume-automation.webp" width="100%" alt="n8n Résumé Automation"></a>
      <p><strong>From inbox to applicant tracker</strong></p>
      <p>My workflow reads PDF résumés from Gmail, files them in Google Drive, and updates Google Sheets. If an attachment is missing, it sends a reminder.</p>
      <p>It extracts <strong>12 fields</strong> and sorts applications into <strong>11 job categories</strong>.</p>
      <code>n8n</code> <code>Groq</code> <code>JavaScript</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Sabeeh138/Multimodal-Interview-Intelligence"><img src="./assets/interview-intelligence.webp" width="100%" alt="Multimodal Interview Intelligence"></a>
      <p><strong>Practice interview coach</strong></p>
      <p>We built a coach that reviews what you said and how you said it. It compares your transcript with the question and analyzes speaking pace and facial cues.</p>
      <p>It draws on <strong>past sessions</strong> and coaching guides to generate a follow-up question.</p>
      <code>Whisper</code> <code>PyTorch</code> <code>RAG</code>
    </td>
  </tr>
  <tr>
    <td><a href="https://github.com/Sabeeh138/N8N-Automations/tree/main/HR-Automation"><strong>See workflow</strong></a> · <a href="https://github.com/Sabeeh138/N8N-Automations/blob/main/HR-Automation/Hr.json">JSON</a></td>
    <td><a href="https://github.com/Sabeeh138/Multimodal-Interview-Intelligence/blob/main/public/screenshots/results.png"><strong>View dashboard</strong></a> · <a href="https://github.com/Sabeeh138/Multimodal-Interview-Intelligence">Code</a></td>
  </tr>
</table>

## Inside the experiments

### What if “Cancel” moves where “Confirm” used to be?

A browser test can pass even when it cancels the order. So we built a shop that logs the action the server received. Across **50 test scenarios**, we changed labels, moved buttons, planted five look-alikes and removed five targets entirely.

<a href="https://github.com/Sabeeh138/HealWright/blob/main/docs/BENCHMARK.md"><img src="./assets/chaos.svg" width="100%" alt="HealWright accepted three false repairs per run on ten traps with the verifier off and zero with it on."></a>

We replayed the same model answers with verification on and off. **In all three runs**, the verifier caught every false repair on the traps. The repair rate on ordinary changes dipped from 100% to 99.2%.

[Inspect the benchmark](https://github.com/Sabeeh138/HealWright/blob/main/docs/BENCHMARK.md) · [Explore the test shop](https://github.com/Sabeeh138/HealWright/tree/main/chaos_store)

### Your turn to check a claim

Imagine someone claims a regulation requires a particular programming language. The passages you found describe general software requirements and never name a language. Would you label the claim **contradicted** or **insufficient evidence**?

<details>
<summary><strong>Reveal the ClaimVeritas result</strong></summary>

Our system chose **contradicted**. The benchmark chose **insufficient evidence**. The missing detail left the question open. To contradict the claim, the system would need a passage that rules it out.

This was one of five disagreements in 20 cases, even though every quotation matched its source. That's why I track citation accuracy and verdict agreement separately.

We used AI-annotated reference answers without independent legal review. [Read the five disagreements](https://github.com/Sabeeh138/ClaimVeritas/blob/HEAD/evaluation/results/admission-v3/analysis.md)

</details>

## Research projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Sabeeh138/PRISM-U"><img src="./assets/prism-u.webp" width="100%" alt="PRISM-U"></a>
      <p><strong>Machine unlearning</strong></p>
      <p>How can we check that a model forgot one record while protecting the records it kept? Our auditor weighs the privacy cost of each question.</p>
      <p>On the held-out test set (seed 42), estimated leakage fell from <strong>0.95 to 0.59</strong> compared with a privacy-blind auditor. It took four more queries on average.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Sabeeh138/UPAR_Challenge_2027_submission"><img src="./assets/upar.webp" width="100%" alt="UPAR Challenge"></a>
      <p><strong>Computer vision</strong></p>
      <p>Can a model spot a small detail like a hat more easily if it sees a smaller region? We combined a whole-image classifier with one that examines separate body regions.</p>
      <p>Across 33,407 validation images, the ensemble lifted the harmonic mean of label accuracy and F1 from <strong>81.33% to 81.86%</strong>.</p>
    </td>
  </tr>
  <tr>
    <td><a href="https://github.com/Sabeeh138/PRISM-U"><strong>Results</strong></a> · <a href="https://github.com/Sabeeh138/PRISM-U/blob/main/dashboard/app.py">Dashboard code</a></td>
    <td><a href="https://github.com/Sabeeh138/UPAR_Challenge_2027_submission/blob/main/report/Anatomical_Strip_Routed_ConvNeXt_with_Source_Prior_Harmonic_Calibration_for_Pedestrian_Attribute_Recognition.pdf"><strong>Paper</strong></a> · <a href="https://github.com/Sabeeh138/UPAR_Challenge_2027_submission/blob/main/results/tables/ablation_results.csv">Results</a></td>
  </tr>
</table>

## What I build

<p align="center">
  <a href="https://github.com/tandpfun/skill-icons"><img src="https://skillicons.dev/icons?i=python,cpp,pytorch,tensorflow,sklearn,opencv,fastapi,react,postgres,mongodb,docker,aws,git,linux&amp;perline=7" width="440" alt="Python, C++, PyTorch, TensorFlow, scikit-learn, OpenCV, FastAPI, React, PostgreSQL, MongoDB, Docker, AWS, Git and Linux"></a>
</p>

- **Document search and Q&A** · I combine keyword and semantic search to find relevant passages, then check generated quotations against the original text.
- **AI agents and workflows** · I connect models to APIs, turn messy documents into structured records, and check proposed actions before running them.
- **Speech and vision** · I build transcription pipelines, train image classifiers, and combine audio and video signals with text.
- **Model serving and monitoring** · I expose models through APIs, stream results to dashboards, package services in containers, and check for data drift.
- **Evaluation tools** · I build benchmarks that test how a system responds when evidence is missing, buttons move, or the obvious answer is wrong.

## More projects

**[Adaptive Routing](https://github.com/Sabeeh138/DRL-Adaptive-Routing) · Reinforcement learning**<br>
We put DQN, Double DQN and Dijkstra’s algorithm on the same simulated network in ns-3. We then introduced congestion and broken links to see which routes kept packets moving.

**[VeriDrive](https://github.com/Sabeeh138/Devops-Project) · ML operations**<br>
We built a review dashboard for a car rental prototype. Reviewers can inspect the reasons behind a model score and record their own decision. The repository also includes drift checks and model promotion with MLflow.

## Side quests

- 🧩 **[Race a language model](https://github.com/Sabeeh138/rubiks-cube-race-ai-engineering)** through a Rubik’s Cube solve. Replay its moves and see where it goes off course.
- 🍿 **[Find a movie by mood](https://github.com/Sabeeh138/Projects/tree/main/Movie%20Emotion%20Pipeline)** with a graph that connects emotions in reviews to films and directors.

## Let’s connect

Working on an AI agent, a retrieval system, or a tricky evaluation problem? [Send me a message on LinkedIn](https://www.linkedin.com/in/muhammadsabeeh138/). I’d love to hear which test case surprised you.

<img src="./assets/karachi-night.webp" width="100%" alt="A rooftop cat watching the lights of Karachi across the water at night.">
