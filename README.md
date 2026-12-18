<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Farida Ragheb. Computer Engineering at AUC, class of 2027. From AI agents down to the silicon" src="assets/banner-light.svg">
</picture>
</p>

I'm a Computer Engineering senior at the American University in Cairo, graduating in May 2027. Most of my work is in AI and software, but I've built things at every layer underneath too, and I like knowing how each one actually works.

Right now I'm an AI/Software Engineering Working Student at Deloitte, building an AI assistant that triages security alerts end-to-end in under a minute.

**[LinkedIn](https://www.linkedin.com/in/farida-ragheb-1209082aa/)** · **[Email](mailto:farida.ragheb5@gmail.com)**

## Projects, from the top of the stack down

### <img src="assets/layer-1.svg" height="18" alt=""> AI and security

**LEX** · senior thesis with Cyshield, private repo · *Python · LangGraph · JWT/mTLS*<br>
A zero-trust authorization protocol for LLM multi-agent systems. Sidecar proxies enforce least-privilege policies between agents over JWT/mTLS, and it blocked all 47 confused-deputy and privilege-escalation attacks we tested.

### <img src="assets/layer-2.svg" height="18" alt=""> Distributed systems and data

<a href="https://github.com/FaridaRagheb05/resale-properties-database"><img src="assets/resale-app.png" width="300" align="right" alt="The resale properties web app listing all 8,574 properties"></a>

**[RescueMesh](https://github.com/GM-Sniper/RescueMesh)** · team project · *Rust · gRPC*<br>
A fault-tolerant campus emergency-response system on three equal peer nodes with no leader. We wrote our own heartbeats, failure detection, replication and recovery, and measured 1.17 ms median discovery.

**[Resale Properties Database](https://github.com/FaridaRagheb05/resale-properties-database)** · *Python · MySQL · Streamlit*<br>
8,574 property listings that I crawled and loaded into MySQL, with a Streamlit web app for searching and analysing the resale market, pictured on the right.

### <img src="assets/layer-3.svg" height="18" alt=""> Operating systems

**[Process Manager in Rust](https://github.com/FaridaRagheb05/Linux_Process_Manager_Rust)** · *Rust*<br>
Process control blocks, five CPU scheduling algorithms, mutexes, semaphores and read-write locks, and memory allocation with fragmentation tracking.

### <img src="assets/layer-4.svg" height="18" alt=""> Hardware and embedded

<img src="assets/placement.png" width="250" align="right" alt="Placement heatmap from my simulated annealing placer: 52 by 52 grid, HPWL 2,168">

**[Structured ASIC Placer](https://github.com/FaridaRagheb05/Structured-ASIC-Simulated-Annealing-Placement-Tool)** · *Python*<br>
Simulated annealing placement with incremental HPWL updates, benchmarked on designs of up to 1,200 cells and 1,100 nets. The heatmap is one of its placements.

**[Standard Cell Library](https://github.com/FaridaRagheb05/Standard-Cell-Library-Design-and-Characterization)** · *SPICE · ngspice · Python*<br>
13 SKY130 cells with automated NLDM characterization in ngspice and a generated Liberty timing library.

**[Autonomous Parking](https://github.com/FaridaRagheb05/Autonomous-Parking)** · *C · STM32 · FreeRTOS*<br>
A car that scans for a gap with ultrasonic sensors, checks that it fits and parks itself.

<br clear="right">

## Experience

**Deloitte** · AI/Software Engineering Working Student · *Jul 2026 – present*<br>
Shipped an AI SOC assistant with a RAG pipeline over security playbooks and MITRE ATT&CK, and integrated FastAPI AI services with React and Spring Boot, deployed on GCP through CI/CD.

**The American University in Cairo** · Undergraduate Teaching Assistant · *Jan 2025 – Jun 2026*<br>
Computer Organization and Assembly: guided 70 students a semester through x86 and RISC-V, and co-wrote assessments and grading rubrics.

**Mercedes-Benz** · Intern · *Aug 2024*<br>
Troubleshot network and system issues in data-room operations and validated Autoline, a global Mercedes-Benz service application.

Outside class: HR Director at CSEA, International Peer Leader at AUC, and top 5 of 50 teams at the P&G Stand Out Case Competition.

## Skills

| Area | Tools |
|---|---|
| **Languages** | Python, Java, C/C++, TypeScript, Rust, C#, SQL |
| **AI** | RAG, LangChain, LangGraph, ChromaDB, Vertex AI |
| **Software and cloud** | FastAPI, Spring Boot, React, Docker, GCP, CI/CD |
| **Security** | Zero trust, JWT/mTLS, SOC workflows, MITRE ATT&CK |
| **Hardware** | Verilog, VHDL, RISC-V and x86 assembly, ngspice, SKY130 |
