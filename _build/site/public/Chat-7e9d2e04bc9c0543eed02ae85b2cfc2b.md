Excellent — here’s a concise 2-page concept proposal draft for your project:

Edge AI for Real-Time Geotechnical Health Monitoring and Predictive Modeling
1. Background and Significance

Geotechnical infrastructures such as slopes, embankments, and deep excavations are increasingly exposed to complex environmental conditions—intensive rainfall, urban load, and dynamic construction activities. Conventional monitoring systems rely on centralized data collection and delayed post-analysis, which often cannot provide timely warnings or adaptive control.

The rapid progress of Internet of Things (IoT), Edge Computing, and Artificial Intelligence (AI) provides new opportunities to revolutionize geotechnical monitoring. By integrating intelligent algorithms into on-site sensing devices, real-time anomaly detection, feature extraction, and prediction can be achieved at the data source. This project aims to build a smart, data-driven, and edge-intelligent monitoring framework that enhances the resilience and safety of geotechnical infrastructure.

The research aligns with the key direction of “AI-based scientific computing and spatiotemporal environmental modeling,” bridging geotechnical engineering, AI, and information technology. It also supports national goals for intelligent infrastructure and disaster prevention.

2. Research Objectives

Develop an IoT-Edge-Cloud integrated architecture for geotechnical health monitoring, enabling multi-sensor data acquisition, real-time processing, and cloud synchronization.

Design lightweight AI models for edge deployment to identify anomalies, extract features, and predict deformation or stability in near real time.

Construct hybrid physics–data models to integrate soil mechanics principles with machine-learning inference, improving prediction reliability.

Implement a digital-twin prototype that couples field data with numerical simulation for visualization and decision support.

Validate the system through pilot deployment in slope or embankment monitoring scenarios.

2. Research Objectives (Revised and Structured)

The project aims to develop an intelligent geotechnical monitoring framework that integrates IoT sensing, edge computing, and artificial intelligence for real-time prediction and decision support.
To achieve this goal, the research is organized into three interrelated objectives, each consisting of focused technical tasks.

Objective 1: Development of IoT–Edge–Cloud Integrated Monitoring Architecture

This objective establishes the physical and computational foundation of the system.

Design and implement an IoT-based sensing network for geotechnical parameters such as pore pressure, displacement, and soil moisture.

Develop an edge computing module to perform data acquisition, filtering, and initial feature extraction directly at the field site.

Establish cloud-based synchronization and management services to enable data transmission, storage, and model updating in real time.

Ensure interoperability and scalability through Dockerized microservice architecture and Node-RED orchestration.

Outcome: A functional, low-latency, and modular IoT–Edge–Cloud framework for geotechnical health monitoring.

Objective 2: Design of Lightweight AI and Hybrid Modeling Methods

This objective focuses on the core algorithmic and modeling innovation.

Develop lightweight machine-learning models (e.g., compressed CNN, LSTM, or transformer variants) optimized for edge deployment.

Integrate physics-based constraints and soil mechanics principles into data-driven models to form hybrid physics–AI predictors for deformation and stability assessment.

Explore uncertainty quantification and adaptive learning to maintain reliability under changing environmental conditions.

Establish real-time digital-twin coupling that synchronizes field data with simulation results for visualization and decision support.

Outcome: AI algorithms and hybrid modeling frameworks that combine interpretability, computational efficiency, and real-time capability.

Objective 3: Field Validation, Evaluation, and Application Demonstration

This objective verifies the system performance through experimental and field deployment.

Deploy the developed system at pilot sites (e.g., slopes, embankments, or excavation projects).

Evaluate the accuracy, stability, and energy efficiency of edge-based AI prediction under real-world conditions.

Conduct comparative analysis with traditional monitoring methods to quantify benefits in responsiveness and reliability.

Demonstrate practical integration into engineering management platforms and assess scalability to other geotechnical scenarios.

Outcome: Validated smart monitoring prototype demonstrating effective real-time prediction and practical engineering utility.

Overall Goal

To establish a next-generation intelligent monitoring paradigm for geotechnical infrastructure that combines sensing, computation, and prediction in one unified edge–cloud ecosystem—offering immediate, data-driven insights for infrastructure safety and sustainability.

3. Technical Route
Layer	Key Tasks	Core Tools
Sensing Layer	Deploy pore pressure, tilt, displacement, and moisture sensors; establish wireless network (LoRa/RS-485).	Low-power IoT modules
Edge Layer	Process sensor signals, perform anomaly detection, and run compressed AI models (TinyML, TensorFlow Lite).	Node-RED, Docker, Python
Cloud Layer	Store data, retrain models, and maintain a digital-twin dashboard with adaptive simulation.	Dockerized services, JupyterLab
AI/Model Layer	Develop hybrid data–physics algorithms and uncertainty quantification modules.	PINNs, regression networks
Application Layer	Build an integrated web interface for visualization, alerting, and control.	Node-RED dashboard / web UI

3. Technical Route (Aligned with Three Research Objectives)

The research will proceed along three coordinated technical paths, corresponding to the objectives of system architecture, model innovation, and field validation. The overall workflow is illustrated as a layered IoT–Edge–Cloud–AI framework integrated with feedback loops for model updating and performance optimization.

Stage 1: IoT–Edge–Cloud Integrated Monitoring Architecture

Goal: Establish a robust infrastructure for multi-source data acquisition, real-time edge processing, and cloud-based management.

Main Tasks:

Sensor Deployment and Network Design:

Select appropriate geotechnical sensors (pore pressure, displacement, tilt, temperature, moisture) for the target field site.

Construct a LoRa- or RS485-based wireless sensor network with low power consumption and high stability.

Edge Computing Node Construction:

Implement on-site processing units using embedded systems (e.g., Raspberry Pi, Jetson Nano).

Develop Node-RED-based data flows for data acquisition, signal filtering, and preliminary analytics.

Cloud Platform and Microservice Integration:

Deploy a Dockerized cloud environment supporting real-time data transmission, storage, and visualization.

Design an API interface for seamless interaction between field devices, edge units, and cloud servers.

Expected Output:
A scalable and modular IoT–Edge–Cloud infrastructure enabling real-time monitoring and data-driven interaction between the field and digital models.

Stage 2: Lightweight AI and Hybrid Modeling Methods

Goal: Create compact, interpretable, and adaptive AI models capable of running on edge devices while capturing essential physical mechanisms.

Main Tasks:

Model Development for Edge Devices:

Design and train compressed machine-learning models (TinyML, TensorFlow Lite) for anomaly detection and trend prediction.

Optimize model inference for low-memory, low-latency environments.

Hybrid Physics–AI Modeling:

Combine soil mechanical constitutive relationships and data-driven learning through hybrid neural networks (e.g., physics-informed neural networks, hybrid regression).

Embed prior knowledge (e.g., effective stress, pore pressure evolution) into AI models for better generalization.

Spatiotemporal Prediction and Uncertainty Analysis:

Develop algorithms to handle non-stationary and time-dependent data streams.

Introduce uncertainty quantification modules to assess reliability and support decision-making.

Digital Twin Integration:

Create a real-time digital twin that synchronizes measured and simulated states of the monitored system.

Use cloud-based Jupyter dashboards for visualization and feedback control.

Expected Output:
A set of lightweight, hybrid AI models and a functioning digital twin system capable of real-time prediction, diagnosis, and decision support.

Stage 3: Field Validation and Demonstration

Goal: Test, calibrate, and demonstrate the proposed system under real-world geotechnical conditions.

Main Tasks:

Pilot Site Deployment:

Select representative field sites such as slopes, embankments, or excavation pits.

Install sensors and edge devices following the architecture developed in Stage 1.

System Evaluation:

Compare system outputs with conventional monitoring methods and numerical simulations.

Assess prediction accuracy, computational efficiency, robustness, and energy performance.

Iterative Optimization and Model Updating:

Use field feedback to refine AI models and improve edge inference.

Establish automated cloud pipelines for continuous retraining and parameter tuning.

Demonstration and Technology Transfer:

Integrate the prototype with geotechnical management platforms for real-time visualization and alerts.

Prepare guidelines and open-source modules for educational and engineering dissemination.

Expected Output:
A validated edge–cloud–AI monitoring prototype, field-tested in realistic conditions, demonstrating measurable improvements in responsiveness and reliability over traditional systems.

4. Key Scientific and Technical Issues

Model compression and adaptation: How to retain model accuracy after deploying on constrained edge devices.

Data–model fusion: How to combine multi-sensor, multi-scale information with physics knowledge.

Spatiotemporal prediction: How to model time-dependent deformation and stability evolution.

Digital-twin integration: How to synchronize real-time data with computational models efficiently.

Reliability assessment: How to evaluate uncertainty and confidence of AI-based predictions.

5. Expected Innovations

A novel AI-enabled edge monitoring framework tailored to geotechnical applications.

Lightweight hybrid AI algorithms for deformation prediction on embedded systems.

A real-time digital twin integrating sensing, modeling, and visualization.

A set of open-source software modules (Dockerized microservices, Node-RED flows) for educational and
 engineering use.

4. Scientific Problems and Innovations
4.1 Scientific Problems

Despite rapid progress in intelligent sensing and data analysis, geotechnical infrastructure monitoring still faces several key scientific and technical challenges that limit real-time, reliable assessment of structural safety and environmental risk. This project targets the following fundamental problems:

(1) Multi-source, heterogeneous, and uncertain data in geotechnical environments

Field monitoring data often exhibit strong noise, missing values, and temporal drift due to complex soil–water–structure interactions.

How to extract reliable features and patterns from multi-sensor, multi-scale, and dynamic datasets remains an unresolved issue.

There is a lack of systematic methods to represent spatiotemporal evolution of soil mechanical behavior from raw field signals.

(2) Integration of physical knowledge and data-driven intelligence

Purely data-driven AI models can produce good empirical accuracy but often lack physical interpretability and generalization under unseen conditions.

Traditional physics-based numerical models are computationally intensive and unsuitable for real-time decision-making.

The key problem is how to couple physical laws and machine-learning mechanisms to achieve accuracy, interpretability, and computational efficiency simultaneously.

(3) Edge intelligence and low-power AI deployment

Most AI applications in civil engineering still depend on centralized cloud computation, which cannot meet on-site real-time response and data privacy requirements.

Deploying models on edge devices faces challenges of limited memory, computing power, and communication bandwidth.

A fundamental problem is how to design lightweight, adaptive, and self-updating AI models that can run efficiently at the edge of the network.

(can be delected) (4) Digital-twin synchronization and real-time feedback

Current digital-twin systems for geotechnical infrastructure are mainly offline visualization tools.

The missing element is two-way synchronization between field data and simulation models, enabling instant anomaly detection and proactive control.

How to build a real-time, self-learning digital twin that continuously updates its state from field data remains an open problem.

4.2 Expected Innovations

This project aims to break through the above problems through cross-disciplinary innovation in geotechnical engineering, AI algorithms, and edge computing systems. The expected innovations include both theoretical and technological contributions.

(1) Edge–Cloud Collaborative AI Framework for Geotechnical Monitoring

A new edge–cloud collaborative computing architecture will be developed, integrating IoT sensing, edge analytics, and cloud model management.

Achieves real-time monitoring and response with minimal data transmission delay.

Enables distributed intelligence, where the edge handles feature extraction and anomaly detection, while the cloud performs model retraining and digital-twin management.

(2) Lightweight Hybrid Modeling Combining Physics and Data

A hybrid AI–physics modeling methodology will be proposed for deformation and stability prediction.

Embeds soil mechanics principles and constitutive relationships into neural network structures (e.g., physics-informed neural networks, constrained regression).

Maintains physical interpretability while improving computational efficiency, enabling use on low-power devices.

Establishes a new path for physics-informed lightweight AI in geotechnical applications.

(3) Adaptive Edge Intelligence for Spatiotemporal Prediction

An adaptive edge intelligence module will be developed to perform local prediction, anomaly identification, and dynamic learning.

Uses model compression, quantization, and incremental learning techniques to ensure real-time operation under limited hardware resources.

Capable of on-site adaptation to environmental changes such as rainfall, temperature, or loading variations.

(can be delected)(4) Real-Time Digital Twin Coupled with Field Data

A digital twin system will be implemented that fuses live sensor data with numerical simulation.

Enables two-way interaction: field data update the model, and the model guides monitoring and control decisions.

Provides visual analytics dashboards for risk assessment, early warning, and engineering management.

(5) Open-Source and Educational Innovation

All software components (Node-RED flows, Dockerized services, Jupyter notebooks) will be open-sourced and adapted for educational use in civil and geotechnical engineering.

Promotes reproducibility and community collaboration.

Supports the integration of AI and IoT education in engineering curricula.

4.3 Expected Contribution

This research will contribute:

New theory: A framework for coupling physical modeling and lightweight AI for geotechnical systems.

New method: An edge–cloud collaborative computational paradigm for environmental and infrastructure monitoring.

(can be revised as followed)New platform: A deployable, real-time digital twin prototype verified in field conditions.
New platform: Deployable edge-intelligent monitoring prototype validated under real conditions.

New impact: Improved safety, sustainability, and digital transformation of geotechnical engineering.

6. Anticipated Outcomes
Category	Deliverables
Scientific	2–3 papers on AI-based geotechnical monitoring and hybrid modeling.
Technical	Edge AI monitoring prototype, digital-twin demo platform.
Societal	Improved geotechnical safety and intelligent infrastructure management.
Educational	Integration into civil engineering teaching modules (IoT and AI).

5. Research Basis and Feasibility（研究基础与可行性）
5.1 Research and Technical Foundation

The applicant has accumulated a solid theoretical and experimental background in geotechnical engineering and geomaterial behavior. During the PhD research on gas hydrate-bearing sediments, the applicant developed advanced skills in mechanical testing, Magnetic Resonance characterization, and micro–macro behavior interpretation of complex geo-materials. These experiences provide a strong scientific basis for understanding soil–structure interaction and modeling multi-phase geotechnical systems.

Beyond fundamental research, the applicant has extensive field engineering experience, having served as project leader in foundation pit monitoring and consultant for slope treatment and stabilization projects. This hands-on background ensures deep familiarity with in-situ monitoring techniques, sensor deployment, and practical data acquisition challenges — all directly relevant to developing intelligent monitoring systems for geotechnical infrastructure.

In recent years, the applicant has actively engaged in digital and smart technology integration within civil engineering education and research. By applying Docker, Node-RED, and JupyterLab platforms, the applicant has established several IoT simulation and data visualization environments for teaching and prototype development. Additional experience with Matlab Simulink and Proteus enhances the ability to conduct system-level modeling and embedded hardware simulation, providing a complete toolchain from sensing to computation.

5.2 Laboratory and Environmental Conditions

The project will rely on the strong experimental infrastructure of the applicant’s institution, including:

A well-equipped Soil Mechanics Laboratory, featuring advanced instruments such as GDS triaxial test systems, consolidation apparatus, and permeability setups, enabling accurate calibration and validation of AI-assisted models.

A Geological Disaster Surveillance Laboratory, equipped for remote sensing, slope monitoring, and data logging, offering realistic testing conditions for the proposed IoT–edge monitoring framework.

Access to field sites within the local region, which faces slope instability and excavation-induced geohazards, providing natural testbeds for pilot deployment and real-world validation.

These facilities form an integrated environment supporting both controlled laboratory experiments and in-situ applications.

5.3 Feasibility and Implementation Advantages

The project’s feasibility is guaranteed by the applicant’s multi-domain expertise and institutional support:

Interdisciplinary readiness: The combination of geotechnical mechanics, data analytics, and system development ensures smooth integration between field sensing, edge computing, and AI modeling.

Software–hardware integration: Familiarity with Dockerized services, Node-RED orchestration, and microcontroller simulation allows rapid prototyping and iterative testing.

Engineering network: The applicant’s involvement in local monitoring and slope projects provides access to real engineering data and implementation scenarios.

Educational and open-source orientation: Existing teaching applications in IoT and data analysis offer an effective platform for student participation and technology dissemination.

Taken together, these advantages make the proposed project technically feasible, scientifically innovative, and practically impactful.
